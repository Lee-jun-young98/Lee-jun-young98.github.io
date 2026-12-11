---
title: "Natural Emergence of Cross-Modal Features in VLM Residual Streams"
date: 2026-12-11
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "mechanistic-interpretability"
venue: "확인 필요 (arXiv preprint)"
authors: "Zelal Çiçek Taçyıldız Öztürk et al."
paper: "https://arxiv.org/abs/2612.17128"
code: ""
project: ""
thumbnail: "/papers/assets/vlm/natural-emergence-cross-modal-features-vlm-residual-streams/cross-modal-sae-pipeline.svg"
---

# 한 줄 요약

별도 정렬 손실이 없는 표준 Top-K sparse autoencoder도 7개 VLM·3개 데이터셋에서 객체 범주의 90% 이상에 대해 이미지 패치와 텍스트 토큰이 공유하는 방향을 찾으며, 그 방향은 개념 생성·억제와 논리 규칙 판독에도 실제로 쓰인다.

# 논문 정보

- 제목: Natural Emergence of Cross-Modal Features in VLM Residual Streams
- 저자: Zelal Çiçek Taçyıldız Öztürk, Ruben Härle, Antonia Wüst, Kristian Kersting
- 소속: TU Darmstadt AIML Lab, hessian.AI, DFKI
- 발표: **확인 필요**; arXiv:2612.17128v1, 2026-12-10 제출
- 링크: [arXiv](https://arxiv.org/abs/2612.17128), [공식 HTML](https://arxiv.org/html/2612.17128), [공식 PDF](https://arxiv.org/pdf/2612.17128)
- 코드/프로젝트: 논문과 arXiv 메타데이터에 공식 링크가 아직 제시되지 않음
- 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 키워드: VLM interpretability, sparse autoencoder, residual stream, cross-modal feature, activation steering

# 핵심 아이디어

생성형 VLM은 vision encoder가 만든 image token과 text token을 language model의 같은 residual stream에서 처리한다. 그러나 같은 stream을 쓴다고 해서 `car`를 보는 방향과 “car”를 읽는 방향이 같다는 보장은 없다. 이 논문은 표준 reconstruction-only Top-K SAE의 **동일 latent**가 이미지의 객체 영역과 caption의 객체 단어에 각각 선택적으로 반응하는지를 annotation으로 검사한다.

이미지와 caption은 누출을 막기 위해 서로 다른 forward pass로 처리한다. 시각 쪽은 latent의 활성 patch와 bounding box의 IoU, coverage, 다른 범주 대비 selectivity를 본다. 텍스트 쪽은 해당 범주를 명시한 token에서의 활성, coverage, 다른 token 대비 selectivity를 별도로 계산한다. 두 조건을 동시에 통과한 latent만 cross-modal feature 후보이며, discovery split에서 고른 후보를 held-out split에 고정해 평가한다.

공유 방향이 단지 상관관계인지 확인하기 위해 decoder direction을 residual stream에 더하거나 빼서 caption에 목표 객체를 새로 말하게 하거나 제거한다. 또한 image-only forward pass의 SAE activation으로 depth-4 decision tree를 학습해 COCO 객체 Boolean rule을 판독한다.

# VLM 관점에서 중요한 이유

멀티모달 정렬을 embedding similarity 하나로만 보는 대신, 이 연구는 **같은 내부 좌표가 보고 말할 때 동일한 개념을 담는가**를 묻는다. Qwen3-VL, Gemma, LLaVA-NeXT의 서로 다른 구조와 instruction-tuned/pretrained checkpoint에서 결과가 반복되므로 특정 모델의 우연한 특성으로 보기 어렵다.

더 중요한 결과는 image-only 또는 text-only activation으로 SAE를 학습해도 cross-modal feature가 나온다는 점이다. 즉 SAE가 두 modality를 함께 보고 새로 정렬했다기보다, VLM residual stream 안에 이미 공유 방향이 있었을 가능성을 지지한다. 이 방향은 분석용 라벨을 넘어 생성 제어와 neuro-symbolic readout의 인터페이스가 될 수 있다.

# Method

1. Qwen3-VL-2B, Gemma 3 4B IT/PT, Gemma 4 12B IT/Base, LLaVA-NeXT Llama-3-8B/Mistral-7B의 late residual layer 하나를 hook한다.
2. 각 backbone에 폭 $m=16d$, $K=64$인 Top-K SAE를 학습한다. 주 실험은 40만 LLaVA-NeXT SFT 표본의 image·text token을 쓰지만 category supervision이나 cross-modal alignment loss는 쓰지 않는다.
3. COCOLogic-V2 80개, Pascal VOC 20개, Open Images V7 75개 객체 범주에 대해 시각 IoU·coverage·selectivity와 텍스트 activation·coverage·selectivity를 독립적으로 측정한다.
4. 두 modality 조건을 모두 만족한 후보를 percentile rank의 harmonic mean으로 정렬해 범주당 상위 5개를 고정하고, held-out detection과 localization을 평가한다.
5. 후보 decoder direction $d_j$를 $h'=h+\alpha_j d_j$로 prefill과 generation에 넣어 개념을 추가한다. 반대 방향 또는 latent clamp로 이미 생성되던 개념을 억제한다.
6. 전체 SAE dictionary의 image activation을 max-pool하고 depth-4 decision tree로 열 개의 COCOLogic Boolean rule을 예측한다.

# 핵심 그림

![VLM의 이미지와 텍스트 residual activation을 같은 Top-K SAE에 통과시켜 cross-modal feature를 발견하고 steering과 논리 판독에 사용하는 전체 파이프라인](/papers/assets/vlm/natural-emergence-cross-modal-features-vlm-residual-streams/cross-modal-sae-pipeline.svg)

> 그림 1. 공유 residual stream에서 cross-modal SAE feature를 발견·검증·활용하는 전체 흐름. [공식 논문 Figure 1과 식 (1)–(10)](https://arxiv.org/html/2612.17128)을 바탕으로 재구성했다.

정성적인 steering 예시보다 전체 파이프라인을 고른 이유는 이 논문의 핵심이 한 장면의 변화가 아니라 **서로 분리된 image/text pass에서 동일 latent의 의미를 검증하는 절차**이기 때문이다. 입력은 VLM의 image patch activation과 caption token activation이고, 같은 Top-K SAE가 이를 sparse latent로 변환한다. 시각 분기는 bounding box overlap, 텍스트 분기는 category mention selectivity를 검사하며, 교집합 latent만 cross-modal feature가 된다. 학습은 reconstruction과 AuxK만 사용하고, 추론 시에는 고정된 decoder direction을 residual stream에 주입하거나 activation을 decision tree에 넘긴다.

# Experiments / Results

표준 SAE는 세 데이터셋과 일곱 checkpoint 모두에서 객체 범주의 90% 이상에 cross-modal feature를 찾았다. 가장 낮은 비율도 LLaVA-NeXT Mistral-7B의 COCOLogic-V2 73/80=91.25%와 Open Images 69/75=92.0%다. 이는 “공유 feature가 일부 쉬운 객체나 한 backbone에만 존재한다”는 설명과 맞지 않는다.

기능적 검증도 뒤따른다. Qwen3-VL-2B와 두 LLaVA-NeXT는 최선 SAE 설정에서 목표 개념을 새로 생성하는 Regex 성공률 68.8–83.4%를 기록한다. Qwen3-VL-2B의 다섯 후보 clamp는 원래 언급되던 목표 범주의 67.9%를 제거하면서 다른 범주의 90.7%를 유지한다. Cross-Modal Decision Tree는 COCOLogic-V2 전체 test에서 balanced accuracy 90.7%, 어려운 near-boundary negative에서 73.7%를 보인다.

## 주요 실험 결과

Table 1의 범주 coverage다. `# CM`은 적어도 하나의 qualifying cross-modal feature가 발견된 범주 수이며, 괄호 안은 전체 범주 대비 비율이다. 값은 SAE seed 3개의 평균이다.

| VLM checkpoint | COCOLogic-V2 # CM / 80 | Pascal VOC # CM / 20 | Open Images # CM / 75 |
| --- | ---: | ---: | ---: |
| Qwen3-VL-2B | 76.0 (**95.0%**) | 19.0 (**95.0%**) | 71.0 (**94.7%**) |
| Gemma 3 4B IT | 78.0 (**97.5%**) | 20.0 (**100.0%**) | 73.7 (**98.3%**) |
| Gemma 3 4B PT | 77.3 (**96.6%**) | 20.0 (**100.0%**) | 74.0 (**98.7%**) |
| Gemma 4 12B IT | 78.0 (**97.5%**) | 20.0 (**100.0%**) | 74.0 (**98.7%**) |
| Gemma 4 12B Base | 76.0 (**95.0%**) | 20.0 (**100.0%**) | 73.7 (**98.3%**) |
| LLaVA-NeXT Llama-3-8B | 76.0 (**95.0%**) | 19.0 (**95.0%**) | 71.0 (**94.7%**) |
| LLaVA-NeXT Mistral-7B | 73.0 (**91.25%**) | 19.0 (**95.0%**) | 69.0 (**92.0%**) |

출처: [공식 논문 Table 1](https://arxiv.org/html/2612.17128). 비율은 논문의 mean count를 각 데이터셋 범주 수로 나누어 계산했으며, 소수 seed 평균 때문에 일부 count는 정수가 아니다.

명시적 alignment와의 통제 비교도 중요하다. Qwen3-VL-2B와 COCOLogic-V2에서 token-level shared SAE의 held-out image detection $F_1$은 **0.795**다. 별도 image/text dictionary를 정렬한 two-tower SAE는 0.715로, 공유 SAE가 **+0.080** 높다. 공유 SAE에 alignment loss를 더하면 $F_1$이 0.765로 **0.030 감소**한다. 출처는 [공식 논문 Table 25와 Section D](https://arxiv.org/html/2612.17128)이며, 서로 같은 범주 집합과 평가 설정만 비교했다.

# Limitations / Discussion

- 평가는 annotation이 있는 객체 범주와 caption의 명시적 lexical mention에 한정된다. 동의어, 지시 표현, 속성·관계 같은 더 풍부한 개념은 직접 검증하지 않는다.
- Image와 caption을 분리한 pure forward pass는 누출을 막지만, 두 modality가 함께 입력됐을 때 표현 방향이 어떻게 바뀌는지는 측정하지 않는다.
- 모델마다 late layer 하나에 주로 집중한다. Qwen 한 모델의 6개 layer sweep은 비슷한 coverage를 보였지만 모든 backbone의 layer-wise 발달을 보여주지는 않는다.
- Steering은 decoder direction이 생성에 영향을 주기에 충분함을 보이지만, zero ablation으로 범주가 잘 사라지지 않아 그 방향이 유일하게 필요하다고 말할 수는 없다.
- 불완전한 bounding box annotation은 의미상 맞는 activation도 false positive로 셀 수 있다. 특히 Open Images의 누락 label은 정량 결과를 보수적으로 만든다.
- 공식 코드가 아직 연결되지 않아 SAE 학습, 후보 선택, judge 기반 steering score의 독립 재현성이 현재는 제한된다.

# 내가 이해한 핵심

공유 residual stream의 장점은 단지 image와 text를 한 transformer에 넣는 편의성이 아니다. 적어도 많은 객체 개념에서는 “본다”와 “말한다”가 실제로 같은 선형 방향을 재사용한다. 표준 SAE는 그 좌표를 새로 만드는 정렬기보다 이미 있는 좌표를 드러내는 현미경에 가깝다.

다만 “범주의 90% 이상에서 후보를 찾았다”와 “그 후보 하나가 개념을 완전히 담당한다”는 전혀 다른 주장이다. 낮은 IoU라도 상대 selectivity 조건을 통과할 수 있고, 개념은 여러 latent에 분산될 수 있다. 이 논문의 강점은 monosemanticity를 과장하기보다 held-out detection, intervention, decision tree라는 서로 다른 증거를 겹쳐 공유 방향의 존재와 유용성을 보여준 데 있다.

# 다음에 연결해서 읽을 논문

- [Sparse Autoencoders Learn Monosemantic Features in Vision-Language Models](https://arxiv.org/abs/2504.02821): vision encoder SAE의 visual concept 해석과 intervention을 비교할 수 있다.
- [SAE-V: Interpreting Multimodal Models for Enhanced Alignment](https://arxiv.org/abs/2502.17514): cross-modal weight를 사용한 data filtering과 이번 논문의 annotation-grounded feature 정의를 대비한다.
- [The Narrow Gate: Localized Image-Text Communication in Native Multimodal Models](https://arxiv.org/abs/2506.01846): 공유 residual stream 안에서 실제 image-text 정보 전달이 어느 구간에 집중되는지 연결한다.
