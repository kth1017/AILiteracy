# 에이전트는 어떻게 판단하고 어디서 실행되는가?

**최종 검토 결과** · 2026년 12월 9일 기준. 에이전트 제품의 실행 방식은 각 개발사의 문서, MCP는 2026-07-28 명세, Bedrock·AgentCore는 AWS 개발자 안내서와 대조했다. 피클은 공개된 기능과 모델의 역할까지 확인했다. 아래는 대화 순서에 따라 겹치는 질문을 합쳐 재구성한 문답이다.

## 1. 개발자가 스킬로 지침을 주고 LLM이 실제 행동을 지시한다는 이해가 맞을까?

**LLM 기반 에이전트**에서는 대규모 언어 모델(LLM)이 목표와 중간 결과를 보고 다음 단계를 고른다. 상품 옵션을 다시 물을 수도 있고, 주문 조회 도구 이름과 입력값(인자)을 담은 **도구 호출**을 생성할 수도 있다. 에이전트 실행 코드가 허용된 도구를 호출하고 결과를 모델에 돌려주면, 모델은 답하거나 도구를 더 요청한다. 이 반복이 **에이전트 루프**다. 같은 도구를 사용해도 개발자가 단계와 분기를 미리 코드로 정해 두면 **워크플로**에 해당한다. [Anthropic의 설계 구분](https://www.anthropic.com/research/building-effective-agents) · [Strands의 에이전트 루프](https://strandsagents.com/docs/user-guide/sdk/agents/agent-loop/)

지침을 주는 방법에는 전체 대화에 적용하는 기본 지침과 업무별로 불러오는 **스킬(Agent Skill)**이 있다. 스킬은 `SKILL.md`에 절차를 적고 필요하면 스크립트·참고 자료를 더한 묶음이다. “환불 전 배송 상태를 확인하라”는 스킬에 적을 수 있고, 실제 주문을 읽고 환불 가능 여부를 검사하는 기능은 도구와 주문 서비스가 제공한다. [Agent Skills 명세](https://agentskills.io/specification)

## 2. LLM 없이도 에이전트를 만드는가?

AI에서 **에이전트**는 환경을 관찰하고 행동하는 주체다. 무엇이 행동을 결정하는지를 기준으로 다음과 같은 구현을 비교할 수 있다. 한 시스템이 여러 방법을 조합할 수도 있다. [러셀·노빅의 에이전트 분류](https://aima.cs.berkeley.edu/slides-pdf/chapter02.pdf)

| 방식 | 결정하는 방법과 실제 사례 |
| --- | --- |
| 규칙 기반 | 관찰한 조건에 대응하는 행동을 실행한다. 게임 캐릭터는 행동 트리(Behavior Tree)에 적힌 조건과 우선순위에 따라 순찰하거나 플레이어를 추격할 수 있다. [Unreal Engine의 행동 트리](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine---overview) |
| 탐색·계획 기반 | 목표까지 갈 수 있는 경로들을 비교한다. 로봇 내비게이션 시스템 Nav2의 Smac Planner는 A* 계열 알고리즘으로 경로를 계산하는 구성요소다. [Nav2의 Smac Planner](https://github.com/ros-navigation/navigation2/blob/main/nav2_smac_planner/README.md) |
| 강화학습(Reinforcement Learning, RL) 기반 | 보상을 바탕으로 어떤 행동이 장기적으로 유리한지 학습한다. 바둑의 AlphaGo Zero는 자가 대국으로 학습한 신경망과 트리 탐색을 결합해 다음 수를 골랐다. [AlphaGo Zero 원 논문](https://www.nature.com/articles/nature24270) |

## 3. 코딩 에이전트란 무엇이고, 직접 만든 에이전트·Claude Code·Codex·OpenClaw·피클은 같은 종류일까?

**코딩 에이전트**는 소프트웨어 개발 과제를 맡아 저장소를 탐색하고 코드 편집과 테스트 실행을 수행하는 에이전트다. ‘코딩’은 에이전트가 **하는 일**, ‘LLM 기반’은 **다음 행동을 정하는 방식**, ‘직접 개발’은 **만드는 주체**를 가리킨다. 예를 들어 Java로 작성한 주문 에이전트의 업무는 쇼핑이다. [Claude Code의 실행 방식](https://code.claude.com/docs/en/how-claude-code-works) · [Codex CLI의 에이전트 루프](https://openai.com/index/unrolling-the-codex-agent-loop/)

| 비교 대상 | 공식 자료로 확인한 것 |
| --- | --- |
| Strands Agents SDK와 직접 구현 | Strands는 에이전트를 만드는 개발 도구다. SDK가 모델 호출과 도구 실행의 반복을 제공한다. 같은 흐름을 Java 등으로 직접 구현할 수도 있고, 고정 절차를 선택할 수도 있다. [Strands SDK](https://strandsagents.com/docs/user-guide/sdk/agents/agent-loop/) |
| Claude Code와 Codex | 개발자가 사용하는 완성된 코딩 에이전트다. 모델이 파일 검색·수정·명령 실행 같은 작업을 요청하고 그 결과를 보고 다음 단계를 고른다. [Claude Code](https://code.claude.com/docs/en/how-claude-code-works) · [Codex](https://openai.com/index/unrolling-the-codex-agent-loop/) |
| OpenClaw와 피클 | 개인 비서 용도로 비교할 수 있다. OpenClaw는 메시지 접수, 모델 추론, 도구 실행, 응답으로 이어지는 루프를 공개한다. 피클은 예약에 브라우저나 전화를 사용하며, 대화 응답은 LLM이 생성하고 응답 생성에 도구 결과도 전달한다고 밝힌다. 도구마다 호출 순서를 누가 정하는지까지는 피클의 해당 자료에서 확인되지 않는다. [OpenClaw 루프](https://docs.openclaw.ai/concepts/agent-loop) · [피클 업무 위임](https://pickle.com/help/tasks/delegate) · [피클 개인정보 처리방침 6절](https://pickle.com/ko/privacy-policy/2026-11-24) |

## 4. 모델과 대화하려면 MCP를 써야 할까? 모델 호출과 도구 연결은 어디서 만날까?

**모델 API**는 앱이 모델에 입력을 보내 추론 결과를 받는 인터페이스다. 예를 들어 Bedrock Converse나 OpenAI Responses API에 “이 메시지와 사용 가능한 도구 설명을 보고 답해 달라”고 요청한다. **모델 컨텍스트 프로토콜(Model Context Protocol, MCP)**은 호스트 앱의 클라이언트가 MCP 서버가 제공하는 도구·자료·프롬프트를 발견하고 이용하는 표준이다. MCP 도구를 연결했다면 앱은 그 도구 설명을 모델 API에 보내고, 모델이 고른 이름과 인자를 MCP 서버로 전달할 수 있다. [Bedrock Converse](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) · [Codex의 Responses API 사용](https://openai.com/index/unrolling-the-codex-agent-loop/) · [MCP 아키텍처](https://modelcontextprotocol.io/specification/2026-07-28/architecture)

모델의 실행 위치도 선택할 수 있다. 원격 관리형 서비스에는 SDK나 HTTPS로 요청한다. 내 컴퓨터에 모델 서버를 띄우면 앱이 `localhost` 주소로 요청할 수 있다. 같은 프로세스에서 모델을 실행한다면 Hugging Face Transformers처럼 메모리에 불러온 모델의 `generate()`를 호출한다. [Bedrock Converse와 SDK](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) · [Transformers의 로컬 모델 서버](https://huggingface.co/docs/transformers/v5.27.0/serve-cli/serving) · [프로세스 내 모델 추론](https://huggingface.co/docs/transformers/llm_tutorial)

MCP의 선택 기능인 **샘플링(Sampling)**에서는 서버가 지원 클라이언트에 모델 출력을 요청하고, 클라이언트가 모델 접근과 선택을 관리한다. 2026-07-28 명세에서 이 기능은 사용 중단 예정(deprecated)으로 지정됐다. 명세는 신규 구현에서 채택을 피하고 기존 구현은 모델 제공자 API에 직접 연결하는 방식으로 전환하도록 권고한다. [MCP 샘플링 명세](https://modelcontextprotocol.io/specification/2026-07-28/client/sampling)

같은 `getOrder` 도구를 실행하는 방법으로는 같은 프로세스의 Java 메서드 호출, 다른 서비스의 HTTP API 호출, MCP 서버의 `tools/call` 호출이 있다. 세 경우 모두 모델에 전달할 도구 이름과 입력 형식을 정의할 수 있다. 어느 연결 방식을 선택해도 인증된 사용자의 주문인지 검증하고 결과를 내는 곳은 주문 서비스다. [Bedrock의 클라이언트 측 도구 사용](https://docs.aws.amazon.com/bedrock/latest/userguide/tool-use-client-side.html) · [MCP 도구 명세](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

## 5. AgentCore에 에이전트를 만들고 세션을 시작하는 것이 Java 클래스와 인스턴스 관계일까?

**클래스**는 객체가 가질 상태와 메서드의 정의이고 **인스턴스**는 그 정의로 만든 객체다. AgentCore Runtime에는 배포한 에이전트 코드와 설정이 있고, **런타임 세션**은 세션 ID로 일련의 호출을 묶어 실행을 이어가는 단위다. ‘한 정의를 여러 번 쓴다’는 비유는 통한다. 다만 Java 객체 하나가 각 대화에 대응할지는 앱 설계에 달려 있다. 예를 들어 Spring은 `OrderAgent` 객체 하나를 공유하면서 사용자의 대화 문맥을 세션별로 분리할 수 있다. [Java의 클래스와 인스턴스](https://docs.oracle.com/javase/tutorial/java/concepts/class.html) · [AgentCore Runtime의 구성](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html)

AWS의 microVM 실행 방식에서는 같은 세션의 연속 호출이 활성 실행 환경을 공유한다. 세션의 실행 환경이 종료되면 메모리에만 둔 Java 객체도 사라진다. AWS는 Instances라는 별도 컴퓨팅 방식도 제공한다. 주문 기록은 실행 환경의 수명과 별도로 업무 데이터베이스에 저장하는 것이 이 사례의 설계다. [microVM 세션 수명](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-lifecycle-settings.html) · [AgentCore Runtime Instances](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-instances-how-it-works.html)

## 6. 그렇다면 쇼핑몰의 어느 자리에 Bedrock과 AgentCore가 들어갈까?

**Amazon Bedrock**은 여러 회사의 기반 모델을 사용해 생성형 AI 애플리케이션을 구축하는 AWS 관리형 서비스다. 이 예제는 AWS가 운영하는 모델 추론 인프라를 사용하므로 팀이 모델 가중치를 배포하거나 GPU 서버를 운영하는 부담이 줄어든다. 앱 개발자는 `BedrockRuntimeClient.converse(...)` 요청의 `modelId`로 대상 모델 또는 추론 프로파일을 고르고, 호출 주체에 필요한 AWS 접근 권한(IAM)을 설정한다. 예를 들어 `Converse`에는 `bedrock:InvokeModel` 권한이 필요하다. [Bedrock 개요](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) · [Converse API와 권한](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html)

**Amazon Bedrock AgentCore Runtime**은 개발팀의 에이전트 코드를 호스팅한다. `InvokeAgentRuntime`으로 배포된 코드에 작업을 보내면, AWS가 실행 환경의 확장과 세션 관리·격리를 맡는다. 팀은 어떤 모델과 도구를 연결할지, 어떤 조건에서 주문을 확정할지 구현한다. [AgentCore Runtime 구성과 책임](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html) · [InvokeAgentRuntime API](https://docs.aws.amazon.com/bedrock-agentcore/latest/APIReference/API_InvokeAgentRuntime.html)

- **Spring Boot 내부에서 실행하는 설계**에서는 컨트롤러가 같은 프로세스의 `OrderAgent`를 호출한다. 이 코드가 Bedrock 모델에 도구 정의를 보내고, 도구 호출 요청을 받으면 Java 핸들러를 통해 기존 주문 서비스를 사용한다.
- **AgentCore Runtime에 배포하는 설계**에서는 웹 앱이 에이전트 엔드포인트를 호출한다. 그곳에서 실행되는 코드가 모델을 호출하고 네트워크를 통해 주문 서비스에 접근한다. 이 배치에서도 주문 권한·재고·저장 결과의 책임은 주문 시스템에 있다.

**실무 이해 확인** · 상품 검색 결과, 모델의 주문 도구 호출 요청, 주문 서비스가 저장 후 발급한 주문번호 중 무엇을 근거로 고객에게 주문 완료를 알릴 수 있을까? 각 값이 어느 구성요소에서 만들어졌는지 설명한 뒤 실제 호출 순서를 따라가 본다. [Spring 주문 에이전트의 구조와 호출 순서](spring-order-agent.md)
