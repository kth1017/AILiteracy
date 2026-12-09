# 주문 버튼에서 직접 구현한 Java 에이전트까지

**최종 검토 결과** · 2026년 12월 9일. Spring MVC·트랜잭션과 AWS SDK for Java 2.x의 Bedrock 도구 호출 절차, Jenkins·Argo의 배포 역할을 각 공식 문서에서 확인했다. 클래스 이름, 주문 번호, 배포 구성은 그 동작을 설명하기 위해 설계한 예시다. 코드는 실행 흐름을 보여 주는 의사 코드다.

**질문.** 홈쇼핑 주문 앱 하나를 먼저 설계하고, 바로 그 앱의 각 단계에 LLM 기반 에이전트를 도입하면 무엇을 어떻게 바꾸는가? 에이전트는 Spring AI 없이 직접 구현한다. 고객 요청부터 주문 확정과 응답까지의 흐름 및 최종 아키텍처는 어떻게 생기는가?

## 1. 기준이 되는 Spring Boot 주문 앱

로그인한 고객이 상품 A 상세 화면에서 수량 1을 골라 주문한다. A는 상품을 유일하게 가리키는 ID이고 최초 재고는 3개다. 이 예시에서 주문 완료는 **주문 접수와 재고 차감의 커밋**을 뜻한다. 결제·배송은 이후 업무다.

| 배포 경계 | 이 앱의 구성 |
| --- | --- |
| 화면 티어 | 웹·모바일 주문 화면. 상품 ID와 수량을 담아 백엔드에 HTTPS 요청을 보낸다. |
| 애플리케이션 티어 | Amazon EKS의 Pod에서 Spring Boot 앱이 실행된다. 이 앱 안의 Controller는 HTTP 입출력, Service는 업무 규칙, Repository는 DB 접근을 담당한다. |
| 데이터 티어 | PostgreSQL의 `inventory`에 재고를, `orders`에 주문을 저장한다. |

따라서 **3티어는 화면·애플리케이션·데이터의 배포 경계**이고, **Controller·Service·Repository는 애플리케이션 티어 내부의 코드 구조**다. EKS는 여기서 Kubernetes 클러스터를 운영하는 서비스다. [Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)

| 단계 | 기준 앱에서 일어나는 일 |
| --- | --- |
| ① 입력 | 화면이 `POST /orders`와 `{"productId":"A","quantity":1}`을 보낸다. 고객은 버튼을 눌러 작업의 종류까지 지정했다. |
| ② HTTP 라우팅 | Spring Security가 사용자 신원을 확인한다. Spring MVC의 `DispatcherServlet`은 핸들러 매핑과 어댑터를 통해 `OrderController.create()`를 실행한다. |
| ③ 업무 선택 | 컨트롤러가 `orderService.placeOrder(customer, "A", 1)`를 호출한다. 이 엔드포인트에서 호출할 메서드는 개발자가 정했다. |
| ④ 업무 실행 | `OrderService`가 수량과 권한을 확인한다. `InventoryRepository`가 충분한 재고가 있을 때만 차감하고, `OrderRepository`가 주문을 저장한다. 한 트랜잭션에서 둘 다 커밋되면 재고는 2개, 주문 번호는 예시로 731이다. |
| ⑤ 응답 | 컨트롤러가 `201 Created`와 주문 번호를 반환한다. 화면이 주문 접수 결과를 표시한다. |
| ⑥ 개발 | 개발자가 기능 브랜치에서 컨트롤러·서비스·저장소와 테스트를 작성하고 리뷰 후 `main`에 병합한다. |
| ⑦ 지속적 통합(CI) | Jenkins가 변경을 빌드·테스트한다. 통과한 `main` 버전으로 컨테이너 이미지를 게시하고 배포용 Git 저장소의 이미지 식별자를 갱신한다. |
| ⑧ 지속적 배포(CD) | Argo CD가 Git에 선언한 상태를 클러스터에 반영한다(GitOps). Argo Rollouts가 기존 버전(Blue)이 요청을 받는 동안 새 버전(Green)을 띄우고, 검증 후 운영 트래픽을 전환한다. |

Spring의 요청 처리와 트랜잭션은 서로 다른 책임이다. 배포에서도 Jenkins는 빌드와 검증, Argo CD는 상태 동기화, Argo Rollouts는 트래픽 전환을 담당한다. 질문에 나온 AWS CodeDeploy의 기본 배포 대상은 EC2·온프레미스, ECS, Lambda다. 이 예제에서는 Kubernetes Pod라는 조건에 맞춰 Argo를 선택했다. [Spring MVC 요청 처리](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/sequence.html) · [Spring 트랜잭션](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) · [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/) · [CodeDeploy 배포 대상](https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html)

## 2. 같은 앱을 ①부터 차례로 바꾼다

### ① 화면이 자연어로 요청을 보낸다

고객이 **“A 한 개 주문해 줘”**라고 입력하면 화면은 `POST /assistant/messages`에 `{"text":"A 한 개 주문해 줘","messageId":"m42"}`를 보낸다. 이 예시에서 메시지 하나는 최대 한 건의 주문을 의뢰할 수 있다. 화면은 같은 메시지를 재전송할 때 같은 ID를 쓴다. “A가 몇 개 남았어?”도 같은 URL로 보낼 수 있다. **효과는 하나의 입력창에서 조회와 주문을 모두 표현할 수 있다는 것**이다.

### ② Spring이 요청을 에이전트 코드에 넘긴다

`DispatcherServlet → AgentController.message() → OrderAgent.run()`이 새 호출 경로다. 컨트롤러가 메시지, 메시지 ID, 서버가 인증한 고객 정보를 넘긴다. URL과 HTTP 메서드로 컨트롤러를 찾는 과정은 여기서 끝난다. **메시지의 의미를 보고 어느 업무를 수행할지 정하는 과정**은 다음 단계다. 고객의 신원은 서버에서 가져와 실제 주문 호출에 사용한다.

### ③ 직접 작성한 Java 루프가 모델에 다음 행동을 요청한다

개발자가 `OrderAgent`에 **에이전트 루프**를 작성한다. 루프는 지금까지의 메시지로 모델을 호출하고, 응답을 보고 도구를 실행하거나 고객에게 답하고 종료한다. **AWS SDK for Java 2.x**는 이 루프가 원격 모델을 호출할 때 쓰는 라이브러리다. `BedrockRuntimeClient.converse()`에 전달할 입력은 다음과 같다. [Java SDK의 BedrockRuntimeClient](https://docs.aws.amazon.com/java/api/latest/software/amazon/awssdk/services/bedrockruntime/BedrockRuntimeClient.html) · [Bedrock Converse 요청](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)

| 요청 필드 | 이 주문에서 보내는 내용 |
| --- | --- |
| `modelId` | 도구 호출을 지원하는 Bedrock 모델의 식별자 또는 추론 프로필 |
| `system` | “재고를 물으면 조회한다. 주문 요청에 필요한 정보가 부족하면 물어본다. 주문 접수는 실제 도구 결과에 근거해 안내한다.”라는 시스템 지침 |
| `messages` | 첫 호출에는 고객 문장, 후속 호출에는 이전 모델 응답과 도구 실행 결과까지 포함한 대화 이력 |
| `toolConfig` | 도구 이름, 설명, 입력 형식(JSON Schema). `getStock`은 문자열 `productId`, `placeOrder`는 문자열 `productId`와 양의 정수 `quantity`를 받도록 정의한다. |

모델이 `toolUseId=u1, name=placeOrder, input={"productId":"A","quantity":1}`을 반환할 수 있다. **이 시점의 재고는 여전히 3개다.** 모델이 반환한 것은 Java 메서드 호출에 필요한 데이터다. 같은 URL로 들어온 “A가 몇 개 남았어?”에는 `getStock`이 어울린다. 개발자가 가능한 행동을 정의하고, 모델이 입력과 중간 결과를 바탕으로 그중 하나를 선택한다. [AWS의 클라이언트 측 도구 호출](https://docs.aws.amazon.com/bedrock/latest/userguide/tool-use-client-side.html)

### ④ 도구 이름을 실제 Java 메서드에 연결하고 주문을 커밋한다

개발자가 **도구 등록부**(`ToolRegistry`)에 이름·입력 명세·Java 핸들러를 한 쌍으로 등록한다. **도구 실행기**(`ToolExecutor`)는 등록된 이름인지 확인하고 입력과 실행 권한을 검증한 뒤 해당 핸들러를 호출한다.

| 도구 | 실행기가 호출하는 코드 | 데이터에 일어나는 일 |
| --- | --- | --- |
| `getStock` | `InventoryService.getStock(productId)` | 현재 재고를 읽는다. |
| `placeOrder` | `OrderService.placeOrder(customer, productId, quantity, orderKey)` | 재고 차감과 주문 저장을 하나의 트랜잭션으로 커밋한다. |

주문 트랜잭션에서는 해당 상품의 `available >= quantity` 조건을 만족하는 행만 차감한다. 갱신된 행이 0개면 품절 등 실패로 처리한다. 1개면 주문을 저장해 함께 커밋한다. 주문번호 731이 확정되고 재고가 2개가 되는 지점이다. 미리 조회한 재고가 동시 주문으로 바뀌어도 주문 시점의 조건이 적용된다. 모델의 응답을 기다리는 동안에는 이 트랜잭션을 열어 두지 않는다. [Spring 트랜잭션](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) · [PostgreSQL의 동시 갱신](https://www.postgresql.org/docs/current/transaction-iso.html)

중복 주문은 별도로 다룬다. 이 설계에서 주문 서비스는 인증된 고객과 메시지 ID로 구성한 업무 키를 DB의 유일성 제약으로 보호하고, 같은 주문 내용의 재시도에는 기존 주문 결과를 돌려준다. 같은 키에 다른 인자가 들어오면 충돌로 처리한다. **업무 키는 재실행이 한 번의 주문으로 귀결되게 하는 멱등성 키**이고, **`toolUseId`는 모델의 특정 호출 요청과 그 결과를 짝짓는 ID**다. [AWS의 멱등 API 설계](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

### ⑤ 결과를 모델에 돌려주고 고객에게 응답한다

`OrderAgent`는 모델이 보낸 `assistant` 메시지 전체를 이력에 넣는다. 다음으로 같은 `toolUseId=u1`에 `{"status":"CREATED","orderId":731}`을 붙인 `toolResult`를 `user` 역할의 메시지로 추가하고 다시 `Converse`를 호출한다. 여기서 `user`는 Bedrock 메시지 형식의 역할 값이다. 고객이 채팅창에 다시 입력한 횟수는 0회다. [AWS 도구 결과 메시지 예제](https://docs.aws.amazon.com/bedrock/latest/userguide/tool-use-client-side.html)

직접 작성할 루프를 Java 의사 코드로 줄이면 다음과 같다. `executeAll`은 모델 메시지 안의 각 도구 요청에 대해 같은 ID의 결과 블록을 하나씩 만든다. 예시의 `run`에는 인증된 고객, 업무 키, 확인된 업무 결과가 들어 있다.

```java
for (int step = 0; step < maxSteps; step++) {
    var response = bedrock.converse(request(modelId, system, messages, registry.specs()));
    var assistant = response.output().message();
    messages.add(assistant);

    switch (response.stopReason()) {
        case TOOL_USE -> {
            var results = executor.executeAll(assistant.content(), run);
            messages.add(userMessageWithToolResults(results));
        }
        case END_TURN -> { return replyFrom(assistant, run.verifiedOutcome()); }
        default -> { return handleInterruptedRun(run); }
    }
}
return handleStepLimit(run);
```

고객에게는 “A 1개가 접수됐습니다. 주문 번호는 731입니다”라는 문장과 주문 영수증을 표시한다. 주문 번호와 성공 표시는 서비스가 반환한 구조화된 결과에서 채운다. 커밋 후 두 번째 모델 호출만 실패해도 앱은 그 영수증으로 응답할 수 있다. 품절이면 품절 결과를, 입력이 모호하면 추가 질문을 전달한다. 성공 예시는 **고객 요청 1회, 모델 추론 2회, 주문 도구 실행 1회, 업무 트랜잭션 커밋 1회**다. 다른 요청에서는 호출 횟수가 달라진다. [Bedrock 종료 사유](https://docs.aws.amazon.com/java/api/latest/software/amazon/awssdk/services/bedrockruntime/model/StopReason.html)

### ⑥ 개발자가 버전 관리하는 대상이 늘어난다

기능 브랜치에는 주문 서비스 변경뿐 아니라 `OrderAgent`의 반복·종료 코드, 프롬프트, 도구 명세와 핸들러, 모델 식별자 설정, 예제 입력과 기대 행동도 포함한다. 이전 문답에서 본 Spring AI 방식은 `ChatClient`와 `@Tool`로 이 연결의 상당 부분을 프레임워크에 맡겼다. 이번 구성에서는 Java 루프와 등록부가 그 자리를 맡으므로 각 모델 요청과 실행 조건을 개발자가 직접 읽고 바꿀 수 있다. 대신 호출 이력 구성, 시간 초과, 알 수 없는 도구, 반복 제한도 직접 처리한다. [Spring AI의 도구 호출 흐름](https://docs.spring.io/spring-ai/reference/api/tools.html)

### ⑦ Jenkins에서 업무 코드와 모델 행동을 각각 검증한다

코드 테스트는 모델 응답을 고정한 대역으로 반복 가능하게 수행한다. 특히 “주문 커밋 후 마지막 모델 호출 시간 초과”에서 중복 주문 없이 같은 영수증을 돌려주는지 확인한다. 별도의 **에이전트 평가**는 테스트 환경에서 실제 모델과 대표 문장을 사용해 도구 선택, 인자, 최종 업무 상태를 확인한다. “A 재고 알려 줘”는 읽기만 수행, “A 한 개 주문”은 한 건 생성, “재고 0인데 한 개 주문”은 생성 0건이 기대 결과다. 같은 입력을 반복해 행동의 변동도 관찰할 수 있다. [Jenkins Pipeline](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/)

### ⑧ EKS의 새 버전을 검증하고 트래픽을 전환한다

배포하는 이미지는 새 Java 에이전트 코드를 포함한 Spring Boot 앱이다. Argo CD가 새 이미지가 적힌 Git 선언을 반영하고, Argo Rollouts의 미리보기 서비스가 Green Pod로 연결된다. 격리된 테스트 주문으로 Green의 Bedrock 호출 권한, 왕복 시간, 도구 실행과 최종 응답을 확인한 뒤 운영 서비스를 전환한다. Bedrock 모델은 AWS에서 추론한다. 개발자가 이 사례에서 직접 배포하는 것은 모델을 사용하는 **애플리케이션**이다. [Argo CD의 동기화](https://argo-cd.readthedocs.io/en/stable/#how-it-works) · [Argo Rollouts의 BlueGreen](https://argo-rollouts.readthedocs.io/en/stable/features/bluegreen/)

## 3. 최종 아키텍처

### 무엇이 어디서 실행되는가?

```mermaid
flowchart TD
    UI["고객의 주문 화면"]
    subgraph APP["Amazon EKS · Spring Boot Pod 한 개의 내부"]
        MVC["DispatcherServlet → AgentController"]
        AG["OrderAgent · 직접 작성한 Java 루프"]
        REG["ToolRegistry · 도구 명세와 핸들러"]
        SDK["BedrockRuntimeClient · AWS SDK"]
        EX["ToolExecutor · 입력과 실행 권한 검증"]
        STOCK["InventoryService · 재고 조회"]
        ORDER["OrderService · 주문 트랜잭션"]
        REPO["InventoryRepository / OrderRepository"]
        MVC --> AG
        AG -->|도구 명세 읽기| REG
        AG -->|모델 호출| SDK
        AG -->|도구 요청 전달| EX
        EX -->|등록된 핸들러 찾기| REG
        EX -->|getStock| STOCK
        EX -->|placeOrder| ORDER
        STOCK --> REPO
        ORDER --> REPO
    end
    UI -->|HTTPS| MVC
    SDK <-->|Converse| FM["Amazon Bedrock Runtime · LLM 추론"]
    REPO <-->|SQL| DB[("PostgreSQL · 재고와 주문")]
```

같은 Pod 안의 화살표는 자바 코드 사이의 호출이다. 네트워크를 건너는 주요 경계는 화면과 서버, SDK와 Bedrock, Repository와 DB다. 모델에는 도구 명세가 전달되고 앱에는 도구 요청이 돌아온다. 이 예시의 도구는 같은 프로세스의 Java 메서드다. 별도 서비스에서 도구를 제공할 때에는 HTTP API나 MCP를 연결하는 설계도 가능하다. 에이전트 실행을 별도로 위탁하려는 경우 AgentCore Runtime이 호스팅 선택지다. [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)

### “A 한 개 주문해 줘”를 시간순으로 따라가면?

```mermaid
sequenceDiagram
    actor U as 고객 화면
    participant A as 컨트롤러와 OrderAgent
    participant M as Bedrock 모델
    participant S as 실행기와 OrderService
    participant D as PostgreSQL
    U->>A: A 한 개 주문해 줘
    A->>M: 첫 Converse · 지침과 메시지와 도구 명세
    M-->>A: toolUse u1 · placeOrder(A, 1)
    Note over A,D: 아직 재고 3개
    A->>S: 검증 후 핸들러 실행 · 고객과 업무 키 전달
    S->>D: 조건부 재고 차감과 주문 저장
    D-->>S: 커밋 성공 · 주문 731, 재고 2개
    S-->>A: CREATED · 주문 731
    A->>M: 두 번째 Converse · 이력과 toolResult u1
    M-->>A: END_TURN · 고객에게 보낼 문장
    A-->>U: 주문 접수 안내와 주문번호 731
```

### 어떤 경로로 이 버전을 배포하는가?

```mermaid
flowchart TD
    SOURCE["기능 브랜치 → 리뷰 → main"]
    CI["Jenkins · 테스트 및 에이전트 평가"]
    IMG["컨테이너 레지스트리 · 이미지 게시"]
    GIT["배포용 Git · 이미지 버전 갱신"]
    CD["Argo CD · EKS에 선언 반영"]
    GREEN["Argo Rollouts · Green 준비와 미리보기 검증"]
    LIVE["운영 Service · Blue에서 Green으로 전환"]
    SOURCE --> CI
    CI --> IMG
    CI --> GIT
    GIT --> CD
    CD --> GREEN
    IMG -. 이미지 내려받기 .-> GREEN
    GREEN --> LIVE
```

## 실무 이해를 확인할 질문

**주문 도구가 성공한 직후 모델 응답이 끊기면, 재시도에서는 무엇을 다시 호출하는가?** 인증된 고객과 업무 키로 주문 결과를 먼저 확인한다. 731번이 커밋되어 있으면 영수증을 반환하고, 자연어 문구가 필요할 때만 결과로 모델을 다시 호출할 수 있다. 이어서 **재고만 묻는 요청**에 대해 HTTP 라우팅, 모델이 고른 도구, 실제 SQL, 주문 생성 건수(0건)를 각기 짚을 수 있으면 읽기 경로와 쓰기 경로를 개발자와 논의할 수 있다.
