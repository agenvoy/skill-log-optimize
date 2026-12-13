# skill-log-optimize - 문서
최종 업데이트: 2026-12-14

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- `SKILL.md`를 지원하는 AI 코딩 에이전트(Agenvoy, Claude Code 또는 호환 도구)
- Go 프로젝트의 경우 수정 후 검증을 위한 `gofmt` 및 빌드/테스트 환경
- 대상 Go 프로젝트가 `github.com/pardnchiu/go-pkg`에 의존하면 `utils/msg`를 자동으로 사용합니다

## 설치

### Git Clone으로 설치

```bash
git clone https://github.com/agenvoy/skill-log-optimize.git ~/.claude/skills/log-optimize
```

### 수동 설치

이 저장소를 에이전트의 skills 디렉터리(예: `~/.claude/skills/log-optimize/` 또는 `~/.config/agenvoy/skills/log-optimize/`)에 배치하고 루트에 `SKILL.md`가 있는지 확인합니다.

## 사용법

### 기본 사용법

단일 파일이나 디렉터리 경로를 지정해 해당 범위의 오류 및 로그 메시지를 재귀적으로 통일합니다.

```text
/log-optimize internal/agents/sudo/password.go
```

```text
/log-optimize internal/tools/file
```

### 고급 사용법

여러 경로를 동시에 지정하거나 자연어로 실행할 수 있습니다(경로 생략 시 현재 대화에서 다루는 파일을 대상으로 하며, 특정할 수 없으면 경로를 질문합니다).

```text
/log-optimize internal/agents internal/runtime/routes
```

```text
이 패키지의 오류 및 로그 메시지 형식을 통일해 줘
```

### 변환 예시 (표준 라이브러리)

```go
// 변경 전
return fmt.Errorf("model not found: %s", name)
// 변경 후
return fmt.Errorf("[Not found] model: %q", name)

// 변경 전: 라벨 없는 외부 오류 래핑
return fmt.Errorf("failed to parse config: %w", err)
// 변경 후
return fmt.Errorf("[Invalid] json: Unmarshal: %w", err)

// 변경 전: 이미 라벨이 있는 내부 오류 래핑
return fmt.Errorf("load session: %w", err)
// 변경 후: 중복 라벨 방지를 위해 그대로 유지
return fmt.Errorf("load session: %w", err)

// 변경 전: 구조화 로그
slog.Warn("provider unhealthy", slog.String("name", p))
// 변경 후: 로그 레벨과 attrs 유지
slog.Warn("[Unavailable] provider: health check failed", slog.String("name", p))
```

### 변환 예시 (`github.com/pardnchiu/go-pkg` 사용 Go 프로젝트)

```go
import "github.com/pardnchiu/go-pkg/utils/msg"

// 라벨이 붙은 오류 생성
return msg.New(msg.NotFound, "model", "%q", name)

// 라벨 없는 하위 오류 래핑 (target 없을 때 "")
return msg.Wrap(msg.Invalid, "json: Unmarshal", "", err)

// 이미 라벨이 있는 하위 오류 래핑
return msg.Trace("session: Load", id, err)

// 구조화 로그 출력
slog.Warn(msg.Text(msg.Internal, "session/config: Save"), slog.String("error", err.Error()))
```

## CLI 참조

### 호출 구문

| 명령 | 설명 |
|---|---|
| `/log-optimize <PATH>...` | 지정한 파일 또는 디렉터리만 재귀적으로 처리 |
| `/log-optimize` | 현재 대화의 대상 파일을 처리하고, 불명확하면 경로 질문 |

### 메시지 형식 규칙

모든 메시지는 `[<라벨>] <대상>: <원인>` 형식을 따릅니다.

| 항목 | 규칙 | 예시 |
|---|---|---|
| `<라벨>` | 아래 10가지 고정 라벨만 사용하며 유사 라벨을 추가하지 않음 | `[Not found]` |
| `<대상>` | 파라미터·리소스·파일 또는 호출 지점(`<출처>: <함수>`, 콜론 구분) | `model`, `tools/file/boundary: Resolve`, `json: Unmarshal` |
| `<원인>` | 구체적인 값 우선, `failed`·`error occurred` 같은 모호한 표현 금지 | `"gpt-x"`, `413 > 256 KiB` |

### 10가지 고정 라벨

| 라벨 | `go-pkg/utils/msg` 상수 | 적용 상황 |
|---|---|---|
| `Invalid` | `msg.Invalid` | 인자·형식 오류, 필수값 누락, 잘못된 enum |
| `Not found` | `msg.NotFound` | 대상 리소스 없음 |
| `Denied` | `msg.Denied` | 권한·샌드박스·확인 거부·자격 증명 누락 |
| `Conflict` | `msg.Conflict` | 이미 존재·잠금·상태/버전 불일치 |
| `Limit` | `msg.Limit` | 크기·개수·할당량 초과, 재시도 소진 |
| `Unavailable` | `msg.Unavailable` | 연결 불가·헬스 체크 실패·속도 제한·쿨다운·가용 리소스 없음 |
| `Timeout` | `msg.Timeout` | 시간 초과 |
| `Upstream` | `msg.Upstream` | 외부 서비스 비일시적 오류·응답 파싱 불가 |
| `Canceled` | `msg.Canceled` | context 취소·사용자 중단 |
| `Internal` | `msg.Internal` | 내부 코드의 예기치 않은 상태 |

### 비변경 경계 및 검증

- **변경 금지**: 제어 흐름, 반환값, `errors.Is`/`errors.As`가 의존하는 sentinel과 타입, 로그 레벨과 attrs, 기존 코드 식별자와 파일명.
- **확인 필요 항목**: 테스트나 다른 코드가 문자열 비교에 사용하는 메시지는 보고서에 나열해 사용자 판단에 맡깁니다.
- **검증**: 범위 내 `errors.New(`, `fmt.Errorf(`, `slog.`, `log.` 호출을 `grep`으로 전수 점검해 중복 `%w` 라벨을 방지하며, Go 코드는 `gofmt -w`, 빌드, 테스트 후 보고하고 추가 리팩터링이나 커밋은 하지 않습니다.
