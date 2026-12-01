---
title: "Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory"
date: 2026-12-01
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
venue: "확인 필요"
authors: "Youtu Foundation Model Team"
paper: "https://arxiv.org/abs/2611.40926"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/youtu-vl-2-native-multimodal-moe/youtu-vl2-architecture.svg"
---

# 한 줄 요약

Youtu-VL 2.0은 텍스트와 시각 token을 하나의 32B-A4B decoder에서 일찍 섞되, modality별 shared expert·routing 통계·lexical memory만 선택적으로 분리해 25개 멀티모달 benchmark 평균 63.16점을 달성한 native multimodal MoE base model이다.

# 논문 정보

- 제목: Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory
- 저자: Youtu Foundation Model Team (Qinglong Zhang 외 35명)
- 발표: arXiv:2611.40926v1, 2026-11-30 공개; 학회 게재 여부는 확인 필요
- 링크: [arXiv](https://arxiv.org/abs/2611.40926), [공식 PDF](https://arxiv.org/pdf/2611.40926), [공식 HTML](https://arxiv.org/html/2611.40926)
- 코드/프로젝트: 논문과 arXiv metadata에서 공식 공개 링크를 확인하지 못함
- 키워드: native multimodal pretraining, multimodal MoE, modality-aware routing, KDA, sparse attention, Engram, long context

# 핵심 아이디어

이 논문이 다루는 긴장은 단순하다. 시각·텍스트를 처음부터 한 backbone에서 섞으면 cross-modal reasoning에는 유리하지만, token 통계와 국소 구조가 다른 두 modality를 완전히 같은 계산 경로에 태우면 capacity 경쟁과 load imbalance가 생긴다. 반대로 modality별 network를 크게 분리하면 parameter reuse와 상호작용이 약해진다.

Youtu-VL 2.0은 sequence mixing은 공유하고, **capacity·routing·memory의 세 지점만 token-level modality label로 조절**한다. text와 vision token은 KDA/DSA를 함께 통과하지만 MMoE의 always-active shared expert는 modality별로 나뉜다. 공통 routed expert 128개는 양쪽 모두 접근할 수 있고, Quantile Balancing(QB)의 bias 통계만 text/vision별로 따로 유지한다. N-gram memory인 Engram은 text 위치에만 residual을 주고 이미지 위치에서는 0으로 만든다.

효율 측면에서는 48-layer decoder에 KDA 3개와 gated DSA 1개를 반복한다. KDA는 과거를 fixed-size recurrent state로 요약하고, DSA는 latent KV compression과 top-2,048 causal position selection으로 특정 과거 token을 다시 읽는다. 최종 256K stage 전까지는 dense gated MLA로 학습하고, 100-step indexer warm-up 뒤 sparse DSA로 전환한다.

# VLM 관점에서 중요한 이유

이 연구는 “unified multimodal model”을 단순히 image embedding을 LLM 앞에 붙이는 interface가 아니라 **어떤 parameter와 통계를 modality별로 공유하거나 분리할지**의 문제로 구체화한다. 특히 routed expert를 vision/text 전용으로 고정하지 않고 공통 pool로 둔 채, 항상 켜지는 shared branch와 load-balancing bias만 분리한 설계는 cross-modal transfer와 specialization 사이의 타협점이다.

또한 결과는 32B total, 4B active의 비교적 작은 active compute로 241B-A28B InternVL3.5와 424B-A47B ERNIE-4.5-VL보다 전체 평균에서 앞설 수 있음을 보여 준다. 다만 최고 평균은 아니며, knowledge-heavy MMMU 계열과 fine-grained localization·OCR에서는 약하다. 즉 architecture 효율이 모든 시각 능력을 자동으로 해결하지는 않는다.

# Method

## 1. Unified input과 hybrid decoder

Qwen3-VL ViT의 마지막 layer feature를 $2\times2$ patch merger로 줄여 decoder width 2,048에 맞춘다. 이 feature가 visual placeholder를 대체하고 일반 text embedding과 하나의 autoregressive sequence를 이룬다. 별도 cross-attention은 없다.

48개 decoder layer는 KDA-KDA-KDA-DSA 패턴을 반복한다. KDA는 recurrent associative state로 긴 history를 압축하고, 매 네 번째 gated DSA는 token-indexed retrieval을 맡는다. 네 개 residual stream을 쓰는 Gated Residual(GR)이 각 sublayer의 read/write를 조절한다. 첫 layer만 dense FFN이고 나머지는 128 routed expert, top-8 routing의 MMoE다.

## 2. Multimodal Shared-expert MoE

각 token은 공통 routed pool에서 top-8 expert를 고르고 자기 modality의 shared expert 하나를 항상 실행한다.

$$
y_t=\sum_{e\in\mathcal I_t}w_{t,e}F_e(x_t)+F_{\text{shared},m_t}(x_t),\qquad m_t\in\{\text{text},\text{vision}\}
$$

따라서 저장 capacity는 text/vision branch만큼 늘지만 token당 active expert 수는 $k+1$로 같다. sequence mixer를 복제하지 않으므로 shared expert에 들어올 때는 이미 text가 image context를, image가 앞선 text context를 반영한 상태다.

## 3. Modality-aware Quantile Balancing과 Engram

global load만 맞추면 token 수가 많은 text가 균형 통계를 지배할 수 있다. 이 모델은 같은 routed pool을 유지하면서 layer마다 text와 vision용 bias vector를 별도로 갱신한다.

$$
\mathcal I_t=\operatorname{TopK}_e\!\left(\sigma(a_{t,e})+b^{(u)}_{m_t,e},k\right)
$$

bias는 expert 선택에만 쓰고 mixture weight는 unbiased router score로 계산한다. 매 global step의 modality별 required-bias histogram에서 $k/E$ quantile을 구해 다음 step에 적용하므로 auxiliary balancing loss가 없다.

Layer 2의 Engram은 bigram/trigram을 hash table에서 찾아 context gate를 거쳐 residual로 더한다. 이미지 위치에는 0을 넣고 이미지 앞뒤 lexical history도 끊는다. 그 결과 discrete text pattern용 8.41B-parameter memory가 visual placeholder를 잘못 N-gram으로 해석하지 않는다.

## 4. 학습 curriculum

총 15.2T token의 multi-stage pretraining 동안 각 data-parallel rank가 step마다 정확한 vision-language sample quota를 받는다. 마지막에는 256K context로 늘리고 logical packed sample 길이에 square-root reweighting을 적용한다. DSA indexer는 backbone을 고정한 100-step dense warm-up에서 dense attention distribution을 KL loss로 모사한 뒤, sparse stage에서 top-2,048 position을 고른다.

# 핵심 그림

![Youtu-VL 2.0에서 이미지와 텍스트가 unified sequence로 합쳐지고 KDA·DSA hybrid decoder, modality별 shared expert와 routing bias, text-selective Engram을 거쳐 autoregressive 출력을 만드는 구조](/papers/assets/vlm/youtu-vl-2-native-multimodal-moe/youtu-vl2-architecture.svg)

_논문 내용을 바탕으로 재구성._ 출처: [공식 HTML Figure 2](https://arxiv.org/html/2611.40926), [공식 PDF](https://arxiv.org/pdf/2611.40926)의 Figure 2 및 Eqs. 6-10. 원본 도판을 복사하지 않고 입력부터 출력까지의 전체 흐름과 세 modality-aware mechanism을 한국어 SVG로 다시 그렸다. 이 논문의 핵심이 benchmark별 결과보다 **공유 backbone 안에서 어느 계산만 modality별로 분리하는가**에 있으므로 전체 architecture figure를 선택했다.

왼쪽에서 이미지는 Qwen3-VL ViT와 $2\times2$ merger를 거치고, 텍스트와 함께 단일 sequence가 된다. 가운데 48-layer decoder는 KDA 세 층으로 history를 recurrent state에 누적한 뒤 DSA 한 층으로 필요한 과거 위치를 직접 읽는 주기를 반복한다. 각 MoE layer에서는 두 modality가 공통 routed expert pool을 공유하지만, 항상 실행되는 shared expert와 QB bias state는 분리된다. Layer 2의 Engram은 text token에만 N-gram memory를 더한다. 학습 시에는 dense DSA에서 sparse DSA로 전환하지만, 추론에서는 학습된 fixed routing bias와 top-2,048 sparse retrieval을 사용한다.

# Experiments / Results

- 대상: Youtu-VL2.0-32B-A4B-Base. decoder 31.05B parameters, active 4B; 별도 FP8 Engram lookup value 8.39B는 32B 표기에 포함하지 않는다.
- 멀티모달 평가: 25개 benchmark, VLMEvalKit 기반 3-shot conditional continuation, greedy generation. closed-form answer는 exact match, open-ended answer는 LLM judge를 사용한다.
- 비교 모델: Qwen3.5-35B-A3B-Base, InternVL3.5-241B-A28B, ERNIE-4.5-VL-424B-A47B-Base, MiMo-V2.5-Base-310B-A15B.
- 범주: STEM/Math 6종, General VQA 8종, document/chart 4종, hallucination 3종, grounding/spatial 3종. 논문의 Average는 나열된 25개 benchmark를 동일 가중한다.
- 주의: 모두 base model이므로 저자들이 instruction-following confound를 줄이기 위해 일반 chat prompt가 아니라 예시로 출력 형식을 보여 주는 continuation protocol을 사용했다.

## 주요 실험 결과

아래 값은 [공식 HTML/PDF Table 5](https://arxiv.org/html/2611.40926)의 동일한 3-shot·greedy 조건을 직접 옮겼다. 점수 단위와 방향은 모두 benchmark score(점, ↑)이며, 차이는 Youtu-VL 2.0에서 해당 행의 가장 강한 비교 모델을 뺀 절대 점수 차이다. 서로 다른 평가 조건의 공개 수치는 섞지 않았다.

| Benchmark / 지표 (점, ↑) | Youtu-VL 2.0 (32B-A4B) | 같은 표의 최고 baseline | 차이 | 출처 |
| --- | ---: | ---: | ---: | --- |
| 25개 benchmark 평균 | 63.16 | **63.77** (Qwen3.5-35B-A3B) | -0.61 | Table 5 |
| WeMath | **50.00** | 45.14 (MiMo-V2.5) | **+4.86** | Table 5 |
| RealWorldQA | **79.61** | 78.56 (MiMo-V2.5) | **+1.05** | Table 5 |
| EmbSpatial-Bench | **82.69** | 82.06 (Qwen3.5) | **+0.63** | Table 5 |
| CRPE-Exist | 97.04 | **97.06** (Qwen3.5) | -0.02 | Table 5 |
| MMMU-Pro | 43.64 | **50.12** (MiMo-V2.5) | -6.48 | Table 5 |
| RefCOCO | 82.17 | **90.42** (Qwen3.5) | -8.25 | Table 5 |

평균만 보면 Qwen3.5보다 0.61점, MiMo-V2.5보다 0.17점 낮아 “최고 성능”이라고 말할 수 없다. 대신 active parameter가 4B인 모델이 InternVL3.5(60.10)보다 **+3.06점**, ERNIE-4.5-VL(60.28)보다 **+2.88점** 높다. 강점은 WeMath, real-world perception, spatial understanding이고, 저자도 MMMU/MMMU-Pro의 background knowledge, RefCOCO의 fine-grained bounding-box localization, OCRBench v2의 dense text recognition을 남은 약점으로 적었다.

# Limitations / Discussion

- 논문은 32B-A4B **base model 한 개**의 architecture와 결과만 상세히 제시한다. component별 ablation이 제한적이어서 MMoE, modality-aware QB, Engram 각각이 Table 5 향상에 기여한 양을 분리하기 어렵다.
- vision encoder는 pretrained Qwen3-VL ViT를 사용한다. “native”는 vision-language data를 pretraining 전 과정에서 섞는다는 뜻이지, 전체 모델을 raw pixels부터 독립적으로 학습했다는 뜻은 아니다.
- 15.2T-token data의 범주·정제 pipeline은 설명하지만 dataset별 정확한 mixture와 중복/contamination audit를 완전히 공개하지 않는다. benchmark 성능을 architecture 효과만으로 귀속하기 어렵다.
- Table 5의 continuation-based base-model protocol은 chat-template confound를 줄이지만 일반 instruction-tuned deployment 성능을 직접 나타내지 않는다. open-ended 항목은 LLM judge에도 의존한다.
- DSA의 indexer도 모든 causal position을 scoring하므로 main attention read를 top-2,048로 제한할 뿐 index scoring cost까지 sublinear하게 만들지는 않는다.
- Engram table의 8.39B FP8 lookup values는 32B total 표기에서 제외된다. serving memory나 model footprint를 비교할 때는 이 별도 memory를 포함해야 한다.
- RefCOCO -8.25점, MMMU-Pro -6.48점처럼 fine-grained grounding과 knowledge-heavy reasoning에서 큰 격차가 남는다. 전체 평균 63.16만으로 범용 우위를 주장하면 안 된다.
- 공식 code·checkpoint·project link는 현재 논문에서 확인되지 않았고 venue도 확인 필요다. 재현성 평가는 공개 이후 다시 확인해야 한다.

# 내가 이해한 핵심

이 논문의 가장 좋은 설계 판단은 “vision expert와 text expert를 완전히 갈라야 한다”가 아니라 **shared computation과 dedicated capacity의 경계를 좁게 잡은 것**이다. sequence mixing과 routed expert pool은 공유해 cross-modal signal을 계속 섞고, 모든 token이 반드시 거치는 shared branch와 load 통계만 modality별로 분리한다. 그래서 specialization을 추가하면서도 vision token이 text expert를, text token이 vision context를 활용할 가능성을 닫지 않는다.

Engram의 visual masking도 같은 원칙을 따른다. N-gram memory는 discrete language에 유용하지만 image feature에는 의미가 없는 inductive bias다. 이를 backbone 전체에서 제거하는 대신 lexical memory의 주입 위치만 modality-aware하게 만든다. “어떤 모듈이 모든 modality에 정말 공통인가”를 module별로 묻는 접근이다.

다만 현재 결과는 architecture proof라기보다 대규모 data·system co-design까지 합친 package의 결과다. 동일한 15.2T-token recipe에서 세 mechanism을 하나씩 제거한 표가 없으므로, 다음 단계에서는 동일 compute ablation과 checkpoint 공개가 중요하다. 특히 평균은 Qwen3.5보다 낮고 localization 격차가 크므로, efficient native MoE라는 성과와 task coverage의 한계를 분리해 읽어야 한다.

# 다음에 연결해서 읽을 논문

- [Qwen3-VL Technical Report](https://arxiv.org/search/?query=Qwen3-VL&searchtype=all): Youtu-VL 2.0이 사용하는 vision encoder와 visual serialization의 출발점이다.
- [Kimi Linear: An Expressive, Efficient Attention Architecture](https://arxiv.org/search/?query=Kimi+Linear+KDA&searchtype=all): 3:1 KDA/attention hybrid와 recurrent state의 기반을 이해할 수 있다.
- [DeepSeek Sparse Attention](https://arxiv.org/search/?query=DeepSeek+Sparse+Attention&searchtype=all): latent KV compression과 indexer-based sparse retrieval의 기반이다.
- [ERNIE 4.5 Technical Report](https://arxiv.org/search/?query=ERNIE+4.5+multimodal+MoE&searchtype=all): routed expert까지 modality별로 분리하는 설계와 이 논문의 shared-branch-only 분리를 비교하기 좋다.
- [Scaling Laws for Vision-Language Fusion](/papers/vlm/scaling-laws-for-vision-language-fusion): early/late fusion의 data-scale trade-off와 Youtu-VL 2.0의 unified pretraining을 연결해 볼 수 있다.
