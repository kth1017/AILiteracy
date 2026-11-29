# LLM의 언어와 여섯 AI 개념의 관계

2026년 11월 29일까지의 질문과 답을 주제별로 정리했다. [이전 학습 기록](learning-progress.md)은 모델의 학습 방식과 MCP의 기본 구분을, [Spring 주문 앱 사례](agents-and-mcp-in-practice.md)는 요청에서 도구 실행과 응답까지의 흐름을 다룬다.

## LLM에서 ‘언어’란 무엇인가?

언어 모델은 문맥 속에서 단어나 단어 조각 같은 **토큰**이 나타나는 패턴을 학습한다. “회의는 오후 세 시에”를 입력하면 다음에 “시작합니다”가 이어질 가능성을 계산할 수 있다. 자연어뿐 아니라 소스 코드도 토큰열로 표현할 수 있다. 언어 모델이 번역문이나 코드를 쓸 수 있는 이유다. 모델을 나눌 때는 입력과 함께 **무엇을 예측하도록 학습했는지** 살핀다. 음성 인식과 음성 합성은 둘 다 말소리를 다루지만, 전자는 녹음에서 글을 얻고 후자는 글에서 말소리를 만든다. [Google의 언어 모델 설명](https://developers.google.com/machine-learning/crash-course/llm) · [WaveNet 원 논문](https://arxiv.org/abs/1609.03499)

### “ChatGPT·Claude·Gemini를 구독한다”와 “LLM을 사용한다”는 어떻게 연결되는가?

구독하는 대상은 사용자가 접하는 **제품 또는 서비스**다. 앱은 모델에 요청을 보내고, 필요에 따라 대화 기록·검색·외부 도구를 결합한다. 같은 앱에서 답변 초안을 만드는 기능은 생성형이고, 여러 자료 중 무엇을 더 조사할지 실행 중 선택하는 기능은 에이전트형일 수 있다. 구독했다는 사실만으로 어느 모델이 선택됐는지, 매 요청마다 에이전트가 움직이는지까지 알 수는 없다. Anthropic의 Research는 한 제품 기능 안에서 모델과 검색 도구, 여러 에이전트를 결합한 실제 사례다. [Anthropic Research 설계](https://www.anthropic.com/research/multi-agent-research-system)

### 유명한 LLM들은 모두 멀티모달인가? 좋은 임베딩만 있으면 이미지를 만들 수 있는가?

**모달리티**는 텍스트·이미지·음성·영상처럼 정보가 표현되는 형태다. 사진을 보고 설명문을 쓰는 모델과 사진을 만들어 내는 모델은 출력이 다르다. 텍스트 전용 LLM을 쓰는 앱도 음성 인식기로 녹음을 글로 바꿔 LLM에 전달하거나, 이미지 생성 도구에 지시를 보내 그림을 반환할 수 있다. 모델 자체의 입출력과 앱 전체의 입출력을 따로 확인해야 한다.

임베딩은 정보를 숫자 벡터로 표현한다. 벡터를 만들었다는 사실만으로 LLM이 그 벡터의 의미를 읽거나 이미지 픽셀을 합성하는 능력이 생기지는 않는다. 예컨대 Llama 3.2 Vision에는 시각 정보를 언어 모델에 연결하도록 학습한 구성요소가 들어간다. 반면 원래의 Nano Banana는 Google이 **Gemini 2.5 Flash Image**라는 이름으로 발표한 이미지 생성·편집 모델이다. [Meta의 비전 모델 카드](https://huggingface.co/meta-llama/Llama-3.2-11B-Vision-Instruct) · [Google의 Nano Banana 발표](https://developers.googleblog.com/en/introducing-gemini-2-5-flash-image/)

아래는 질문에 나온 이름을 **공개 당시의 특정 버전**과 짝지은 예다. 실제 개발에서는 쓸 버전의 모델 카드에서 지원 입력과 출력을 각각 확인한다.

| 모델 계열 | 특정 버전에서 확인한 기능 |
| --- | --- |
| GPT | GPT-4.1은 텍스트·이미지를 받아 텍스트를 출력한다. 별도로 공개된 gpt-oss-20b·120b는 텍스트 전용이다. [GPT-4.1 문서](https://developers.openai.com/api/docs/models/gpt-4.1) · [gpt-oss 모델 카드](https://openai.com/index/gpt-oss-model-card/) |
| Claude | Claude 3은 텍스트와 이미지를 입력받아 텍스트로 답한다. [Claude 3 모델 카드](https://www-cdn.anthropic.com/de8ba9b01c9ab7cbabf5c33b80b7bbc618857627/ModelCardClaude3.pdf) |
| Gemini | Gemini 2.5 Flash Image는 텍스트 지시로 이미지를 만들거나 입력 이미지를 편집한다. [Google 출시 설명](https://developers.googleblog.com/en/introducing-gemini-2-5-flash-image/) |
| Grok | Grok-1.5V는 사진·문서·차트를 보고 그 내용에 관한 질문에 답하는 기능으로 소개됐다. [xAI 발표](https://x.ai/news/grok-1.5v) |
| Llama | Llama 3.2의 1B·3B는 텍스트 모델이고, 11B·90B Vision은 이미지도 입력받는다. [Meta의 Llama 3.2 발표](https://ai.meta.com/blog/llama-3-2-connect-2024-vision-edge-mobile-devices/) |
| DeepSeek | DeepSeek-VL2는 이미지 질의응답과 문서·표 이해를 지원한다. [DeepSeek-VL2 공식 저장소](https://github.com/deepseek-ai/DeepSeek-VL2) |
| Qwen | Qwen2.5-Omni는 텍스트·이미지·음성·영상을 입력받고 텍스트와 음성으로 응답할 수 있다. [Qwen 팀의 모델 설명](https://qwenlm.github.io/blog/qwen2.5-omni/) |

## 여섯 개념은 각각 무엇의 한 종류인가?

“Java는 프로그래밍 **언어**다”와 “Spring은 Java를 **사용**한다”의 관계가 다르듯, 아래 여섯 용어도 서로 연결되는 동사가 다르다. LLM은 AI 모델의 **한 종류**다. 에이전트는 모델을 **사용**할 수 있다. 생성형은 **무엇을 만들어 내는지**, 에이전트형은 **어떻게 다음 행동을 고르는지**, AIOps는 **어느 업무에 AI를 적용하는지**를 설명한다.

```mermaid
flowchart LR
    LLM["LLM"] -->|"한 종류다"| Model["AI 모델"]
    Agent["에이전트"] -->|"사용할 수 있다"| LLM
    Agentic["에이전트형 AI 시스템"] -->|"행동 선택을 맡긴다"| Agent
    Gen["생성형 AI 기능"] -->|"콘텐츠 생성에 사용할 수 있다"| LLM
    Ops["AIOps"] -->|"장애 보고서 작성에 활용할 수 있다"| Gen
    Ops -->|"원인 조사에 활용할 수 있다"| Agentic
```

| 개념 | 상위 범주에서 하위 유형·사례로 | 같은 기준에서 하나를 교체하면 |
| --- | --- | --- |
| AI 모델 | AI 시스템의 계산 구성요소 → AI 모델 → 분류 모델 → 이진 스팸 분류 모델 | 같은 장애 판정 역할에 결정 트리 모델 대신 신경망 모델을 넣을 수 있다. 질문과 출력 형식은 같고 계산 구조가 바뀐다. |
| 대규모 언어 모델(LLM) | AI 모델 → 언어 모델 → LLM → Llama 3.1 계열 → 8B / 70B / 405B | 언어 처리 역할을 소형 언어 모델(SLM)에 맡겨 품질과 지연 시간을 비교할 수 있다. LLM과 SLM을 가르는 보편적인 수치 경계는 없다. [Google의 LLM 설명](https://developers.google.com/machine-learning/crash-course/llm) · [Meta의 Llama 3.1 설명](https://ai.meta.com/blog/meta-llama-3-1/) |
| 생성형 AI | 산출물에 따른 AI 기능 → 생성형 AI → 텍스트·이미지·오디오 생성 | 장애 보고서 문장을 새로 작성하던 단계를 미리 정한 장애 라벨 선택으로 바꾸면, 그 단계의 과제는 분류가 된다. [Google의 과제별 출력 구분](https://developers.google.com/machine-learning/problem-framing/ml-framing) |
| 에이전트형 AI | AI 업무 자동화 방식 → 목표와 중간 결과에 따라 다음 행동을 선택하는 방식 → 단일·다중 에이전트 구성 | 조사 대상과 순서를 코드로 미리 정하면 그 단계는 고정 워크플로가 된다. 양쪽 모두 LLM으로 마지막 보고서를 쓸 수 있다. Anthropic은 넓은 표현인 *agentic systems*에 워크플로도 포함한다. [워크플로와 에이전트 설계](https://www.anthropic.com/research/building-effective-agents) |
| 에이전트 | 환경을 관찰하고 행동하는 주체 → 소프트웨어 AI 에이전트 → 업무별 코딩·조사 에이전트 | 로그 조사 에이전트 대신 배포 이력 조사 에이전트에 일을 맡기면 역할과 사용하는 도구가 달라진다. 행동을 선택하는 방식은 유지할 수 있다. [에이전트와 환경](https://artint.info/3e/html/ArtInt3e.Ch2.S1.html) |
| AIOps | 업무별 AI 적용 분야 → IT 운영용 AI → 네트워크·애플리케이션 운영용 AI | ‘이상 탐지 → 원인 조사’를 제조 품질관리에 적용하면 관찰 대상이 서비스 지표에서 제품·설비 데이터로 바뀐다. 두 분야가 동급 비교군이다. [IBM의 AIOps 정의](https://www.ibm.com/think/topics/aiops) |

### 각 개념은 실제로 어떤 문장에 쓰이는가?

| 개념과 상황 | 실무에서 하는 말과 그 의미 |
| --- | --- |
| AI 모델 · 이메일 스팸 필터 | “이 모델이 스팸 점수 0.92를 냈어요.” 모델이 계산한 값이다. “스팸함으로 보내는 기준만 0.90에서 0.95로 올립시다.” 모델을 재학습하지 않아도 같은 메일이 받은편지함에 남는다. [Google의 분류 임곗값 예제](https://developers.google.com/machine-learning/crash-course/classification/thresholding) |
| LLM · 번역 API | “번역 API에서 LLM을 호출합시다.” 원문과 목표 언어를 모델에 전달한다. “8B와 70B에 같은 번역을 시켜 봅시다.” 약 80억 개와 700억 개의 매개변수를 가진 모델을 같은 조건에서 비교한다. |
| 생성형 AI · 역 안내 방송 | “승강장이 바뀌어서 안내 음성을 다시 생성했어요.” 입력 문구를 읽는 새 음성 파형을 합성했다. “안내 문구 초안도 생성해 주세요.” 이번에 만들어야 하는 결과는 글이다. |
| 에이전트형 AI · 배송 지연 조사 | “주문 상태를 보고 다음 조회는 AI가 고르게 합시다.” 출고 전에는 창고 기록을, 출고 후에는 택배 이력을 선택할 수 있다. “환불 승인은 상담원에게 둡시다.” 조사 경로 선택과 환불 권한은 따로 설계한다. |
| 에이전트 · 코드 수정 | “빈 CSV 파일을 읽을 때 나는 오류를 코딩 에이전트에 맡겼어요.” 코드를 찾고 고친 뒤 테스트 결과를 보고 재시도할 수 있다. “이 에이전트에는 파일 편집과 테스트 실행만 허용합시다.” 주체와 그 주체에 허용한 도구를 구분한 것이다. [Claude Code의 동작 예](https://code.claude.com/docs/en/overview) |
| AIOps · 당직 운영 | “경보 40건을 함께 조사할 세 묶음으로 모았어요.” AI가 시간과 서비스 간 관계를 분석해 조사 대상을 좁혔다. “CPU가 55%인데도 경보가 떴어요.” 일요일 새벽의 평소 사용률이 10%였다면 고정 경보선 아래에서도 이상을 탐지할 수 있다. |

### 생성형과 에이전트형은 동시에 성립하는가?

두 질문을 독립적으로 적용하면 네 조합이 나온다. 아래의 ‘생성’은 업무 산출물인 콘텐츠 생성을 뜻한다.

| | 절차를 개발자가 미리 정함 | 목표와 관찰 결과에 따라 다음 행동을 선택함 |
| --- | --- | --- |
| 콘텐츠 생성 | **안내 방송.** 확정 문구를 음성 합성기에 한 번 전달해 방송을 만든다. WaveNet처럼 LLM 없이도 가능하다. | **자료 조사.** 에이전트가 검색 결과를 읽고 다음 자료를 고른 뒤, 근거를 모아 새 보고서를 쓴다. |
| 콘텐츠 생성 없음 | **메일 분류.** 스팸 점수를 임곗값과 비교해 받은편지함 또는 스팸함으로 보낸다. | **데이터센터 냉각.** 센서값을 읽고 에너지 소비와 안전 조건을 고려해 다음 냉각 설정을 고른다. 결과는 설비에 적용할 제어값이다. |

DeepMind가 공개한 냉각 시스템은 5분마다 센서를 읽고 가능한 행동의 결과를 예측한 뒤, 현장 제어기가 확인한 설정을 적용했다. 위 표는 그 제어 과정을 ‘관찰 후 행동을 선택하는 주체’의 사례로 해석한 것이다. [DeepMind의 냉각 제어 사례](https://deepmind.google/blog/safety-first-ai-for-autonomous-data-centre-cooling-and-industrial-control/) · [Anthropic의 다중 에이전트 조사 사례](https://www.anthropic.com/research/multi-agent-research-system)

이미지에서도 같은 구분이 가능하다. NVIDIA의 StyleGAN은 입력으로 받은 잠재 벡터에서 새 얼굴 이미지를 합성한다. 요청을 해석할 LLM이나 다음 작업을 고를 에이전트가 없어도 이 생성 모델 하나를 실행해 이미지를 얻을 수 있다. [NVIDIA의 StyleGAN 공식 구현](https://github.com/NVlabs/stylegan)

### AIOps, MLOps, GitOps는 같은 운영팀에서 어떻게 구별하는가?

- **AIOps** — “AI로 서버 이상을 찾자.” AI를 적용하는 대상은 IT 서비스의 운영이다. [IBM의 AIOps 설명](https://www.ibm.com/think/topics/aiops)
- **MLOps** — “그 이상 탐지 모델을 새 데이터로 학습하고 검증한 뒤 배포하자.” 운영하는 대상은 머신러닝 모델과 그 수명 주기다. [Google Cloud의 MLOps 설명](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- **GitOps** — “Git에 선언한 모델 서버 버전과 실제 배포 상태를 계속 맞추자.” 제어기가 원하는 상태를 읽고 실제 상태와의 차이를 조정한다. [OpenGitOps의 네 가지 원칙](https://opengitops.dev/)

## 다음에 확인할 실무 이해

“LLM이 서버 장애 보고서를 작성한다”라는 설명에서 모델 계열(LLM), 산출물(생성형), 적용 분야(AIOps)를 읽어낼 수 있다. 여기에 에이전트형 조사라는 판단을 더하려면 **다음 로그를 누가 선택했고, 누가 조사를 끝내기로 했는지** 실행 기록에서 확인해야 한다. 새로운 사례에서 이 구분을 스스로 적용하는 것이 다음 학습 과제다.
