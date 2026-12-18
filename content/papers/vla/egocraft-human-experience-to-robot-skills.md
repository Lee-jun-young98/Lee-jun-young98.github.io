---
title: "EgoCraft: A Recipe for Turning Human Experience into Robot Skills"
date: 2026-12-18
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Yan Huang et al."
paper: "https://arxiv.org/abs/2612.29351"
code: ""
project: ""
thumbnail: "/papers/assets/vla/egocraft-human-experience-to-robot-skills/architecture.svg"
---

# 한 줄 요약

EgoCraft는 10만 시간 이상의 1인칭 인간 비디오를 품질 선별된 손목 action, 1초 뒤 visual feature, embodied VQA로 바꾸어 공동 학습하고, 4개 실제 few-shot task에서 50개 demonstration만으로 100개를 쓴 π₀.₅를 넘어선다.

# 논문 정보

- 제목: EgoCraft: A Recipe for Turning Human Experience into Robot Skills
- 저자: Yan Huang et al.
- 발표: 확인 필요 (technical report, arXiv v1, 2026-12-17)
- 링크: [arXiv](https://arxiv.org/abs/2612.29351) · [HTML](https://arxiv.org/html/2612.29351v1)
- 코드/프로젝트: 공개 링크 확인 필요
- 키워드: egocentric pre-training, vision-language-action, joint flow matching, embodied VQA, human-to-robot transfer

# 핵심 아이디어

한 인간 영상에서 세 종류의 supervision을 분리한다. retargeting error가 작은 L1–L2 trajectory는 action과 future visual prediction을 함께 감독하고, 정확도가 낮은 L3–L5 trajectory와 action-free video는 visual prediction에만 쓴다. 정적 frame에서는 scene understanding·object localization·hand motion 질문을 만들어 embodied VQA를 학습한다. 이 세 신호는 Qwen3.5-VL-4B conditioning backbone과 약 300M parameter Joint DiT에서 만나며, noisy action chunk와 1초 뒤 DINOv3 feature를 공동 denoising한다.

# VLA 관점에서 중요한 이유

EgoCraft의 핵심은 인간 비디오에 억지 action label을 모두 붙이는 것이 아니라 **label 신뢰도에 따라 loss 경로를 바꾸는 것**이다. 동작 오차가 큰 영상도 버리지 않고 world-dynamics supervision으로 남기며, VQA는 저데이터 instruction grounding prior를 제공한다. action, 미래 시각 상태, 언어 grounding을 한 표현 안에 묶어 human-to-robot embodiment gap을 supervision routing 문제로 다룬다.

# Robot / Embodied Setting

사전학습 corpus는 10만 시간 이상의 egocentric recording과 3,318만 embodied VQA pair를 포함한다. 실제 평가는 AgiBot G02 한 플랫폼에서 SP-90D parallel gripper, 20-DoF WUJI Gen 1/2 dexterous hand를 교체해 수행한다. zero-shot suite는 100개 instruction·checkpoint당 500 trials이고, post-training 평가는 4개 few-shot, 6개 dexterous, 4개 8–9 stage long-horizon task로 구성된다. simulation에서는 RoboCasa365와 RoboCasa-GR1-Tabletop을 사용한다.

# Method

1. **자동 data pipeline:** 인간 손목 궤적을 robot action space로 retarget하고 median error로 L1–L5를 매긴다. 동시에 template와 VLM 검증으로 embodied VQA를 만든다.
2. **공유 표현:** 양팔 wrist translation·rotation과 embodiment별 gripper/hand channel을 52차원 state/action으로 표현하고, 없는 channel은 mask한다.
3. **VLM conditioning:** Qwen3.5-VL-4B가 head/wrist image와 instruction을 encoding하고 native language head는 VQA를 예측한다.
4. **Joint DiT:** state 1 token, 미래 DINOv3 patch 196 tokens, 30-step action tokens를 묶어 8개 block에서 cross-attention과 joint self-attention을 교대로 수행한다.
5. **Supervision-aware routing:** action+vision sample은 두 flow loss를, vision-only sample은 learnable placeholder를 넣어 visual loss만, VQA sample은 language cross-entropy만 적용한다.

아래 그림은 Figure 6을 골격으로 재구성했다. 이 논문의 차별점인 **입력별 routing과 action–future coupling**을 한눈에 보여 주며, 단순한 dataset 규모보다 어떤 label이 어느 loss로 들어가는지가 더 중요하기 때문이다.

# 핵심 그림

![인간과 로봇 데이터를 품질별로 라우팅해 Qwen3.5-VL과 Joint DiT에서 VQA, 미래 시각 특징, action chunk를 공동 학습하는 EgoCraft 구조](/papers/assets/vla/egocraft-human-experience-to-robot-skills/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 6 및 §4.1–4.3](https://arxiv.org/html/2612.29351v1#S4). 캡션: 신뢰할 수 있는 trajectory만 action branch를 감독하고, 나머지 video와 VQA는 각각 visual-dynamics와 grounding branch를 학습한다.
>
> 입력은 head/wrist image, instruction, proprioception과 supervision 유형이다. Qwen3.5-VL은 공통 conditioning feature를 만들고, Joint DiT는 1초 뒤 DINOv3 feature와 30-step action chunk를 함께 denoising한다. 학습에서는 sample routing이 손실을 선택하며, 추론에서는 실제 state/action encoder를 사용해 action chunk를 출력한다. 미래 feature와 action token 사이의 joint attention이 시각적 결과와 motor intent를 직접 연결하는 점이 기존 action-only VLA와 다르다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                                            | EgoCraft |                       비교 기준 |    차이 | 출처      |
| ---------------------------------------------------------------------------- | -------: | ------------------------------: | ------: | --------- |
| G02 4-task few-shot 평균 SR, EgoCraft 50 demos vs. baseline 100 demos (%, ↑) |     49.0 |                       π₀.₅ 42.0 |  +7.0%p | Figure 14 |
| G02 4-task few-shot 평균 SR, 모두 100 demos (%, ↑)                           |     76.0 |                       π₀.₅ 42.0 | +34.0%p | Figure 14 |
| 4개 8–9 stage long-horizon task, full-task SR, 40 trials (%, ↑)              |     30.0 |                        π₀.₅ 5.0 | +25.0%p | Figure 19 |
| long-horizon 전체 progress score (0–100, ↑)                                  |     72.6 |                       π₀.₅ 22.6 | +50.0점 | Figure 19 |
| RoboCasa-GR1-Tabletop, 50K post-training steps 전체 SR (%, ↑)                |    87.08 |                       VLM 83.08 | +4.00%p | Table 2   |
| action-label 품질 선별, 4-task 실제 평균 SR (%, ↑)                           |     50.0 | 모든 recovered action 사용 22.0 | +28.0%p | Figure 28 |

few-shot의 49%와 42%는 사용한 demonstration 수가 다르므로 data efficiency 비교이며, 동일 예산 성능 비교는 100-demo 행을 봐야 한다. long-horizon에서는 성공률뿐 아니라 연속 완료 stage도 6.1 대 1.5로 늘어, 단순 grasp보다 후속 coordination에서 이득이 컸다.

# Limitations / Discussion

arXiv v1 technical report이며 목표 top venue 채택은 확인되지 않았다. 10만 시간 corpus의 수집 분포와 annotation pipeline, 3,318만 QA 생성·검증 비용은 재현 장벽이 높다. 저자들도 더 세밀한 human-hand representation이 오히려 4-task 성공률을 23%에서 12%로 낮춘다고 보고해, 인간 표현의 세밀함이 robot transfer와 자동으로 비례하지 않음을 보여 준다. zero-shot 100 tasks와 실제 post-training task가 모두 같은 G02 계열에 집중되어 다른 embodiment로의 직접 일반화는 더 검증해야 한다.

# 내가 이해한 핵심

EgoCraft는 “인간 비디오를 얼마나 많이 action으로 바꿀까”보다 “각 영상에서 믿을 수 있는 신호만 어느 objective에 보낼까”를 중심 문제로 삼는다. 불완전한 action은 배제하되 그 영상의 미래 변화와 semantics는 보존하는 선택적 supervision이 규모의 효율을 만든다.

# 다음에 연결해서 읽을 논문

- [HWM-0](https://arxiv.org/abs/2612.24933): 인간·로봇·simulation을 의미·video·action으로 통합하는 대규모 world model
- [Dyna-2](https://arxiv.org/search/?query=Dyna-2+robot&searchtype=all): 대규모 egocentric video–action pretraining
- [PhysBrain](https://arxiv.org/search/?query=PhysBrain+embodied&searchtype=all): embodied VQA를 robot representation에 넣는 접근
- [π₀.₅](https://arxiv.org/search/?query=pi+0.5+robot&searchtype=all): few-shot 및 open-world baseline
