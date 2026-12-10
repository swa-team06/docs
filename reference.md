# 과거 요구사항과 설계 참고자료

아래 자료는 백업의 본문에 과거 자료 안내를 추가한 **초안·참고자료**다. 최신 UML과 현재 결정된 정책을 대체하지 않는다. 이관한 자료의 링크는 새 경로로 연결하고, 이관하지 않은 자료의 이전 경로는 텍스트로 남겼다.

| 자료 | 참고 범위와 주의점 |
| --- | --- |
| [기능 요구사항](requirements/reference/functional-requirements.md) | 초기 기능 요구사항. Redis 중앙 세션과 Role 기반 앱 접근 검사는 현재 UML 및 권한 정책과 차이가 있다. |
| [로그인 요구사항·QAS 초안](requirements/reference/login-requirements-qas.md) | 로그인 요구사항과 품질 시나리오 후보. 수치와 우선순위는 원문에서 제안·초안으로 표시하며 확정 목표나 실측 결과가 아니다. |
| [요구사항 추적](architecture/reference/requirements-traceability.md) | 이전 요구사항과 설계의 매핑. 권한 모델, 세션 저장소 및 처리 정책은 최신 자료와 대조해야 한다. |
| [ADR-001 RBAC](architecture/reference/ADR-001-RBAC.md) | 과거에 채택한 단순 Role 기반 앱 접근 정책. 최신 권한 모델은 그룹·앱 역할·permission을 사용하며, 권한이 없어도 로그인하고 권한이 필요한 접근은 거부한다. |
| [아키텍처 설계 가이드](architecture/reference/design-guide.md) | 과거 설계 및 프로토타입 설명. 구현·시험 완료와 트랜잭션에 대한 원문 주장은 현재 코드로 재검증하지 않았다. 최신 로그아웃 UML 및 미결 안건과 차이가 있다. |

현재 논의의 기준은 [설계 현황과 미결 사항](architecture/auth-session-decisions.md)과 [최신 UML 목록](README.md#현재-자료-찾아보기)이다.
