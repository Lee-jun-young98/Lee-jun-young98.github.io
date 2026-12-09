---
title: "Bigger Is Not Better: Inverse Scaling and Arbitration Failure in Counterfactual Visual Grounding"
date: 2026-12-09
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "visual-grounding"
  - "mechanistic-interpretability"
venue: "확인 필요 (arXiv preprint)"
authors: "Fabian Grob et al."
paper: "https://arxiv.org/abs/2612.12852"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/bigger-is-not-better-counterfactual-visual-grounding/visarb-architecture.svg"
---

# 한 줄 요약

더 큰 MLLM일수록 상식과 충돌하는 세밀한 시각 증거를 무시하는 역스케일링이 나타나며, 문제는 보지 못해서가 아니라 언어 사전지식과 시각 증거를 조정하지 못해서이고, vision connector 앞의 sparse autoencoder 병목이 이 조정을 개선한다.

# 논문 정보

- 제목: Bigger Is Not Better: Inverse Scaling and Arbitration Failure in Counterfactual Visual Grounding
- 저자: Fabian Grob, Sanghwan Kim, Cordelia Schmid, Zeynep Akata
- 발표: **확인 필요**; arXiv:2612.12852v1, 2026-12-08 제출
- 링크: [arXiv](https://arxiv.org/abs/2612.12852), [공식 HTML](https://arxiv.org/html/2612.12852), [공식 PDF](https://arxiv.org/pdf/2612.12852)
- 코드/프로젝트: 논문과 arXiv 메타데이터에 공식 링크가 아직 제시되지 않음
- 라이선스: 논문과 아래 원본 Figure 2는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 키워드: counterfactual visual grounding, inverse scaling, language prior, sparse autoencoder, mechanistic interpretability

# 핵심 아이디어

저자들은 “개는 다리가 네 개” 같은 강한 상식과 실제 이미지의 증거가 충돌할 때 MLLM이 무엇을 따르는지 묻는다. 6개 모델 계열의 22개 체크포인트를 VAB, ViLP, VLind 계열 벤치마크에서 비교하자, VAB와 ViLP에서는 모든 계열에서 가장 큰 모델의 language-prior bias가 가장 작은 모델보다 커졌다. 크기만 키워서는 fine-grained counterfactual grounding이 해결되지 않는다.

그러나 layer-wise linear probe는 모델이 틀린 사례에서도 factual/counterfactual 시각 속성을 거의 완벽하게 분리한다. 즉 시각 정보가 사라진 것이 아니라 최종 결정에 쓰이지 않는 **encoding–arbitration dissociation**이다. Chain-of-Embedding은 실제 시각 정보가 주로 중간 층 14–19부터 residual stream에 강하게 합쳐진다고 보이고, SAE concept-vector steering은 언어 사전지식에 영향을 주는 인과적 창이 더 이른 층 4–8에 있음을 보인다. 저자들은 이 시간차를 줄이기 위해 vision encoder와 MLP connector 사이에 sparse autoencoder(SAE)를 넣은 VisArb를 제안한다.

# VLM 관점에서 중요한 이유

이 논문은 hallucination이나 grounding 실패를 “이미지를 못 봄”으로 단순화하지 않는다. 시각 정보가 hidden state에 충분히 남아 있어도, 언어 모델이 먼저 형성한 사전지식과 경쟁할 때 그 정보를 선택하지 않을 수 있다. 따라서 더 좋은 vision encoder나 더 큰 LLM만으로는 해결되지 않으며, **시각 표현이 언어 의사결정에 언제, 어떤 단위로 진입하는가**가 별도의 설계 축임을 보여 준다.

또한 진단과 처방이 같은 메커니즘 가설로 이어진다. early layer에서 이미 concept-level prior가 작동한다면, dense visual feature를 sparse하고 concept-aligned한 표현으로 바꿔 첫 LLM 층부터 읽기 쉽게 만들자는 것이다. 이는 VLM 해석 연구가 사후 분석을 넘어 architecture intervention으로 연결될 수 있음을 보인 사례다.

# Method

1. **역스케일링 측정:** Gemma 3, InternVL3, LLaVA-1.5, LLaVA-OneVision, Qwen2.5-VL, Qwen3-VL의 22개 체크포인트를 VAB·ViLP·VLind-OE에서 평가해 accuracy와 language-prior bias의 크기별 변화를 비교한다.
2. **perception과 arbitration 분리:** 각 LLM 층의 마지막 입력 token hidden state에 linear probe를 붙여 실제 시각 속성이 여전히 decodable한지 확인한다. 틀린 답에서도 높은 probe AUC가 유지되면 지각 실패가 아니라 활용 실패로 본다.
3. **시각 통합 시점 찾기:** 실제 이미지 pass와 zero-pixel blind pass의 layer-wise cosine distance $d_l$를 비교하는 Chain-of-Embedding으로 visual integration point를 찾는다.
4. **언어 사전지식의 인과적 창 찾기:** Gemma Scope 2 SAE에서 real-image와 blind activation 빈도 차이가 큰 latent를 고르고, decoder direction을 residual stream에 더해 어느 층에서 답이 가장 크게 변하는지 측정한다.
5. **VisArb:** CLIP ViT-L/14-336 layer-22 feature에 학습된 frozen BatchTopK SAE($m=8192$, $K=20$)를 vision encoder와 connector 사이에 삽입한다. Encode-only는 sparse latent $\mathbf{z}$를 새 connector에 직접 넣고, Encode-decode는 $\hat{\mathbf{v}}=W_{dec}\mathbf{z}+\mathbf{b}_{dec}$로 다시 vision space에 복원한 뒤 투영한다.
6. **학습 범위:** vision encoder와 SAE는 고정하고 새 connector와 LLM만 instruction tuning한다. ImageNet SAE와 더 넓은 CC3M+LAION SAE를 비교해 concept coverage의 영향도 본다.

# 핵심 그림

![표준 MLLM의 dense vision feature 경로와 VisArb encode-only 및 encode-decode SAE 병목을 비교한 세 가지 아키텍처](/papers/assets/vlm/bigger-is-not-better-counterfactual-visual-grounding/visarb-architecture.svg)

> 그림 2. 표준 MLLM과 VisArb의 두 SAE 병목. [공식 논문 Figure 2](https://arxiv.org/html/2612.12852#S4.F2)의 원본 SVG를 사용했다. 출처: Fabian Grob et al., CC BY 4.0.

정성 예시보다 이 구조 그림을 고른 이유는 논문의 처방이 **dense vision feature를 LLM이 언제 읽을 수 있는 sparse concept 표현으로 바꾸는가**에 있기 때문이다. 입력 이미지는 frozen vision encoder에서 patch feature $\mathbf{V}$가 되고, 표준 경로는 이를 MLP connector로 바로 보낸다. Encode-only는 TopK SAE latent $\mathbf{Z}$를 직접 새 connector에 넣어 가장 강한 concept bottleneck을 만들고, encode-decode는 이를 vision space로 복원해 기존 표현과의 호환성을 더 보존한다. 두 경우 모두 sparse bottleneck 이전 모듈은 고정되며, 학습과 추론 모두 같은 경로를 사용한다.

# Experiments / Results

분석은 VAB 928개, VAB-pairs 528개, ViLP 600개, VLind 302개 표본을 사용한다. Gemma 3 4B의 linear probe는 VAB 모든 층에서 약 0.97 이상의 AUC를 유지하고, VLind 평균은 첫 층 약 0.87에서 layer 14의 0.99까지 오른다(Figure 3). 반면 CoE의 visual integration point는 데이터셋에 따라 layer 14–19이고, concept-vector steering의 가장 큰 language-prior 감소는 layer 4–8에서 나타난다(Figures 4–5). 이 순서가 “먼저 prior를 형성하고 나중에 시각 증거를 통합한다”는 arbitration 가설의 핵심 근거다.

## 주요 실험 결과

아래 표는 LLaVA-1.5 13B에서 가장 좋은 **VisArb encode-only, CC3M+LAION SAE**와 원래 모델을 비교한 논문 Figure 6의 수치를 옮긴 것이다. 모든 지표는 0–1 pass rate/accuracy(↑)이며 동일한 VLind-Bench 평가 cascade를 사용한다.

| VLind-Bench 지표 (0–1, ↑) | VisArb | 원래 LLaVA-1.5 13B | 차이 |
| --- | ---: | ---: | ---: |
| $S_{CB}$: 시각–상식 충돌 인식 pass rate | **0.67** | 0.35 | **+0.32 (+32%p)** |
| $S_{LP}$: scaffold 없는 language-prior override pass rate | **0.46** | 0.24 | **+0.22 (+22%p)** |
| $Acc_{LP}$: LP 단계 정확도 | **0.64** | 0.52 | **+0.12 (+12%p)** |

출처: [공식 논문 Figure 6과 Section 5.3](https://arxiv.org/html/2612.12852#S5.SS3). 가장 큰 직접 효과는 conflict recognition인 $S_{CB}$의 **+32%p**이며, 그 결과 최종 prior override인 $S_{LP}$도 **+22%p** 오른다. 같은 조건에서 $S_{VP}$는 baseline부터 0.86으로 높아, 개선이 단순 지각 능력 증가보다 충돌 조정 단계에서 왔다는 해석과 맞는다.

역스케일링도 수치로 분명하다. Figure 1에서 InternVL3의 ViLP bias ratio는 1B의 0.62에서 78B의 0.87로 **+25%p** 증가한다. VAB bias ratio도 InternVL3 1B→78B에서 **+20%p**, Qwen2.5-VL 3B→72B에서 **+17%p** 늘고, Qwen2.5-VL 7B→32B의 VAB accuracy는 오히려 최대 **13%p 하락**한다. 다만 VisArb의 이득은 모든 counterfactual benchmark에 일반화되지 않는다. VAB bias ratio와 ViLP score는 거의 바뀌지 않았고, 7B에서는 $S_{CB}$와 $S_{LP}$가 거의 0에 머문다. 표준 AI2D·MMBench·MMMU·MMStar·TextVQA 성능은 가장 좋은 변형에서 baseline의 0.02 이내로 보존된다(Figure 7).

# Limitations / Discussion

- 역스케일링은 VAB와 ViLP에서는 일관되지만 scene-level counterfactual이 중심인 VLind-OE에서는 나타나지 않는다. “큰 모델이 항상 더 편향된다”가 아니라 fine-grained visual conflict에서 나타나는 조건부 현상이다.
- VisArb의 강한 개선은 LLaVA-1.5 13B와 VLind-Bench에 집중된다. 7B는 cascade 앞단의 commonsense knowledge 통과율이 낮아 SAE 병목만으로 arbitration을 회복하지 못한다.
- VAB와 ViLP는 개선되지 않아 sparse concept representation이 세밀한 counting이나 특정 평가 형식까지 해결하지는 못한다.
- SAE는 CLIP의 특정 층과 학습 corpus에 의존한다. CC3M+LAION SAE가 ImageNet SAE보다 나았다는 결과는 concept coverage가 중요함을 시사하지만, 다른 vision encoder와 native multimodal architecture에 그대로 적용되는지는 검증되지 않았다.
- 새 connector와 LLM을 다시 instruction tuning해야 하므로 inference-time plug-in은 아니다. frozen SAE 자체의 해석 가능성이 실제 causal concept와 얼마나 일치하는지도 추가 검증이 필요하다.
- 논문은 공개 코드나 checkpoint 링크를 아직 제공하지 않아 재현 가능성은 후속 공개에 달려 있다.

# 내가 이해한 핵심

이 논문의 가장 중요한 구분은 **representation availability와 decision use는 다르다**는 것이다. counterfactual 정보가 hidden state에서 probe될 수 있다는 사실만으로 모델이 grounded하다고 말할 수 없다. 언어 prior가 더 일찍 의사결정의 방향을 잡으면, 뒤늦게 들어온 시각 증거는 존재해도 행동을 바꾸지 못한다.

VisArb는 시각 encoder를 더 강하게 만드는 방법이라기보다 arbitration의 “언어”를 바꾸는 방법이다. dense feature superposition을 소수의 concept direction으로 풀어 첫 LLM 층부터 경쟁 가능한 형태로 제시한다. 다만 성공 범위가 VLind 13B에 편중되므로, 이 결과는 보편적 해결책보다 timing-mismatch 가설에 대한 강한 proof of concept로 읽는 편이 정확하다.

# 다음에 연결해서 읽을 논문

- [VLind-Bench: Measuring Language Priors in Vision Language Models](https://arxiv.org/abs/2506.02020): CK–VP–CB–LP cascade가 지각 실패와 순수 language-prior failure를 어떻게 분리하는지 이해하는 기준 논문이다.
- [Understanding Language Prior of LVLMs by Contrasting Chain-of-Embedding](https://arxiv.org/abs/2509.23050): 이 논문이 visual integration point를 찾는 데 사용한 CoE 방법의 원 논문이다.
- [Sparse Autoencoders Learn Monosemantic Features in Vision-Language Models](https://arxiv.org/abs/2504.02821): VisArb가 사용하는 CLIP BatchTopK SAE와 concept linearity의 배경을 제공한다.
