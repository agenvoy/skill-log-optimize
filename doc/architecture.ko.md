# skill-log-optimize - 아키텍처
최종 업데이트: 2026-12-14

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    A[명령 또는 자연어 트리거] --> B[대상 범위 해석기]
    B --> C[오류·로그 스캐너]
    C --> D[계층 및 라벨 분류기]
    D --> E[출력 방식 선택: go-pkg msg 또는 표준 라이브러리]
    E --> F[가드레일 기반 메시지 재작성]
    F --> G[검증: grep / gofmt / build / test]
    G --> H[변경 및 확인 보고서]
```

## 모듈: 대상 범위 및 스캐너

처리할 파일과 디렉터리를 확정하고, 범위 내의 모든 오류 생성 및 로그 호출 지점을 수집합니다.

```mermaid
graph TB
    subgraph ScopeScanner[대상 범위 및 스캐너]
        S1[경로 인자 파싱] --> S2{경로 지정됨?}
        S2 -- 예 --> S3[파일 재귀 열거]
        S2 -- 아니요 --> S4{대화에서 대상 식별 가능?}
        S4 -- 예 --> S3
        S4 -- 아니요 --> S5[사용자에게 경로 질문]
        S3 --> S6[errors.New / fmt.Errorf / slog / log 스캔]
    end
```

## 모듈: 계층 및 라벨 분류기

오류 발생 계층과 래핑 계층을 구분해 중복 라벨을 방지하고, 발생 지점을 10가지 고정 라벨 중 하나로 매핑합니다.

```mermaid
graph TB
    subgraph Classifier[계층 및 라벨 분류기]
        C1[호출 지점과 %w 래핑 검사] --> C2{하위 오류에 라벨 있음?}
        C2 -- 예 --> C3[래핑 계층: 내부 라벨 보존]
        C2 -- 아니요 --> C4[발생 계층: 10가지 라벨 중 선택]
        C4 --> C5[대상 지정: 리소스명 또는 출처: 함수]
        C5 --> C6[모호한 표현 없이 구체적 원인 작성]
    end
```

## 모듈: 출력 방식 선택

`go.mod`에 `github.com/pardnchiu/go-pkg`가 포함되어 있는지 확인해 `utils/msg` 헬퍼와 표준 라이브러리 문자열 형식을 선택합니다.

```mermaid
graph TB
    subgraph Formatter[출력 방식 선택]
        F1[go.mod 검사] --> F2{go-pkg 포함?}
        F2 -- 예 --> F3[msg.New / msg.Wrap / msg.Trace / msg.Text]
        F2 -- 아니요 --> F4[fmt.Errorf / errors.New / slog 문자열]
        F3 --> F5[제어 흐름·타입·로그 레벨·attrs 보존]
        F4 --> F5
    end
```

## 데이터 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Skill as log-optimize
    participant Repo as 대상 저장소
    participant Tool as gofmt / build / test

    User->>Skill: /log-optimize <paths>
    Skill->>Repo: 오류·로그 호출 스캔 및 go.mod 확인
    Repo-->>Skill: 호출 목록 및 의존성 정보
    Skill->>Repo: 메시지 문자열과 라벨만 재작성
    Skill->>Tool: grep 점검·gofmt·빌드·테스트 실행
    Tool-->>Skill: 검증 결과
    Skill-->>User: 변경 표·확인 필요 항목·검증 요약 출력
```
