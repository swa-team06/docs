> 과거 설계·요구사항 참고자료입니다. 최신 결정과의 차이는 [참고자료 목록](../../reference.md)을 확인하세요.

CILS(Centralized Integrated Login System)의 현재 로그인 설계를 기준으로 기능 요구사항(FR, Functional Requirements)과 비기능 요구사항(NFR, Non-Functional Requirements)을 도출하겠습니다.

RUP의 요구사항 명세에 활용하고, 이후 ADD(Attribute-Driven Design)의 아키텍처 드라이버로 연결할 수 있도록 요구사항 ID와 우선순위를 부여했습니다.

## **1. 요구사항 범위**

- ID/PW 기반 사용자 인증
- 사용자 계정 상태 검증
- SSO 세션 생성 및 관리
- 기존 인증 세션 재사용
- 로그인 성공 및 실패 처리
- OIDC 프레임워크 연동(Black Box)

회원가입, 로그아웃, 비밀번호 변경, 사용자 권한 관리 등은 별도 유스케이스로 분리합니다.

## **2. 기능 요구사항 (FR)**

| ID          | 요구사항명     | 요구사항 상세                                                         | 우선순위   |
| ----------- | --------- | --------------------------------------------------------------- | ------ |
| FR-LOGIN-01 | 로그인 요청    | 시스템은 연동 애플리케이션으로부터 로그인 요청을 받을 수 있어야 한다.                         | High   |
| FR-LOGIN-02 | SSO 세션 조회 | 시스템은 사용자의 기존 SSO 세션을 조회할 수 있어야 한다.                              | High   |
| FR-LOGIN-03 | SSO 세션 검증 | 시스템은 기존 SSO 세션의 만료 및 무효화 여부를 검증해야 한다.                           | High   |
| FR-LOGIN-04 | 기존 인증 재사용 | 시스템은 유효한 SSO 세션이 존재할 경우 자격 증명 입력 없이 인증 상태를 재사용해야 한다.            | High   |
| FR-LOGIN-05 | 로그인 화면 제공 | 시스템은 유효한 SSO 세션이 존재하지 않을 경우 로그인 화면을 제공해야 한다.                    | High   |
| FR-LOGIN-06 | 자격 증명 입력  | 사용자는 로그인 ID와 비밀번호를 입력할 수 있어야 한다.                                | High   |
| FR-LOGIN-07 | 사용자 정보 조회 | 시스템은 입력받은 로그인 ID를 기반으로 사용자 정보를 조회해야 한다.                         | High   |
| FR-LOGIN-08 | 계정 상태 검증  | 시스템은 사용자 계정의 활성화 및 잠금 상태를 검증해야 한다.                              | High   |
| FR-LOGIN-09 | 사용자 인증    | 시스템은 입력받은 비밀번호와 저장된 비밀번호 해시의 일치 여부를 검증해야 한다.                    | High   |
| FR-LOGIN-10 | SSO 세션 생성 | 시스템은 사용자 인증 성공 시 새로운 SSO 세션을 생성해야 한다.                           | High   |
| FR-LOGIN-11 | SSO 세션 저장 | 시스템은 생성된 SSO 세션을 저장하고 이후 요청에서 조회할 수 있어야 한다.                     | High   |
| FR-LOGIN-12 | 세션 식별자 전달 | 시스템은 사용자의 브라우저에 SSO 세션 식별자를 안전하게 전달해야 한다.                       | High   |
| FR-LOGIN-13 | 로그인 성공 처리 | 시스템은 인증 성공 시 OIDC 프레임워크에 인증 결과를 전달하여 기존 인가 요청 처리를 재개할 수 있어야 한다. | High   |
| FR-LOGIN-14 | 로그인 실패 처리 | 시스템은 인증 실패 시 실패 응답을 제공하고 재로그인을 허용해야 한다.                         | High   |
| FR-LOGIN-15 | 로그인 시도 제한 | 시스템은 반복적인 인증 실패에 대해 로그인 시도를 제한할 수 있어야 한다.                       | High   |
| FR-LOGIN-16 | 인증 이력 기록  | 시스템은 로그인 성공 및 실패에 대한 인증 이력을 기록해야 한다.                            | Medium |

### **2.1 기능 요구사항 흐름**

\#chatgpt-mermaid-\_r_72r\_ :is(.node,.pele-node).success :is(rect,circle,ellipse,polygon,path):where(:not(.label \*)) {fill:#1d3827;stroke:#194b2d}#chatgpt-mermaid-\_r_72r\_ :is(.node,.pele-node).success [fill="none"]:where(:not(.label \*)) {fill:none}#chatgpt-mermaid-\_r_72r\_ :is(.node,.pele-node).success [stroke="none"]:where(:not(.label \*)) {stroke:none}#chatgpt-mermaid-\_r_72r\_ :is(.node,.pele-node).success :where(text,.label,.nodeLabel) {fill:#53b559;color:#53b559}#chatgpt-mermaid-\_r_72r\_{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;font-size:14px;fill:rgb(255, 255, 255);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_72r\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_72r\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_72r\_ .error-icon{fill:rgba(255, 255, 255, 0.03137254901960784);}#chatgpt-mermaid-\_r_72r\_ .error-text{fill:rgb(255, 255, 255);stroke:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_72r\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_72r\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_72r\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_72r\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_72r\_ .marker{fill:rgba(255, 255, 255, 0.4980392156862745);stroke:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-\_r_72r\_ .marker.cross{stroke:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-\_r_72r\_ svg{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;font-size:14px;}#chatgpt-mermaid-\_r_72r\_ p{margin:0;}#chatgpt-mermaid-\_r_72r\_ .label{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ .cluster-label text{fill:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ .cluster-label span{color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_72r\_ .label text,#chatgpt-mermaid-\_r_72r\_ span{fill:rgb(255, 255, 255);color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ .node rect,#chatgpt-mermaid-\_r_72r\_ .node circle,#chatgpt-mermaid-\_r_72r\_ .node ellipse,#chatgpt-mermaid-\_r_72r\_ .node polygon,#chatgpt-mermaid-\_r_72r\_ .node path{fill:rgb(26, 40, 61);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ .rough-node .label text,#chatgpt-mermaid-\_r_72r\_ .node .label text,#chatgpt-mermaid-\_r_72r\_ .image-shape .label,#chatgpt-mermaid-\_r_72r\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_72r\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ .rough-node .label,#chatgpt-mermaid-\_r_72r\_ .node .label,#chatgpt-mermaid-\_r_72r\_ .image-shape .label,#chatgpt-mermaid-\_r_72r\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_72r\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_72r\_ .root .anchor path{fill:rgba(255, 255, 255, 0.4980392156862745)!important;stroke-width:0;stroke:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-\_r_72r\_ .arrowheadPath{fill:rgba(255, 255, 255, 0.4980392156862745);}#chatgpt-mermaid-\_r_72r\_ .edgePath .path{stroke:rgba(255, 255, 255, 0.4980392156862745);stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ .flowchart-link{stroke:rgba(255, 255, 255, 0.4980392156862745);fill:none;}#chatgpt-mermaid-\_r_72r\_ .edgeLabel{background-color:rgba(24, 24, 24, 1);text-align:center;}#chatgpt-mermaid-\_r_72r\_ .edgeLabel p{background-color:rgba(24, 24, 24, 1);}#chatgpt-mermaid-\_r_72r\_ .edgeLabel rect{opacity:0.5;background-color:rgba(24, 24, 24, 1);fill:rgba(24, 24, 24, 1);}#chatgpt-mermaid-\_r_72r\_ .labelBkg{background-color:rgba(24, 24, 24, 0.5);}#chatgpt-mermaid-\_r_72r\_ .cluster rect{fill:rgba(255, 255, 255, 0.03137254901960784);stroke:rgba(255, 255, 255, 0.082);stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ .cluster text{fill:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ .cluster span{color:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;font-size:12px;background:rgba(255, 255, 255, 0.03137254901960784);border:1px solid rgba(255, 255, 255, 0.082);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_72r\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(255, 255, 255);}#chatgpt-mermaid-\_r_72r\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_72r\_ .icon-shape,#chatgpt-mermaid-\_r_72r\_ .image-shape{background-color:rgba(24, 24, 24, 1);text-align:center;}#chatgpt-mermaid-\_r_72r\_ .icon-shape p,#chatgpt-mermaid-\_r_72r\_ .image-shape p{background-color:rgba(24, 24, 24, 1);padding:2px;}#chatgpt-mermaid-\_r_72r\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_72r\_ .image-shape .label rect{opacity:0.5;background-color:rgba(24, 24, 24, 1);fill:rgba(24, 24, 24, 1);}#chatgpt-mermaid-\_r_72r\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_72r\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_72r\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_72r\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_72r\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_72r\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_72r\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_72r\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_72r\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_72r\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_72r\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_72r\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_72r\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_72r\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ .node rect,#chatgpt-mermaid-\_r_72r\_ .node circle,#chatgpt-mermaid-\_r_72r\_ .node ellipse,#chatgpt-mermaid-\_r_72r\_ .node polygon,#chatgpt-mermaid-\_r_72r\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_72r\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_72r\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_72r\_ .edgePaths .flowchart-link{stroke:rgba(255, 255, 255, 0.498);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_72r\_ .marker{fill:rgba(255, 255, 255, 0.498);stroke:rgba(255, 255, 255, 0.498);}#chatgpt-mermaid-\_r_72r\_ :root{--mermaid-font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;}로그인 요청FR-01SSO 세션 조회 및 검증FR-02, 03유효한 세션 존재?기존 인증 재사용FR-04로그인 화면 및 입력FR-05, 06사용자 정보 조회FR-07계정 및 자격 증명 검증FR-08, 09인증 성공?SSO 세션 생성 및 저장FR-10, 11로그인 실패 처리FR-14세션 식별자 전달FR-12OIDC Black BoxFR-13로그인 완료YesNoYesNo

## **3. 비기능 요구사항 (NFR)**

비기능 요구사항은 ADD에서 활용할 수 있도록 품질 속성(Quality Attribute)별로 분류했습니다. 수치화된 성능 및 가용성 목표는 아직 시스템 규모가 확정되지 않았으므로 초기 설계 목표로 제안합니다.

### **3.1 보안성 (Security)**

| ID         | 요구사항명        | 요구사항 상세                                              | 우선순위 |
| ---------- | ------------ | ---------------------------------------------------- | ---- |
| NFR-SEC-01 | 비밀번호 보호      | 비밀번호는 솔트가 적용된 안전한 단방향 비밀번호 해시 방식으로 저장해야 한다.          | High |
| NFR-SEC-02 | 통신 암호화       | 모든 로그인 관련 통신은 TLS를 통해 암호화되어야 한다.                     | High |
| NFR-SEC-03 | 세션 식별자 보안    | 세션 식별자는 예측 불가능한 암호학적 난수를 기반으로 생성해야 한다.               | High |
| NFR-SEC-04 | 쿠키 보안        | 세션 쿠키에는 Secure, HttpOnly 및 적절한 SameSite 속성을 적용해야 한다. | High |
| NFR-SEC-05 | 세션 만료        | SSO 세션은 설정된 유효기간을 초과하면 인증에 사용할 수 없어야 한다.             | High |
| NFR-SEC-06 | 세션 고정 공격 방어  | 인증 성공 시 기존 미인증 세션 식별자를 재사용하지 않아야 한다.                 | High |
| NFR-SEC-07 | 무차별 대입 공격 방어 | 반복적인 로그인 시도에 대한 제한 정책을 적용해야 한다.                      | High |
| NFR-SEC-08 | 사용자 열거 방지    | 인증 실패 응답 및 응답 시간 차이를 통해 계정 존재 여부를 쉽게 추론할 수 없어야 한다.   | High |
| NFR-SEC-09 | 민감 정보 보호     | 비밀번호, 세션 식별자 및 토큰 원문이 로그에 기록되지 않아야 한다.               | High |
| NFR-SEC-10 | CSRF 방어      | 로그인 요청에 대한 위조 요청을 방지할 수 있어야 한다.                      | High |

### **3.2 성능 (Performance)**

| ID         | 요구사항명        | 측정 기준 (초안)                              | 우선순위   |
| ---------- | ------------ | --------------------------------------- | ------ |
| NFR-PER-01 | 사용자 인증 응답 시간 | ID/PW 인증 요청의 P95 응답 시간이 1초 이하여야 한다.     | High   |
| NFR-PER-02 | 세션 검증 응답 시간  | 기존 SSO 세션 검증의 P95 응답 시간이 100ms 이하여야 한다. | High   |
| NFR-PER-03 | 동시 사용자 처리    | 1,000개의 동시 활성 SSO 세션을 지원해야 한다.          | Medium |
| NFR-PER-04 | 인증 처리량       | 초당 100건의 신규 로그인 요청을 처리할 수 있어야 한다.       | Medium |

응답 시간은 사용자 입력 시간과 외부 OIDC 처리 시간을 제외한 CILS 서버 내부 처리 시간을 기준으로 합니다. 부하 테스트 환경과 비밀번호 해시 비용은 추후 확정해야 합니다.

### **3.3 가용성 (Availability)**

| ID         | 요구사항명      | 요구사항 상세                                          | 우선순위   |
| ---------- | ---------- | ------------------------------------------------ | ------ |
| NFR-AVL-01 | 서비스 가용성    | 로그인 서비스는 월간 99.9% 이상의 가용성을 제공해야 한다.              | High   |
| NFR-AVL-02 | 단일 장애점 최소화 | 단일 애플리케이션 서버의 장애로 전체 로그인 서비스가 중단되지 않아야 한다.       | High   |
| NFR-AVL-03 | 세션 연속성     | 개별 애플리케이션 서버가 재시작되더라도 유효한 SSO 세션을 재사용할 수 있어야 한다. | High   |
| NFR-AVL-04 | 장애 복구      | 로그인 서버 장애 발생 시 60초 이내에 서비스가 복구되어야 한다.            | Medium |

### **3.4 확장성 (Scalability)**

| ID         | 요구사항명     | 요구사항 상세                                               | 우선순위 |
| ---------- | --------- | ----------------------------------------------------- | ---- |
| NFR-SCA-01 | 수평 확장     | 로그인 요청 증가 시 애플리케이션 서버를 수평 확장할 수 있어야 한다.               | High |
| NFR-SCA-02 | 분산 세션     | 다중 서버 환경에서도 동일한 SSO 세션을 조회하고 검증할 수 있어야 한다.            | High |
| NFR-SCA-03 | 연동 서비스 확장 | 새로운 Client Application을 추가할 때 핵심 로그인 로직을 수정하지 않아야 한다. | High |

### **3.5 변경 용이성 (Modifiability)**

| ID         | 요구사항명    | 요구사항 상세                                               | 우선순위   |
| ---------- | -------- | ----------------------------------------------------- | ------ |
| NFR-MOD-01 | 인증 방식 확장 | MFA, OTP 등의 인증 방식을 추가할 때 기존 로그인 흐름에 대한 변경을 최소화해야 한다.  | Medium |
| NFR-MOD-02 | 저장소 독립성  | 저장 기술 변경 시 핵심 로그인 비즈니스 로직의 수정이 필요하지 않아야 한다.           | High   |
| NFR-MOD-03 | OIDC 독립성 | OIDC 프레임워크의 내부 구현 변경이 핵심 사용자 인증 로직에 미치는 영향을 최소화해야 한다. | High   |
| NFR-MOD-04 | 정책 변경    | 세션 유효기간과 로그인 시도 제한 정책을 소스 코드 변경 없이 설정할 수 있어야 한다.      | Medium |

### **3.6 상호운용성 (Interoperability)**

| ID         | 요구사항명      | 요구사항 상세                                        | 우선순위 |
| ---------- | ---------- | ---------------------------------------------- | ---- |
| NFR-INT-01 | 표준 프로토콜 준수 | 연동 애플리케이션과의 인증 연동은 OIDC 표준을 준수해야 한다.           | High |
| NFR-INT-02 | 플랫폼 독립성    | 연동 애플리케이션의 개발 언어 및 프레임워크에 관계없이 인증 연동이 가능해야 한다. | High |

### **3.7 관측 가능성 (Observability)**

| ID         | 요구사항명   | 요구사항 상세                                  | 우선순위   |
| ---------- | ------- | ---------------------------------------- | ------ |
| NFR-OBS-01 | 인증 모니터링 | 로그인 성공률, 실패율, 처리량 및 응답 시간을 측정할 수 있어야 한다. | Medium |
| NFR-OBS-02 | 장애 추적   | 로그인 요청별 식별자를 통해 장애 발생 지점을 추적할 수 있어야 한다.  | Medium |
| NFR-OBS-03 | 감사 추적성  | 인증 이력의 비인가 접근 및 변경을 방지해야 한다.             | High   |

### **3.8 사용성 (Usability)**

| ID         | 요구사항명  | 요구사항 상세                                                             | 우선순위   |
| ---------- | ------ | ------------------------------------------------------------------- | ------ |
| NFR-USA-01 | 인증 편의성 | 유효한 SSO 세션이 존재하는 경우 정책상 재인증이 필요한 상황을 제외하고 추가적인 사용자 입력을 요구하지 않아야 한다. | High   |
| NFR-USA-02 | 오류 안내  | 인증 실패 시 사용자가 재로그인할 수 있도록 이해 가능한 안내 메시지를 제공해야 한다.                    | Medium |

## **4. ADD 품질 속성 시나리오 (QA Scenario)**

ADD에서는 단순히 비기능 요구사항을 나열하는 것보다 품질 속성 시나리오로 구체화하는 것이 중요합니다.

### **QA-01. 사용자 인증 성능**

| 구성 요소            | 내용                    |
| ---------------- | --------------------- |
| Source           | 사용자                   |
| Stimulus         | ID/PW 기반 로그인 요청       |
| Artifact         | AuthenticationService |
| Environment      | 정상 운영 및 목표 부하 환경      |
| Response         | 사용자 인증 및 SSO 세션 생성    |
| Response Measure | P95 응답 시간 1초 이하       |

### **QA-02. SSO 세션 재사용 성능**

| 구성 요소            | 내용                                         |
| ---------------- | ------------------------------------------ |
| Source           | 연동 애플리케이션을 이용하는 사용자                        |
| Stimulus         | 기존 SSO 세션을 가진 상태에서 로그인 요청                  |
| Artifact         | SsoSessionService                          |
| Environment      | 정상 운영 환경                                   |
| Response         | 기존 세션을 검증하고 인증 상태 재사용                      |
| Response Measure | 세션 검증 P95 응답 시간 100ms 이하, 불필요한 자격 증명 입력 0회 |

### **QA-03. 무차별 대입 공격 방어**

| 구성 요소            | 내용                                 |
| ---------------- | ---------------------------------- |
| Source           | 비인가 사용자                            |
| Stimulus         | 반복적인 로그인 실패 요청                     |
| Artifact         | AuthenticationService 및 인증 보호 컴포넌트 |
| Environment      | 정상 운영 환경                           |
| Response         | 실패 횟수 감지 및 로그인 시도 제한               |
| Response Measure | 설정된 제한 임계치 도달 시 후속 요청 제한           |

### **QA-04. 로그인 서버 장애**

| 구성 요소            | 내용                              |
| ---------------- | ------------------------------- |
| Source           | 시스템 내부 장애                       |
| Stimulus         | 로그인 애플리케이션 서버 1대의 장애            |
| Artifact         | CILS 로그인 시스템                    |
| Environment      | 다중 서버 운영 환경                     |
| Response         | 정상 서버를 통한 요청 처리 및 기존 세션 유지      |
| Response Measure | 60초 이내 복구, 장애 이전에 저장된 유효한 세션 유지 |

### **QA-05. 세션 저장소 변경**

| 구성 요소            | 내용                                         |
| ---------------- | ------------------------------------------ |
| Source           | 개발자                                        |
| Stimulus         | SSO 세션 저장 기술 변경                            |
| Artifact         | SsoSessionRepository                       |
| Environment      | 유지보수 환경                                    |
| Response         | 저장소 구현체 및 설정 변경                            |
| Response Measure | LoginService 및 AuthenticationService 수정 0건 |

## **5. 아키텍처 드라이버 (Architectural Drivers)**

모든 비기능 요구사항을 ADD의 설계 드라이버로 선정할 필요는 없습니다. 아키텍처 구조에 큰 영향을 미치는 ASR(Architecturally Significant Requirements)을 우선적으로 선정하는 것이 좋습니다.

| Driver ID | 품질 속성            | 관련 요구사항        | 아키텍처 영향도 |
| --------- | ---------------- | -------------- | -------- |
| AD-01     | Security         | NFR-SEC-01\~10 | 매우 높음    |
| AD-02     | Performance      | NFR-PER-01, 02 | 높음       |
| AD-03     | Availability     | NFR-AVL-01\~04 | 매우 높음    |
| AD-04     | Scalability      | NFR-SCA-01, 02 | 매우 높음    |
| AD-05     | Modifiability    | NFR-MOD-02, 03 | 높음       |
| AD-06     | Interoperability | NFR-INT-01, 02 | 높음       |

이러한 드라이버를 기반으로 ADD에서 검토할 아키텍처 전술(Architectural Tactics)은 다음과 같습니다.

| 품질 속성            | 아키텍처 전술 후보                                                 |
| ---------------- | ---------------------------------------------------------- |
| Security         | Authenticate Actors, Encrypt Data, Limit Access            |
| Performance      | Maintain Multiple Copies of Data, Manage Resources         |
| Availability     | Redundancy, Health Monitoring, Failover                    |
| Scalability      | Stateless Application Server, Load Balancing               |
| Modifiability    | Encapsulate, Use an Intermediary, Abstract Common Services |
| Interoperability | Standard Interface, Adapter                                |

## **6. 기능 요구사항과 DCD 추적성**

| 설계 클래스                  | 관련 기능 요구사항              |
| ----------------------- | ----------------------- |
| `LoginController`       | FR-LOGIN-05, 06, 12, 14 |
| `LoginService`          | FR-LOGIN-04, 13         |
| `AuthenticationService` | FR-LOGIN-07, 08, 09     |
| `UserRepository`        | FR-LOGIN-07             |
| `PasswordEncoder`       | FR-LOGIN-09             |
| `SsoSessionService`     | FR-LOGIN-02, 03, 10     |
| `SsoSessionRepository`  | FR-LOGIN-02, 11         |
| `SsoSession`            | FR-LOGIN-03, 10         |
| `User`                  | FR-LOGIN-08             |
| `OIDC Framework`        | FR-LOGIN-01, 13         |

이번 요구사항 도출을 통해 기존 DCD에 반영되지 않은 책임도 식별할 수 있습니다.

- `LoginAttemptService` : 로그인 시도 제한
- `AuthenticationAuditService` : 인증 이력 관리
- `OidcAuthenticationAdapter` : OIDC 프레임워크와 핵심 인증 로직 간 연동

이 클래스들은 구현 확정 사항이 아니라 이후 ADD 및 DCD 정교화 과정에서 검토할 후보입니다.

## **7. 설계 제약사항 (Constraints)**

품질 속성과 별도로 관리할 설계 제약사항입니다.

| ID     | 제약사항                                |
| ------ | ----------------------------------- |
| CON-01 | 개발 방법론은 RUP를 적용한다.                  |
| CON-02 | 소프트웨어 아키텍처 설계는 ADD를 적용한다.           |
| CON-03 | Java를 기반으로 시스템을 구현한다.               |
| CON-04 | OIDC 프로토콜 내부 구현은 블랙박스로 처리한다.        |
| CON-05 | OIDC 프로토콜 처리와 핵심 로그인 비즈니스 로직을 분리한다. |

**현재 요구사항은 FR 16개, NFR 30개, QA 시나리오 5개, 설계 제약사항 5개로 구성된 초안입니다.**

기존 PUML 첨부 파일은 만료되어 원본과 직접 대조하지 못했으며, 지금까지 논의한 로그인 DCD를 기준으로 작성했습니다. 성능 수치, 가용성 목표, 우선순위, 공격 방어 및 감사 정책은 제가 추가로 제안한 미확정 요구사항입니다. 원본 파일을 다시 첨부하면 유스케이스와 요구사항 간의 추적성을 더욱 정확하게 확보할 수 있습니다.