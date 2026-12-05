---
title: "Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning"
date: 2026-12-05
paper_monitor: true
tags:
  - "paper-review"
  - "VLM"
  - "video-language-model"
  - "VQA"
  - "token-pruning"
  - "object-centric-reasoning"
venue: "arXiv 2026 (venue 확인 필요)"
authors: "Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina"
paper: "https://arxiv.org/abs/2612.06293"
code: "https://github.com/insait-institute/halotok"
project: "https://halotok.insait.ai"
thumbnail: "/papers/assets/vlm/not-all-tokens-are-worth-seeing-halotok/halotok-architecture.svg"
---

# 한 줄 요약

HaloTok은 video VLM이 물체 자체뿐 아니라 바로 이웃한 배경 토큰에 기록된 물체 정보까지 필요하다는 사실을 밝히고, 물체와 그 한 겹의 halo만 vision encoder 전에 남겨 약 48%의 토큰으로 정확도 손실 없이 최대 2배 빠른 학습을 달성한다.

# 논문 정보

- 제목: Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning
- 저자: Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina
- 발표: arXiv:2612.06293v1, 2026-12-03 제출 (venue 확인 필요)
- 링크: [arXiv 초록](https://arxiv.org/abs/2612.06293), [HTML 원문](https://arxiv.org/html/2612.06293), [공식 프로젝트 페이지](https://halotok.insait.ai)
- 코드/프로젝트: [저자 GitHub 저장소](https://github.com/insait-institute/halotok). 프로젝트 페이지는 현재 dataset generator 공개를 명시한다.
- 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 키워드: video-language model, object-centric reasoning, visual token pruning, VQA, vision encoder, background token, HaloTok

# 핵심 아이디어

이 논문의 출발점은 단순하다. 사람이 물체의 움직임만 보고 답할 수 있는 질문이라면 video VLM도 물체가 차지한 patch만 보면 충분할까? Qwen3-VL-8B와 InternVL3.5-8B를 같은 recipe로 다시 학습한 결과, **object token만 남긴 모델은 full-token 모델보다 4–15%p 낮았지만 물체 바로 옆 한 겹의 background token을 함께 남기면 격차가 사라졌다.**

저자들은 이웃 배경을 **halo**라고 부르고 세 가지 개입으로 원인을 좁힌다.

1. Language model에 halo만 보여 줘도 물체 정보를 읽을 수 있지만, encoder 입력에서 물체를 지우면 그 정보가 사라진다. 즉 halo의 픽셀 자체가 아니라 vision encoder가 물체 정보를 그 위치에 써 넣는다.
2. Halo와 먼 배경의 encoder position을 바꾸면 물체 정보도 position을 따라 이동한다. Qwen3-VL의 위반 식별률은 halo의 원래 위치에서 61.0%, halo 위치를 섞으면 26.3%, 먼 위치로 옮기면 7.5%다.
3. Halo가 물체 patch를 직접 attend하는 경로를 자르면 정보가 사라지고, 같은 수의 무작위 attention link를 자를 때는 유지된다. 각 물체의 정보는 주로 자기 halo에 기록된다.

이 분석에서 pruning rule을 바로 얻는다. 저해상도 frozen-encoder feature 위의 작은 MLP가 object cell을 예측하고, 그 cell과 한 겹 halo만 남긴 뒤 나머지 patch를 **vision encoder 전에** 제거한다. 이것이 HaloTok이다.

# VLM 관점에서 중요한 이유

- **배경 토큰을 모두 잡음으로 보는 가정을 반박한다.** Background patch는 자기 픽셀 내용과 무관하게 encoder의 공간적 정보 전달 장소가 될 수 있다. Attention score나 foreground mask만으로 토큰을 자르면 바로 그 object information을 버릴 수 있다.
- **분석과 가속 규칙이 연결된다.** “어떤 토큰이 중요한가”를 성능 상관관계로 끝내지 않고, hiding·position swap·attention blocking으로 인과 경로를 확인한 뒤 같은 발견을 HaloTok 설계로 옮긴다.
- **encoder 전 pruning의 이점을 분명히 한다.** Language model 직전 pruning은 encoder 계산을 이미 치른다. HaloTok은 20,074개에서 평균 9,655개로 입력 토큰을 줄여 Qwen3-VL 학습 step을 2.0배 빠르게 하면서 세 benchmark의 정확도를 유지한다.
- **object-centric video reasoning의 최소 문맥을 정의한다.** 필요한 문맥은 전체 background가 아니라 object token과 인접한 좁은 ring이다. 이는 tracking, embodied perception, long-video memory에서 locality-aware token budget을 설계할 근거가 된다.

# Method

입력 video의 각 frame을 VLM의 patch grid로 나누고, ground-truth mask가 한 픽셀이라도 걸치는 cell을 object token으로 정의한다. 그 object cell에 8-neighborhood로 바로 닿는 한 겹의 cell이 halo다. 학습 분석에서는 정확한 mask를 사용해 full, objects only, objects + halo, coarse view 등의 입력을 만들고, frozen vision encoder와 language model LoRA를 포함한 동일 recipe로 조건별 모델을 따로 학습한다.

HaloTok의 mask-free 추론은 먼저 frame을 낮은 해상도로 한 번 처리한다. Frozen Qwen3-VL vision encoder feature에 작은 MLP head를 적용해 cell별 object score를 예측하고 원래 token grid로 resample한다. 양수 score의 cell을 object로 표시하고 그 주변 halo를 합친다. 예측 개수가 mask에서 정한 budget을 넘으면 낮은 score부터 제거하되 halo를 object보다 먼저 버린다. 이 cap은 **몇 개를 남길지**만 제한하며 어느 cell을 남길지는 predictor가 정한다. Cap이 없는 완전 mask-free 설정도 1.1–1.5배 많은 토큰을 쓰면서 capped 결과의 1%p 안에 머문다.

선택되지 않은 patch는 main vision encoder에 들어가기 전에 제거하고, 선택된 토큰은 원래 position을 유지한다. 따라서 language model에는 object motion을 담은 token과 encoder가 object 정보를 기록하는 인접 halo만 전달된다. 모델은 이 입력 형태로 다시 학습해야 하며, full-token 모델을 inference 때만 prune하는 training-free 변형은 정확도가 크게 떨어진다.

# 핵심 그림

![비디오 프레임을 저해상도로 읽어 작은 MLP가 물체 위치를 예측하고, 물체 토큰과 한 겹 halo만 선택해 나머지 패치를 vision encoder 전에 제거한 뒤 video VLM이 질문에 답하는 HaloTok 파이프라인](/papers/assets/vlm/not-all-tokens-are-worth-seeing-halotok/halotok-architecture.svg)

> 그림. HaloTok 전체 아키텍처와 분석 근거. 출처: [원 논문 Figure 1과 Sections 6–7](https://arxiv.org/html/2612.06293#fig1), [공식 프로젝트 페이지](https://halotok.insait.ai)를 바탕으로 재구성. 원문은 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Object-only와 object+halo의 차이가 실제 pruning pipeline으로 어떻게 이어지는지를 함께 보여 주므로 핵심 그림으로 골랐다.

그림의 위쪽은 **입력 → object predictor → halo 확장 → encoder 전 pruning → video VLM 답변**의 추론 흐름이다. 저해상도 frozen encoder와 MLP는 object cell을 찾는 locator이고, halo expansion은 각 object cell 주위 한 겹을 더한다. Main vision encoder는 선택된 약 절반의 patch만 계산하며, language model은 원래 위치를 유지한 visual token과 질문으로 답을 만든다.

아래쪽은 이 구조를 정당화한 개입이다. Object-only는 물체 픽셀을 보존해도 encoder가 주변 위치에 써 놓은 정보를 잃는다. Object+halo는 그 정보 통로를 함께 보존한다. 기존의 saliency-only 또는 encoder 이후 pruning과 달라진 핵심은 **픽셀 내용이 비어 보이는 이웃 토큰의 정보 운반 역할을 인정하고, 이를 encoder 계산 전에 선택한다는 것**이다.

학습에서는 mask로 object와 halo를 정확히 정해 VLM이 sparse input에 적응하도록 하고 predictor head를 별도로 학습한다. 추론에서는 mask가 빠지고 저해상도 predictor가 위치를 제안한다. 따라서 학습 시의 exact mask와 추론 시의 predicted location을 혼동하면 안 된다.

# Experiments / Results

저자들은 물리 법칙 위반을 찾는 **Plausibility**, 원인·반사실·개수를 묻는 **Cause and Count** 두 합성 video benchmark를 exact object mask와 함께 만들었다. 실제 영상 평가는 Perception Test의 1,000개 video·3,647개 질문을 video-disjoint로 재분할하고 SAM mask를 사용한다. Qwen3-VL-8B와 InternVL3.5-8B의 vision encoder는 frozen이고 language model은 LoRA로 학습한다. 모든 pruning baseline은 같은 training recipe를 쓰며, coarse view와 AutoGaze를 제외하면 HaloTok과 같은 평균 token budget을 맞춘다.

## 주요 실험 결과

| 방법 | 학습 속도 배율 (↑) | 평균 tokens/clip (↓) | Plausibility implausible Qwen / InternVL (%, ↑) | Cause and Count Qwen / InternVL (%, ↑) | Perception Test Qwen / InternVL (%, ↑) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Full-token model | 1.0× | 20,074 | 86.3 / 79.4 | 71.1 / 75.4 | 86.2 / 83.7 |
| **HaloTok** | **2.0×** | **9,655** | **84.8 / 78.3** | **73.6 / 74.8** | **85.8 / 85.4** |
| Temporal redundancy pruning | 2.0× | 9,655 | 83.4 / 71.4 | 69.7 / 73.9 | 86.3 / 84.2 |
| DivPrune | 1.7× | 9,655 | 86.5 / 66.7 | 68.5 / 68.5 | 86.5 / 84.5 |

> 출처: 원 논문 Table 4. Accuracy 단위는 %, speed-up은 full-token 대비 training step 배율, token 수는 Qwen3-VL의 clip 평균이다. Plausibility의 표에는 plausible/implausible 두 열이 있는데, object reasoning이 필요한 implausible 열만 옮겼다. 같은 backbone과 동일 recipe 안에서만 비교했다.

HaloTok은 full-token 대비 토큰을 20,074개에서 9,655개로 **51.9% 줄이고**, Qwen3-VL 학습을 **2.0배** 빠르게 한다. Full-token과의 정확도 차이는 Qwen3-VL에서 Plausibility -1.5%p, Cause and Count **+2.5%p**, Perception Test -0.4%p이고, InternVL에서는 각각 -1.1%p, -0.6%p, **+1.7%p**다. 논문의 paired significance test에서 HaloTok은 어느 설정에서도 유의하게 낮지 않고 한 설정에서는 유의하게 높다.

같은 9,655-token budget에서 temporal redundancy pruning과 비교하면 HaloTok은 Qwen3-VL Cause and Count에서 **+3.9%p**, InternVL Plausibility에서 **+6.9%p** 높다. DivPrune과 비교하면 InternVL Plausibility에서 **+11.6%p**이며, encoder 후 pruning인 DivPrune의 속도도 1.7배에 그친다. 즉 토큰 수만 맞춘다고 되는 것이 아니라 **어디를 남기며 어느 단계에서 줄이는가**가 중요하다.

원 논문 Table 2의 입력 ablation도 핵심이다. Objects only는 full-token보다 조건별로 4–15%p 낮지만 objects + halo는 네 synthetic 설정 모두 1.5%p 이내다. Figure 3의 position intervention에서는 Qwen3-VL이 halo만 원래 위치에서 볼 때 Plausibility 위반을 61.0% 식별하지만 halo를 먼 encoder position으로 옮기면 7.5%로 **53.5%p** 떨어진다. 이는 halo 효과가 단순한 주변 픽셀 texture가 아니라 encoder의 위치 의존 정보 배치라는 증거다.

# Limitations / Discussion

- 저자들이 직접 밝히듯 현재 정의는 **작고 분리된 물체**에 맞춰져 있다. 화면 대부분을 차지하거나 서로 겹치는 물체, 장면 전체의 layout이 정답인 질문에서는 halo가 전체 frame에 가까워져 절감이 줄 수 있다.
- object predictor는 낮은 해상도 frozen feature 위의 작은 head다. 작은 물체나 빠른 움직임을 놓치면 main encoder가 그 patch를 아예 보지 못한다. 논문은 mask-budget cap과 predictor error 민감도를 분석하지만, 자연 영상의 long-tail miss에 대한 안전장치는 제한적이다.
- Plausibility와 Cause and Count는 통제된 synthetic benchmark다. 실제 영상 평가는 Perception Test 한 종류이며, long-form video, egocentric occlusion, OCR, dense crowd에 대한 일반화는 검증하지 않았다.
- 정확한 mask로 학습하고 예측 위치로 평가한다. 완전 mask-free uncapped 추론은 가능하지만 더 많은 토큰과 8% 긴 inference가 필요하다. Dataset generator가 공개됐어도 전체 모델 checkpoint와 재현 recipe의 공개 상태는 별도 확인이 필요하다.
- Headline 2.0배는 두 H200에서 측정한 training step 속도다. I/O worker 수와 GPU에 따라 절대 시간은 바뀌며, 저해상도 locator 비용을 포함한 deployment latency는 환경별로 다시 재야 한다.
- Halo는 encoder와 patch 크기에 의존한다. Qwen3-VL은 32×32 px, InternVL은 52×30 px cell을 쓰므로 “한 겹”의 실제 공간 범위가 다르다. 다른 vision encoder에 같은 ring width를 그대로 적용할 근거는 아직 없다.

# 내가 이해한 핵심

이 논문에서 가장 중요한 발견은 “배경에도 정보가 있다”보다 더 구체적이다. **Vision encoder는 물체 표현을 그 물체가 덮는 token에만 보관하지 않고, 위치 구조를 따라 인접 token에도 분산한다.** 그래서 foreground segmentation으로 보존된 픽셀과 model 내부에서 보존된 정보의 위치가 일치하지 않는다.

HaloTok은 이 차이를 최소 비용으로 받아들인다. Object token만 남기는 극단적 sparsity 대신 바로 옆 ring을 보험처럼 붙인다. 전체 background를 살릴 필요는 없지만, encoder가 정보 복사에 사용하는 local workspace는 살려야 한다는 판단이다. 이 원리는 VLM 압축에서 saliency map만 보지 말고 **encoder 내부의 정보 이동 거리와 receptive field**를 함께 측정해야 한다는 설계 지침으로 읽힌다.

# 다음에 연결해서 읽을 논문

- [FastV: An Efficient Solution for Large Vision-Language Models](https://arxiv.org/abs/2403.06764) — language layer의 attention을 이용한 post-encoder pruning과 HaloTok의 pre-encoder spatial rule을 비교하기 좋다.
- [VisionZip: Longer is Better but Not Necessary in Vision Language Models](https://arxiv.org/abs/2412.04467) — dominant/contextual token 선택과 병합이 background의 분산 정보에 어떤 영향을 주는지 연결할 수 있다.
- [GazeVLM: Efficient Vision-Language Processing via Foveated Imaging](https://arxiv.org/abs/2504.02174) — 학습된 gaze 기반 multi-scale 입력과 object+halo prior의 차이를 볼 수 있다.
- [QAPT: Question-Aware Path Tracing for Vision-Language Models](/papers/vlm/qapt-question-aware-path-tracing) — 질문에 따라 입력 생성 단계부터 계산을 생략하는 방식과 object 위치에 따라 encoder 전 patch를 생략하는 방식을 대비할 수 있다.
