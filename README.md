# file structure

아래는 기존에 작성한 계획 구조이며, 현재 파일 목록은 [현재 자료 찾아보기](#현재-자료-찾아보기)를 참고한다.

docs/
├── README.md
│
├── requirements/
│   ├── Use-Case
│   └── QAS
│
├── architecture/
│   ├── ADD
│   └── Architecture-Design
│
├── design/
│   ├── login/
│   │   ├── sequence.puml
│   │   └── dcd.puml
│   └── logout/
│       ├── sequence.puml
│       └── dcd.puml
│
├── test/
│   └── QAS-Evaluation
│
└── presentations/

## 현재 자료 찾아보기

- [설계 현황과 미결 사항](architecture/auth-session-decisions.md): 현재까지 논의한 정책과 보류 안건.
- [로그인 흐름 관측 설계](architecture/login-observability.md): 최초 로그인과 SSO 재사용의 단계별 측정 및 검증 계획.
- 로그인: [현재 시퀀스 보기](design/login/sequence-by-module.svg) · [PlantUML](design/login/sequence-by-module.puml) · [모듈별 DCD](design/login/dcd-by-module.puml). 이전 시퀀스와 DCD는 [로그인 아카이브](design/login/archive/)에 보관한다.
- 로그아웃: [시퀀스](design/logout/sequence.puml), [DCD](design/logout/dcd.puml).
- [토큰 발급·갱신](design/token/token-generation.drawio), [권한 관리](design/permission/permission-management.drawio): draw.io 원본. 각 파일에 개념 모델, DCD와 시퀀스가 포함되어 있다.
- [과거 요구사항·설계 참고자료](reference.md): 이전 산출물과 현재 기준과의 차이.

UML은 2026-12-10에 최신 자료로 전달받은 원본이다. 로그인 DCD 통일 검토본은 이 채팅에서 공통 세션 계약을 로그아웃 기준으로 맞춘 수정본이며, 렌더링과 코드 대조는 미실시다. UML의 표현이 현재 논의와 다르면 설계 현황 문서의 결정·미결 상태를 함께 확인한다.
