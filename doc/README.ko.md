최종 업데이트: 2026-12-14

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

***

<p align="center">
  <strong>STANDARDIZE EVERY ERROR AND LOG MESSAGE WITH ONE FORMAT!</strong>
</p>

<p align="center">
<a href="https://github.com/agenvoy/skill-log-optimize/releases"><img src="https://img.shields.io/github/v/tag/agenvoy/skill-log-optimize?include_prereleases&style=for-the-badge" alt="Version"></a>
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-log-optimize?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong>
</p>

***

> 표준 오류·로그 형식, 10가지 의미 라벨, go-pkg msg 연동을 갖춘 AI 에이전트 스킬

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)

## 기능

> `git clone https://github.com/agenvoy/skill-log-optimize.git ~/.claude/skills/log-optimize` · [문서](./doc.ko.md)

- **통일된 오류·로그 형식** — 지정 범위의 오류 및 로그 메시지를 고정 라벨, 대상, 구체적 원인 구조로 재작성해 사람과 에이전트가 다음 조치를 즉시 판단할 수 있게 합니다.
- **10가지 의미 라벨** — 후속 처리 기준으로 10개의 고정 라벨을 정의해 유사 라벨 난립을 막고 입력 오류, 권한 거부, 시간 초과, 업스트림 장애를 명확히 구분합니다.
- **로직 무변경 최소화** — 메시지 문자열과 라벨만 수정하며 제어 흐름, 반환값, 오류 타입, 로그 레벨, 구조화 속성 및 기존 래핑 계층의 라벨을 그대로 보존합니다.
- **go-pkg msg 자동 연동** — Go 프로젝트가 go-pkg에 의존하는 경우 상수와 헬퍼 함수로 자동 전환하고, 의존성이 없으면 새 의존성을 추가하지 않고 표준 라이브러리 형식을 유지합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[대상 범위 지정] --> B[오류·로그 호출 스캔]
    B --> C[발생 계층과 래핑 계층 판별]
    C --> D[10가지 의미 라벨 적용]
    D --> E[go-pkg 또는 표준 라이브러리 판별]
    E --> F[포맷·빌드·테스트 검증]
    F --> G[변경 및 확인 보고서 출력]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)를 따릅니다.
