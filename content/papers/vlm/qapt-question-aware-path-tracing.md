---
title: "QAPT: Question-Aware Path Tracing for Vision-Language Models"
date: 2026-12-04
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "VQA"
  - "efficient-inference"
  - "path-tracing"
venue: "arXiv 2026 (venue 확인 필요)"
authors: "Jiahui Fan, Matthias Nießner"
paper: "https://arxiv.org/abs/2612.06237"
code: ""
project: "https://whois-jiahui.fun/project_pages/QAPT"
thumbnail: "/papers/assets/vlm/qapt-question-aware-path-tracing/qapt-pipeline.png"
---

# 한 줄 요약

QAPT는 질문을 렌더링 전에 읽고 답에 필요한 픽셀·광경로 성분·샘플 수만 선택해, 평균 0.8 spp로 84.0% VQA 정확도와 약 10 fps의 VLM-in-the-loop 경로 추적을 함께 달성한다.

# 논문 정보

- 제목: QAPT: Question-Aware Path Tracing for Vision-Language Models
- 저자: Jiahui Fan, Matthias Nießner
- 발표: arXiv:2612.06237v1, 2026-12-03 제출 (venue 확인 필요)
- 링크: [arXiv 초록](https://arxiv.org/abs/2612.06237), [HTML 원문](https://arxiv.org/html/2612.06237)
- 코드/프로젝트: [공식 프로젝트 페이지](https://whois-jiahui.fun/project_pages/QAPT). 프로젝트 페이지의 Code 링크는 현재 비어 있어 코드 공개는 확인되지 않았다.
- 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 키워드: vision-language model, VQA, question-aware rendering, path tracing, adaptive sampling, visual token reduction, multimodal agent

# 핵심 아이디어

기존 path tracer는 사람이 보기 좋은 전체 프레임을 만들고 나서 VLM에 넘긴다. QAPT는 순서를 뒤집어 **질문이 요구하는 시각 증거를 먼저 정하고, 그 증거를 판별하는 데 필요한 빛 수송만 계산**한다.

1. **Relevance module \(U\)**는 질문, 저해상도 G-buffer, open-vocabulary detector의 위치 정보, VLM의 질문 embedding을 받아 각 픽셀 블록의 diffuse·glossy·transmission 관련도를 예측한다.
2. **Budget module \(D\)**는 relevant region에 sparse probe ray를 쏜 뒤 평균·표준편차로 sampling difficulty를 추정한다. 전체 샘플 예산은 관련도에 비례해 블록별로 나누고, 광경로 길이는 Russian roulette 생존 확률로 조절한다.
3. **Sample-aware VLM**은 sampling component와 spp를 patch embedding에 더한다. relevant patch만 실제로 처리하되 full-frame position encoding을 유지하고, blank canvas의 hidden state는 미리 계산해 asymmetric attention으로 위치 맥락과 속도를 함께 보존한다.
4. **Two-pass teacher training**은 사람이 정한 relevance가 아니라 VLM이 실제로 의존한 patch와 최소 샘플 예산으로 \(U,D\)를 다시 보정한다. 교사는 서로 보지 않은 fold에만 라벨을 만들며 최종 평가에는 쓰이지 않는다.

# VLM 관점에서 중요한 이유

- **센서·렌더러를 VLM의 질문과 공동 최적화한다.** 일반적인 visual token pruning은 이미 완성된 이미지의 읽기 비용만 줄이지만, QAPT는 광선 계산부터 생략해 perception input을 만드는 비용까지 낮춘다.
- **고해상도 입력을 다 읽지 않아도 spatial context를 유지하는 방법을 제시한다.** relevant patch는 full-frame 좌표를 유지한 채 cached blank patches를 참조하므로, 단순 crop이나 token 삭제가 잃기 쉬운 위치 관계를 보완한다.
- **멀티모달 agent의 critic 비용을 end-to-end로 잰다.** render time과 VLM time을 합친 지표와 실제 object-moving/layout-design 성공률을 함께 보고해, standalone VQA 정확도를 agent loop의 효율과 연결한다.
- **질문 조건부 active perception의 한 형태다.** 현재는 합성 scene의 renderer를 직접 제어하지만, 필요한 증거만 고해상도로 다시 관찰한다는 원리는 카메라 zoom, foveated sensing, embodied exploration에도 이어질 수 있다.

# Method

질문 \(Q\)와 1/4 해상도 albedo·normal·depth G-buffer \(G\)가 들어오면, frozen OWLv2가 질문 속 물체의 detection box \(V(Q)\)를 만든다. relevance module은 이를 VLM layer feature \(E(Q)\)와 결합해 세 광경로 성분별 관련도 \(\sigma_{b,c}=U(G,V(Q)\mid E(Q))\)를 예측한다. 최대 관련도의 10%를 넘는 블록만 집합 \(\mathcal R\)에 남기고, 여러 성분의 증거가 겹칠 때의 블록 관련도는 \(r_b=1-\prod_c(1-\sigma_{b,c})\)로 합친다.

그다음 \(\mathcal R\)에 sparse probe samples를 쏘아 component별 평균과 표준편차를 구한다. budget module은 \(d_{b,c}=D(G_b,P_{b,c},r_b)\)로 sampling difficulty를 예측한다. 한 층짜리 8-unit MLP가 전체 예산 \(\kappa\)를 정하고, 각 블록은 \(\kappa_b=\kappa r_b/\sum_b r_b\)만큼 받는다. \(\mathcal R\) 밖에는 0 sample을 배정한다. 두 번째 bounce부터는 \(q_{b,c}=\min(1,d_{b,c}\sqrt T)\)의 Russian roulette를 써서 어려운 성분의 path를 더 오래 추적하면서도 unbiased sampling을 유지한다.

Qwen3-VL-8B 기반 sample-aware VLM은 component weight와 spp를 vision patch embedding에 추가한다. relevant patch는 모든 blank patch에 attention할 수 있지만 blank patch는 relevant patch로 역방향 attention하지 않는다. blank canvas state는 cache하고, 마지막에는 relevant visual token만 language model에 보낸다. \(U,D\)는 작은 U-Net이며 첫 pass 30 epoch와 teacher label fine-tuning 10 epoch를 거친다. VLM과 교사는 rank-16 LoRA로 2×RTX A6000에서 약 4시간 fine-tuning한다.

# 핵심 그림

![질문이 text encoder와 open-vocabulary detector를 거쳐 diffuse·glossy·transmission 관련도를 만들고, sparse probe와 budget module이 샘플 수와 광경로 길이를 정한 뒤 sample-aware VLM이 relevant patch만 읽는 QAPT 전체 파이프라인](/papers/assets/vlm/qapt-question-aware-path-tracing/qapt-pipeline.png)

> 그림 2. QAPT 전체 아키텍처. 출처: [논문 HTML Figure 2](https://arxiv.org/html/2612.06237#S1.F2), 저자 원본 이미지, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 질문 → 관련 영역·광경로 성분 → 샘플 예산·path length → adaptive rendering → sample-aware VLM의 전체 흐름과 학습되는 모듈을 한 장에서 보여 주므로 핵심 그림으로 골랐다.

그림 왼쪽에서 질문은 frozen text encoder와 open-vocabulary detector로 갈라지고, detection box·G-buffer·VLM layer feature가 relevance module \(U\)에서 합쳐진다. 중앙의 세 heatmap은 같은 물체라도 질문에 따라 diffuse, glossy, transmission 중 어느 light transport를 계산해야 하는지 구분한다. sparse probe가 현재 조명 아래의 난도를 측정하면 budget module \(D\)가 pixel별 sample 수와 path length를 정하고, path tracer는 검은 배경 위에 필요한 증거만 렌더링한다.

오른쪽 sample-aware VLM에서는 sampling scheme embedding이 각 patch의 신뢰도와 성분을 알려 준다. relevant patch는 full-frame blank canvas를 참조해 원래 위치를 보존하지만, blank patch의 상태는 frozen cache로 재사용한다. 기존 방식과 달라진 핵심은 **완성된 이미지를 사후 압축하는 대신 질문이 요구하는 광선만 처음부터 계산하고, 그 불균일한 관측 방식을 VLM 입력에 명시한다는 것**이다.

학습과 추론도 구분해야 한다. 학습 1차 pass에서는 scene generator의 근사 label로 \(U,D\)와 두 VLM teacher를 만들고, 2차 pass에서는 각 teacher가 보지 못한 fold에서 정답을 맞힌 질문만 이용해 실제 attention patch와 최소 budget을 교정한다. 추론 때는 teacher가 빠지고 \(U\), sparse probing, \(D\), path tracer, 최종 sample-aware VLM만 순서대로 실행된다.

# Experiments / Results

주 평가는 appearance와 light transport가 정답에 필요한 합성 VQA 데이터다. proximity, orientation, mirror confound가 있는 counting, container content, transparent-object identification의 다섯 질문군을 포함한다. 700/167/533 scene을 train/validation/test로 나누고 scene당 7문항, 총 9,800 QA를 만든다. test에는 보지 않은 문장 표현과 real-world object를 넣었다. 모든 시간은 단일 NVIDIA RTX 4090에서 측정하며, 비교 방법도 각자의 rendering에 맞게 VLM을 fine-tuning한다.

## 주요 실험 결과

| 방법 | 평균 spp/frame (↓) | 렌더 시간 (ms, ↓) | visual tokens (↓) | VLM 시간 (ms, ↓) | end-to-end (ms, ↓) | VQA 정확도 (%, ↑) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Blender Cycles, 32 spp | 32 | 264 | 660 | 145 | 409 | 73.0 |
| RTXPT, 32 spp | 32 | 78 | 660 | 145 | 223 | 72.9 |
| GazeVLM, 32 spp | 32 | 264 | 2,494 | 210 | 474 | 75.2 |
| ZoomEye, 32 spp·50 VLM calls | 32 | 264 | 62,859 | 12,522 | 12,786 | 73.8 |
| VisionZip, 32 spp·462 tokens | 32 | 264 | 462 | 123 | 387 | 69.8 |
| **QAPT** | **0.8** | **54** | **45** | **44** | **98** | **84.0** |
| Reference rendering | 512 | 4,017 | 660 | 145 | 4,162 | 86.4 |

> 출처: 원 논문 Table 5. 같은 QAPT synthetic VQA test와 single RTX 4090 설정이다. QAPT의 spp는 adaptive budget의 frame 평균이며, reference는 성능 상한을 보기 위한 512-spp rendering이다. 조건이 다른 항목을 같은 baseline처럼 해석하지 않도록 각 sampling/token 설정을 함께 적었다.

QAPT는 가장 높은 비교 baseline인 GazeVLM보다 정확도가 **+8.8%p** 높으면서 end-to-end 시간은 474 ms에서 98 ms로 줄어 **4.84배 빠르다**. 같은 32-spp RTXPT보다 **+11.1%p**, end-to-end로 **2.28배 빠르다**. 512-spp reference와는 2.4%p 차이지만 sample 수는 640분의 1, end-to-end 시간은 42.47분의 1이다. 이 비교는 “적은 sample로 사람에게 비슷하게 보이는가”가 아니라 “질문 답에 필요한 evidence를 남겼는가”를 측정한다.

| agentic critic 설정 (각 50 scene) | QAPT 성공률 (%, ↑) | 가장 높은 baseline 성공률 | 차이 (%p) | QAPT 성공 장면 평균 시간 (s, ↓) | 해당 baseline 시간 (s) | 속도 배율 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Object Moving | **56** | EEVEE 36 | **+20** | **3.35** | 9.05 | **2.70×** |
| Layout Design | **92** | EEVEE 38 | **+54** | **2.21** | 5.58 | **2.52×** |

> 출처: 원 논문 Table 4와 Figure 6. 각 task는 moderate indirect lighting의 50개 scene이며, 시간은 성공한 scene만 평균했다. 따라서 실패까지 포함한 wall-clock 기대값과 동일한 지표는 아니다.

Ablation(Table 2)은 full 84.0%에서 asymmetric attention을 빼고 brute-force token removal을 하면 70.2%로 **13.8%p** 떨어지는 것이 가장 큰 손실임을 보인다. path-component relevance 제거는 -9.1%p, sampling scheme을 VLM 입력에서 제거하면 -3.3%p, two-pass training 제거는 -2.7%p다. 즉 이득은 region selection 하나가 아니라 **광경로 성분 선택, budget, VLM의 sampling awareness, 위치 보존 attention**의 결합에서 나온다.

# Limitations / Discussion

- 논문이 직접 밝힌 가장 큰 한계는 한 view에 질문이 여러 개일 때 질문마다 별도 rendering을 만든다는 점이다. 샘플은 unbiased라 재사용할 수 있지만, 현재 pipeline은 multi-question 공동 budget을 최적화하지 않는다.
- relevance module이 target을 완전히 놓치면 해당 픽셀은 0 sample이므로 뒤의 VLM이 복구할 정보 자체가 없다. 저비용의 global fallback 또는 inference confidence 기반 재샘플링이 필요하다.
- sample-aware input과 asymmetric attention을 위해 editable open-source VLM이 필요하다. API-only closed model에는 그대로 적용할 수 없다.
- 주 데이터는 Blender 합성 scene 1,400개와 9,800 QA로 작고 통제돼 있다. CLEVR/Spatial457를 야간 조명으로 재렌더링한 전이 실험에서도 uniform PT보다 좋지만, 자연 영상·실제 센서·복잡한 outdoor scene의 일반화는 검증하지 않았다.
- headline 정확도는 저자 정의 synthetic VQA에 기반한다. agentic 실험도 task당 50 scene이며 시간은 성공 사례만 평균하므로, 다양한 agent policy와 hardware에서의 재현이 필요하다.
- 공식 프로젝트 페이지는 존재하지만 현재 Code 링크가 비어 있다. renderer integration, dataset, training pipeline이 공개되기 전에는 end-to-end 재현성이 제한된다.

# 내가 이해한 핵심

QAPT의 핵심은 token pruning보다 한 단계 앞선 **computation acquisition policy**다. VLM이 볼 이미지는 고정된 사실이 아니라 계산 예산으로 만들어지는 중간 산출물이며, 질문을 알면 모든 픽셀과 모든 light path를 같은 정확도로 계산할 이유가 없다. 이 관점에서는 relevance map이 “어디를 볼까”, budget map이 “얼마나 오래 볼까”, sample-aware VLM이 “불균일하게 본 증거를 어떻게 해석할까”를 각각 담당한다.

흥미로운 점은 blank region을 완전히 crop하지 않는다는 것이다. full-frame position을 남기고 cached black canvas를 한쪽 방향으로만 참조하게 해, 계산하지 않은 배경도 좌표계 역할은 계속한다. ablation에서 asymmetric attention 제거가 가장 크게 무너진 결과는 sparse perception에서 **선택한 내용만큼 선택하지 않은 공간의 표현 방식**이 중요하다는 것을 보여준다.

# 다음에 연결해서 읽을 논문

- [GazeVLM: Efficient Vision-Language Processing via Foveated Imaging](https://arxiv.org/abs/2504.02174) — 고해상도 foveated crop을 VLM에 주는 방식과, 렌더링 단계부터 sample을 줄이는 QAPT를 비교하기 좋다.
- [FastV: An Efficient Solution for Large Vision-Language Models](https://arxiv.org/abs/2403.06764) — language-layer attention 기반 visual token pruning과 QAPT의 upstream sampling을 대비할 수 있다.
- [VisionZip: Longer is Better but Not Necessary in Vision Language Models](https://arxiv.org/abs/2412.04467) — dominant token 선택·병합이 세부 localization에 주는 trade-off를 확인할 수 있다.
- [Adaptive Image-Space Sampling for Gaze-Contingent Real-Time Rendering](https://doi.org/10.1111/cgf.14588) — 사람의 gaze를 위한 adaptive path tracing이 질문 조건부 VLM 렌더링으로 어떻게 확장됐는지 연결해 볼 수 있다.
