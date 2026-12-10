> 과거 설계·요구사항 참고자료입니다. 최신 결정과의 차이는 [참고자료 목록](../../reference.md)을 확인하세요.

# CILS 아키텍처 설계 가이드

CILS는 학교 계정으로 사용자를 인증하고 여러 연동 앱에서 중앙 로그인 세션을 공유합니다. 토큰 발급 시에는 대상 앱의 현재 권한을 담고, 로그아웃이나 권한 변경 시에는 관련 세션을 종료합니다. 이 문서는 발표 자료와 상세 도면에 제시된 목표 동작을 기준으로 합니다.

## 1. 모듈 관계

```mermaid
flowchart LR
    App[연동 앱]
    Admin[관리 포털]
    subgraph CILS[CILS 서버]
        Login[로그인과 SSO]
        Token[토큰 발급과 갱신]
        Permission[권한 관리와 조회]
        Logout[로그아웃]
        Login -->|sid가 연결된 인가 정보| Token
        Token -->|대상 앱의 현재 권한 조회| Permission
        Permission -->|변경 커밋 후 세션 종료 요청| Logout
    end
    App -->|브라우저를 인가 요청으로 연결| Login
    App -->|코드 교환 또는 갱신 요청| Token
    Admin -->|그룹 소속과 앱 역할 조회 및 변경| Permission
    Logout -->|서명된 로그아웃 알림| App
```

| 모듈 | 책임 |
| --- | --- |
| 로그인과 SSO | 학교 계정을 인증하고, 유효한 중앙 세션을 재사용합니다. 인가 코드 발급 시 참여 앱을 등록하고 인가 정보에 중앙 세션 식별자 `sid`를 연결합니다. |
| 토큰 발급과 갱신 | 인가 코드 또는 리프레시 토큰을 검증합니다. 현재 앱 권한을 담아 액세스 JWT를 서명하고 인가 기록을 저장합니다. |
| 권한 관리와 조회 | 사용자 소속과 그룹의 앱별 역할을 관리합니다. 사용자의 소속 그룹이 대상 앱에서 가진 역할을 모아 권한 코드의 중복을 제거합니다. |
| 로그아웃 | 중앙 세션을 비활성화하고, `sid`로 연결된 인가와 토큰을 폐기한 뒤 참여 앱에 알립니다. 연동 앱은 알림을 검증하고 로컬 세션을 종료합니다. |

## 2. 로그인부터 토큰 발급까지

```mermaid
sequenceDiagram
    actor User as 사용자 브라우저
    participant App as 연동 앱
    participant Login as 로그인과 SSO
    participant Token as 토큰 발급
    participant Permission as 권한 조회
    User->>App: 보호된 화면 열기
    App-->>User: CILS 인가 요청으로 이동
    User->>Login: OIDC 인가 요청
    opt 유효한 중앙 세션 없음
        Login-->>User: 학교 계정 로그인 화면
        User->>Login: 자격 증명과 CSRF 토큰 제출
        Note right of Login: 인증 성공 후 중앙 세션 생성
    end
    Note right of Login: 참여 앱을 등록하고 인가를 sid에 연결
    Login-->>User: 인가 코드와 state를 콜백으로 전달
    User->>App: 콜백 호출
    App->>Token: 인가 코드와 PKCE verifier로 토큰 요청
    Note over Token: 앱 인증과 코드 및 PKCE 검증
    Token->>Permission: 사용자와 대상 앱의 현재 권한 조회
    Permission-->>Token: 권한 코드 집합
    Token-->>App: 인가 저장 후 토큰 반환
    App-->>User: ID 토큰 검증 후 앱 세션 시작
```

- 앱은 콜백의 `state`를 확인합니다. CILS는 코드, 요청 앱의 연결 관계와 PKCE를 검증한 뒤 코드를 한 번만 소비합니다.
- ID 토큰의 `sid`는 중앙 세션을 식별합니다. 액세스 토큰의 `permissions`는 대상 앱의 업무 권한을 담습니다. 유효 권한이 없으면 빈 배열 `[]`을 담습니다.
- 갱신 요청은 리프레시 토큰과 요청 앱의 연결을 검증한 뒤 같은 권한 조회를 거칩니다. 검증에 실패하면 발급을 거부합니다.

## 3. 사용자 로그아웃

```mermaid
sequenceDiagram
    actor User as 사용자 브라우저
    participant Logout as 로그아웃
    participant Session as 중앙 세션 저장소
    participant Auth as 인가 저장소
    participant App as 참여 앱
    User->>Logout: 중앙 로그아웃 요청
    Logout->>Session: 현재 sid를 조건부 비활성화
    alt 이번 요청에서 비활성화 성공
        Note over Logout: 감사 기록
        Logout->>Auth: sid에 연결된 인가와 토큰 폐기
        loop 세션 참여 앱마다
            Logout->>App: 서명된 logout_token 전송
            Note over App: 알림 검증 후 일치하는 로컬 세션 종료
        end
    else 이미 종료된 세션
        Note over Logout: 후속 처리 생략
    end
    Logout-->>User: 로그아웃 완료
```

중앙 로그아웃은 CSRF를 검증하고 중앙 HTTP 세션과 쿠키도 정리합니다. 앱 알림 전송에 실패하면 실패를 기록하고 중앙 로그아웃을 완료합니다.

## 4. 권한 변경으로 인한 세션 종료

```mermaid
sequenceDiagram
    actor Admin as 중앙 관리자
    participant Permission as 권한 관리
    participant DB as 권한 저장소
    participant Logout as 로그아웃
    Admin->>Permission: 그룹 소속 또는 앱 역할 변경
    Note over Permission: 중앙 관리자 접근 확인
    Permission->>DB: 대상 잠금 및 현재 배정 조회
    Note over Permission: 변경 규칙 검증
    alt 실제 변경분이 커밋됨
        Permission->>DB: 변경분 저장 및 커밋
        loop 영향받는 사용자마다
            Permission->>Logout: LogoutApi로 세션 종료 요청
            Note over Logout: 사용자의 활성 세션마다 3장의 무효화 흐름 실행
        end
    else 변경분 없음 또는 롤백
        Note over Permission: 로그아웃 요청 생략
    end
```

| 변경 종류 | 적용 규칙 | 세션 종료 대상 |
| --- | --- | --- |
| 사용자의 그룹 소속 | 변경 후에도 소속 그룹이 하나 이상이어야 합니다. | 소속이 바뀐 사용자 한 명의 모든 활성 세션 |
| 그룹의 앱 역할 | 대상 앱의 역할만 할당할 수 있습니다. 해당 앱의 모든 역할을 해제할 수 있습니다. | 해당 그룹 구성원 각각의 모든 활성 세션 |

## 5. 모듈 간 계약

| 계약 | 호출 시점과 결과 |
| --- | --- |
| `PermissionQueryApi.getPermissions(personId, appId)` | 토큰 모듈이 코드 또는 갱신 요청을 검증한 뒤 호출합니다. 권한 모듈은 대상 앱의 현재 권한 코드 집합을 반환합니다. |
| `LogoutApi.invalidateForPermissionChange(subjectId, actorId)` | 권한 관리 모듈이 실제 변경을 커밋한 뒤 영향받는 사용자마다 호출합니다. `actorId`는 인증된 관리자의 ID입니다. 로그아웃 모듈이 `PERMISSION_CHANGED` 사유로 활성 세션을 종료합니다. |
| OIDC 백채널 로그아웃 | CILS가 `sid`에 연결된 인가 폐기를 처리한 뒤 참여 앱에 서명된 `logout_token`을 전송합니다. 앱은 토큰을 검증하고 발급자와 `sid`가 일치하는 로컬 세션을 종료합니다. |

## 6. 배포와 검증 기준

- **QR1 가용성** · 운영 목표는 서버가 공유 저장소에서 세션과 인가 상태를 읽는 구성입니다. 로그인 DCD에 표시된 인메모리 H2는 프로토타입 구성입니다.
- **QR2 세션 유효성** · 구현에서는 코드 교환과 갱신 시 JDBC 트랜잭션으로 `sid` 행을 잠그고 활성 상태와 만료 시각을 확인합니다. 로그아웃은 같은 행을 조건부 비활성화하고 감사 기록과 인가 폐기를 함께 커밋합니다. H2에서 동시 코드 교환을 검증했으며, 운영 DB의 잠금 동작은 해당 환경에서 검증해야 합니다.
- **QR3 권한 동기화** · 변경 커밋 후 기존 세션과 인가를 폐기하고, 새 발급과 갱신에는 현재 권한을 적용합니다. 이미 발급된 JWT를 서명과 만료만으로 검사하는 API에서 즉시 차단하는 방식은 설계 확인이 필요합니다.
- **QR4 비밀번호 보호** · 학교 계정 비밀번호는 중앙 로그인에서 Argon2id 해시로 검증합니다. `DelegatingPasswordEncoder`를 통해 저장된 해시 형식에 맞는 검증기를 선택합니다.

## 구현 세부사항 참조

- [로그인 통합 클래스 다이어그램](../../design/login/dcd-original.puml) · Spring Security 필터, 세션 서비스, 저장소 어댑터 연결
- `SWA-TEAM6-중간발표 (1).pdf` · 아키텍처와 품질 요구사항은 4–9쪽, 중앙 로그아웃 설계는 27–35쪽
- `token-generation.drawio` · 코드 교환과 갱신의 Spring Security 통합 DCD 및 시퀀스
- `permission-management.drawio` · 관리자 조회·변경 시퀀스와 도메인 규칙
- `permission-module-dcd.drawio` · 토큰 발급에서 권한 조회, 권한 변경에서 로그아웃으로 이어지는 인터페이스
