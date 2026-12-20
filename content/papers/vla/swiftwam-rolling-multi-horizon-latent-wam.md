---
title: "SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch"
date: 2026-12-20
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou"
paper: "https://arxiv.org/abs/2612.29342"
code: "https://github.com/DAGroup-PKU/SwiftWAM"
project: "https://dagroup-pku.github.io/SwiftWAM/"
thumbnail: "/papers/assets/vla/swiftwam-rolling-multi-horizon-latent-wam/architecture.svg"
---

# 한 줄 요약

SwiftWAM은 작은 frozen visual feature 위에서 dense near·sparse far 미래를 1-NFE로 굴리고 language-blind Flow-IDM이 행동을 복원해, from-scratch 0.63B 모델을 RTX 4090 한 장에서 15–30 Hz로 구동한다.

# 논문 정보

- 제목: SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation
- 저자: Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou
- 발표: 확인 필요 (arXiv v1, 2026-12-17)
- 링크: [arXiv](https://arxiv.org/abs/2612.29342) · [HTML](https://arxiv.org/html/2612.29342v1)
- 코드/프로젝트: [GitHub](https://github.com/DAGroup-PKU/SwiftWAM) · [Project](https://dagroup-pku.github.io/SwiftWAM/)
- 키워드: world-action model, rolling flow matching, multi-horizon prediction, inverse dynamics, real-time manipulation

# 핵심 아이디어

거대한 pretrained video/VLM backbone 없이도 WAM에 필요한 예측 지평을 잘 배치하면 성능과 반응성을 함께 얻을 수 있다는 주장이다. Frozen DINO-S feature와 Flan-T5 embedding 위에 작은 DiT world model을 처음부터 학습하고, 가까운 미래 1–8 frame은 촘촘히, 먼 미래는 16–64 frame을 드문 slot으로 예측한다. 행동은 언어를 직접 보지 않는 별도 wrist Flow-IDM이 near visual plan에서 복원한다.

# VLA 관점에서 중요한 이유

SwiftWAM은 WAM의 높은 성능이 반드시 수십억 parameter video generator의 사전학습에서 오는지 묻는다. 결과는 far-horizon slot이 작은 backbone의 조건 이해를 보완하고, language-blind IDM bottleneck이 지시문 표현 변화에도 시각 계획을 통해 행동을 유지할 수 있음을 보여준다. Async 변형은 이전 cycle의 cached plan에서 행동을 먼저 내고 world-model update를 뒤로 겹쳐 제어 critical path를 짧게 만든다.

# Robot / Embodied Setting

시뮬레이션은 RoboTwin 2.0 C2R 50 tasks, LIBERO Standard/Plus/PRO/Para, long-context MIKASA-Robo-VLA를 사용한다. 실제 배포는 dual 6-DoF Piper arm의 COBOT MAGIC, RealSense D435 세 대, RTX 4090 한 장에서 수행한다. 실제 세 task는 conveyor block stacking, cards/seeds serving, bimanual tabletop cleanup이며 총 69 trials이다.

# Method

1. **Frozen 표현:** DINOv2-S 또는 DINOv3-S가 main/wrist image를 16×16 feature grid로, Flan-T5-Large가 instruction을 embedding한다.
2. **Multi-horizon WM:** 최근 4 frame 또는 pooled full-episode history에서 dense near slot `+1…+8`과 sparse far slot `+16…+64`를 DiT flow matching으로 예측한다.
3. **Rolling 1-NFE:** slot별 cached latent를 shifted noise schedule로 다시 섞고 한 번의 Euler step으로 갱신한다. episode 시작만 4-step으로 초기화한다.
4. **Flow-IDM:** near visual plan, 최신 wrist feature와 proprioception으로 16-step action chunk를 생성한다. 언어를 직접 보지 않아 instruction은 visual plan을 통해서만 행동에 전달된다.
5. **Async 배포:** 이전 cycle의 shifted cached plan으로 IDM이 즉시 행동을 내고, 현재 world-model update는 비동기로 수행한다.

아래 그림은 원 논문 Figure 2의 전체 architecture와 synchronous/async 차이를 재구성했다. 이 논문의 핵심 기여는 특정 encoder보다 multi-horizon rolling plan과 critical-path 분리이므로 두 흐름을 한 장에서 비교했다.

# 핵심 그림

![카메라와 언어 입력이 frozen encoder, rolling multi-horizon world model, near visual plan과 language-blind Flow-IDM을 지나 action chunk가 되며 async 배포에서는 이전 plan으로 행동을 먼저 내는 SwiftWAM 구조](/papers/assets/vla/swiftwam-rolling-multi-horizon-latent-wam/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §3.1–3.3](https://arxiv.org/html/2612.29342v1#S3). 캡션: frozen feature 공간의 near/far latent plan, 1-NFE rolling update, language-blind wrist Flow-IDM과 SwiftWAM-Async의 실행 순서.
>
> 입력 main/wrist image와 instruction은 각각 frozen DINO-S와 Flan-T5로 변환된다. DiT world model은 가까운 8개 frame과 드문 far slot을 함께 갱신하고, 그중 near plan만 IDM으로 전달한다. 학습은 world-model velocity loss와 별도의 action flow loss를 사용한다. 동기식 추론은 WM 뒤에 IDM을 실행하지만 async는 이전 plan과 최신 wrist/state로 action을 먼저 내므로 WM latency가 critical path에서 빠진다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                          | SwiftWAM |                비교 기준 |     차이 | 출처            |
| ---------------------------------------------------------- | -------: | -----------------------: | -------: | --------------- |
| RoboTwin 2.0 C2R, 동일 3D re-render data 평균 SR (%, ↑)    |    78.73 |               π₀.₅ 63.83 | +14.90%p | Table 1 / §4.2  |
| RoboTwin 2.0 C2R, 동일 3D data from-scratch 평균 SR (%, ↑) |    78.73 |             GAWM-X 73.61 |  +5.12%p | Table 1 / §4.2  |
| MIKASA hidden-cue, full-history SR (%, ↑)                  |     66.4 |             MME-VLA 21.0 |  +45.4%p | §4.4            |
| 실제 dynamic hand-shift serving SR (%, ↑)                  |     62.5 |           정적 hand 93.3 |  -30.8%p | Figure 4 / §4.5 |
| RTX 4090 TensorRT FP8 end-to-end latency (ms, ↓)           |      7.5 | uncompiled decision 51.8 | -44.3 ms | Figure 4 / §4.5 |

RoboTwin 비교는 같은 3D re-rendered trajectory tier 안에서만 계산했다. 실제 로봇은 세 task 총 69 trials에서 stacking 60.0%(9/15), static serving 93.3%(14/15), dynamic serving 62.5%(20/32), cleanup 85.7%(6/7)를 기록했다. Dynamic hand 이동에서 30.8%p 하락한 결과는 높은 제어 주파수가 곧 강한 동적 일반화를 보장하지는 않음을 보여준다.

# Limitations / Discussion

LIBERO의 synthetic-data 수치는 약 31k rendered perturbation과 text paraphrase를 포함하므로 standard-only 모델과 직접 비교할 때 주의해야 한다. 실제 실험은 한 bimanual platform과 세 task, 69 trials에 제한된다. 저자 결과에서도 dynamic hand shift 성공률이 정적 조건보다 크게 낮다. WM과 IDM의 분리 학습은 행동 label 없는 video 확장에 유리하지만, plan error가 주 병목이며 oracle visual plan이 benchmark에 따라 +14.1~62.0%p를 더한다.

# 내가 이해한 핵심

SwiftWAM의 포인트는 “더 작은 생성기” 자체가 아니라 **가까운 미래는 실행 가능한 세밀함으로, 먼 미래는 지시와 목표를 붙드는 희소 anchor로 배치하고, 행동 복원기는 그 계획만 읽게 하는 것**이다. Async는 이 표현 설계를 실제 제어 주기 이점으로 바꾼 시스템 기여다.

# 다음에 연결해서 읽을 논문

- [WAMology](https://arxiv.org/abs/2612.29375): WAM 설계축을 대규모 통제 실험으로 분해한 동시기 연구
- [StateWAM](https://arxiv.org/abs/2612.11841): persistent world state와 장기 기억을 다루는 대안
- [EdgeWAM](https://arxiv.org/abs/2612.08581): edge device용 one-step WAM의 효율성 비교
