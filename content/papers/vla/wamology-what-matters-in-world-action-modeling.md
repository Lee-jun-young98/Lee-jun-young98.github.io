---
title: "WAMology: What Matters in World Action Modeling"
date: 2026-12-18
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, Jenai Xuning Yang, Yashraj Narang, Fabio Ramos"
paper: "https://arxiv.org/abs/2612.29375"
code: ""
project: ""
thumbnail: "/papers/assets/vla/wamology-what-matters-in-world-action-modeling/architecture.svg"
---

# 한 줄 요약

WAMology는 200개 이상 정책과 300만 회 이상 rollout으로 WAM 설계축을 분리 실험해, video loss·future conditioning·sparse history가 일반화에 핵심임을 보이고 1.3B recipe로 실제 Franka 8-task 평균 성공률 80%를 달성한다.

# 논문 정보

- 제목: WAMology: What Matters in World Action Modeling
- 저자: Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, Jenai Xuning Yang, Yashraj Narang, Fabio Ramos
- 발표: 확인 필요 (arXiv v1, 2026-12-17)
- 링크: [arXiv](https://arxiv.org/abs/2612.29375) · [HTML](https://arxiv.org/html/2612.29375v1)
- 코드/프로젝트: 공개 링크 확인 필요
- 키워드: world-action model, video-action coupling, flow matching, observation history, robot foundation model

# 핵심 아이디어

WAM을 하나의 architecture 이름이 아니라 세 요소—video-pretrained backbone, joint video loss, predicted-future-conditioned action—의 조합으로 정의하고 각각을 통제 실험한다. 이어 action coupling 6종, frozen VLM, DiT 크기와 VAE 압축, visual target, observation/prediction sequence를 같은 data와 budget에서 비교한다. 가장 강한 선택을 합친 WAMology-1은 Wan 2.1 1.3B, RynnBrain 1.1 2B condition, 7초 sparse history, 2.4초 future, MoT coupling을 사용한다.

# VLA 관점에서 중요한 이유

새 WAM 논문들이 여러 설계 변수를 동시에 바꾸는 탓에 무엇이 실제 성능을 만든지 알기 어려웠다. 이 연구는 coupling architecture 자체보다 video objective와 future conditioning, observation history, spatial token density가 더 중요할 수 있음을 보인다. 특히 표준 LIBERO처럼 포화된 benchmark에서는 action-only ablation도 95.4%를 유지하지만, RoboLab에서는 video loss 제거 시 38.4%에서 2.6%로 붕괴해 평가 난도가 결론을 바꾼다.

# Robot / Embodied Setting

학습은 simulation LIBERO·RoboDojo와 실제 teleoperation DROID(최대 350시간)를 사용한다. 평가는 LIBERO 및 Plus/PRO/MAX perturbation, RoboDojo, DROID-to-sim RoboLab-120·MolmoSpaces·MolmoSpaces-CommonSense, 실제 Franka arm으로 이어진다. 실제 실험은 DROID 구성의 외부 camera 2대와 wrist camera 1대, 8 tasks, task당 동일한 20개 초기 조건(총 160 trials)이다.

# Method

1. **기본 WAM:** causal VAE가 context와 future frame을 latent로 바꾸고, video DiT와 action stream이 future latent·action chunk의 flow velocity를 공동 예측한다.
2. **세계 모델 요소 분해:** video pretraining, video loss, predicted-future conditioning을 하나씩 제거해 역할을 측정한다.
3. **표현·구조 탐색:** 6개 video–action coupling, Wan VAE/DINOv2/V-JEPA2/point-track target, frozen VLM 유무와 VAE 압축률을 비교한다.
4. **시간 설계:** 첫 frame과 과거 8개 frame을 1초 간격으로 넣어 7초를 3개 clean latent로 encoding하고, future는 stride 3의 latent 3개로 약 2.4초를 예측한다.
5. **WAMology-1:** Wan 2.1 1.3B + RynnBrain condition + sparse history + MoT를 조합하고 target dataset만으로 joint video–action fine-tuning한다.

아래 그림은 단일 논문 architecture보다 이 연구가 최종적으로 권하는 WAMology-1 pipeline을 재구성했다. 입력 history에서 video future와 action chunk가 갈라지고 다시 결합되는 흐름이 핵심 설계 결론을 가장 잘 압축하기 때문이다.

# 핵심 그림

![현재와 과거 관측, 언어와 proprioception을 입력받아 causal VAE와 Wan DiT가 미래 latent를 만들고 MoT action stream이 action chunk를 출력하는 WAMology-1 구조](/papers/assets/vla/wamology-what-matters-in-world-action-modeling/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 §3.3, §5.6, §6 및 Appendix B.1](https://arxiv.org/html/2612.29375v1#S6). 캡션: sparse observation history와 2.4초 future prediction을 1.3B video backbone, frozen VLM condition, MoT action stream에 결합한 최종 recipe.
>
> 입력은 instruction, 현재 frame, 첫 frame과 1초 간격의 과거 8 frame, proprioception이다. causal VAE는 history를 3개 clean latent로 압축하고 Wan DiT는 3개 future latent를 flow matching으로 예측한다. frozen RynnBrain feature는 unseen instruction/object semantics를 보완하고, MoT action stream은 predicted future와 상태를 읽어 action chunk를 낸다. 학습에서는 video와 action loss를 함께 쓰며, 추론에서 future prediction이 inverse-dynamics style action generation을 조건화한다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                | WAMology-1 |             비교 기준 |    차이 | 출처             |
| ------------------------------------------------ | ---------: | --------------------: | ------: | ---------------- |
| 실제 Franka 8 tasks, 평균 SR, 160 trials (%, ↑)  |       80.0 |        DreamZero 71.3 |  +8.7%p | Table 4          |
| 실제 Franka 8 tasks, history 효과 (%, ↑)         |       80.0 |       no-history 60.6 | +19.4%p | Table 4          |
| 실제 Franka pouring SR (%, ↑)                    |       85.0 | 차상위 DreamZero 55.0 | +30.0%p | Table 4          |
| RoboLab-120 zero-shot SR (%, ↑)                  |       49.9 |         Praxis-1 46.2 |  +3.7%p | Figure 11 / §6.1 |
| MolmoSpaces zero-shot SR (%, ↑)                  |       53.6 |    ZoeInside-VLA 49.5 |  +4.1%p | Figure 11 / §6.1 |
| RoboLab-120, full WAM vs. video-loss 제거 (%, ↑) |       38.4 |                   2.6 | +35.8%p | Figure 3         |

실제 robot 평균에서 WAMology-1은 π₀.₅ 46.3%, Cosmos 3-Nano 61.9%, DreamZero 71.3%를 모두 앞선다. 다만 inference는 GB300에서 chunk당 237 ms로 π₀.₅의 17 ms보다 느리다. 성능 우위와 제어 주기 비용을 함께 봐야 한다.

# Limitations / Discussion

저자들이 명시하듯 한 번에 한 축만 바꾸는 실험은 interaction effect를 충분히 다루지 못한다. backbone은 Wan 계열 최대 5B, robot data는 single-dataset 최대 350시간으로 제한되어 14B급 또는 multi-embodiment mid-training에서 결론이 유지되는지는 미확인이다. baseline 수치는 일부 leaderboard와 원 논문에서 가져왔고 self-evaluation 결과와 섞여 있다. 실제 실험도 Franka 한 구성과 8 tasks에 집중되어 있으며, 237 ms inference는 고주파 reactive control에 여전히 부담이다.

# 내가 이해한 핵심

WAMology의 가장 중요한 결론은 “어떤 coupling block을 새로 만들었는가”보다 **미래를 실제 학습 목표로 유지하고, 그 미래를 action이 읽게 하며, 실패를 기억할 관측 history를 주었는가**가 일반화 성능을 더 크게 좌우한다는 점이다. 작은 포화 benchmark만으로는 이 차이를 보기 어렵다.

# 다음에 연결해서 읽을 논문

- [DreamZero](https://arxiv.org/search/?query=DreamZero+robot&searchtype=all): pretrained video backbone 기반 WAM baseline
- [HWM-0](https://arxiv.org/abs/2612.24933): 의미·video·action을 대규모로 통합한 world model
- [Cosmos-Latent-Policy](https://arxiv.org/abs/2612.23913): video generation을 제거하고 latent gateway만 action에 쓰는 대조축
- [SwiftWAM](https://arxiv.org/abs/2612.29342): from-scratch rolling latent WAM과 실시간 배포
