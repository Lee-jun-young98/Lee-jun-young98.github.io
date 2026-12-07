---
title: "Ψ₀.₁: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation"
date: 2026-12-07
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Hongyi Jing, Jionghao Wang, Songlin Wei, Weiduo Yuan, Liang Heng, Haoyi Lin, Yunwan Fu, Junsoo Kim, Andrew Park, Xiawei Liu, Muchen Xu, Xin Li, Wenping Wang, Di Huang, Yue Wang"
paper: "https://arxiv.org/abs/2612.06431"
code: ""
project: "https://psi-lab.ai/Psi01/"
thumbnail: "/papers/assets/vla/psi-0-1-steerable-humanoid-vla/architecture.svg"
---

# 한 줄 요약

Ψ₀.₁은 language·time-conditioned world model이 2.4초 뒤 목표 이미지를 만들고 VLA planner가 이를 whole-body action으로 변환해, 실제 Unitree G1의 novel pick-and-place와 최대 5분 household routine을 명시적으로 steer한다.

# 논문 정보

- 제목: Ψ₀.₁: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation
- 저자: Hongyi Jing, Jionghao Wang, Songlin Wei, Weiduo Yuan, Liang Heng, Haoyi Lin, Yunwan Fu, Junsoo Kim, Andrew Park, Xiawei Liu, Muchen Xu, Xin Li, Wenping Wang, Di Huang, Yue Wang
- 발표: 확인 필요 (저자 페이지는 Under Review, arXiv v1, 2026-12-03)
- 링크: [arXiv](https://arxiv.org/abs/2612.06431) · [HTML](https://arxiv.org/html/2612.06431)
- 코드/프로젝트: [프로젝트](https://psi-lab.ai/Psi01/) · 코드 공개 여부 확인 필요
- 키워드: humanoid VLA, future-image conditioning, world model, steerability, loco-manipulation, long horizon

# 핵심 아이디어

일반 VLA가 낯선 물체·배치에서 학습 trajectory를 반복하는 문제를, 미래 영상을 action과 함께 출력하는 방식이 아니라 **미래 이미지를 policy의 입력 목표로 제공**해 푼다. predictor는 현재 head-camera image, active subtask prompt, 시간 간격 $\Delta t$에서 한 장의 future image를 만들고, planner는 current image·전체 instruction·future image·proprioception에서 variable-length whole-body action chunk를 생성한다. SONIC controller와 Real-Time Chunking이 이를 연속 동작으로 실행한다.

# VLA 관점에서 중요한 이유

Ψ₀.₁은 world model과 VLA의 역할을 명확히 분리한다. world model은 language를 시각적 goal로 변환하고, VLA는 현재 상태에서 그 goal로 가는 action을 담당한다. 특히 current/future frame 사이 1–4초에 해당하는 **가변 길이 action**을 pretraining target으로 삼아 future-image token을 무시하기 어렵게 만든다. 이는 co-generated video가 action을 간접적으로 돕는 WAM보다 더 명시적인 test-time steerability interface다.

# Robot / Embodied Setting

Unitree G1(29 body DoF)에 양손 Dex3-1(각 7 DoF), 2-DoF neck, ZED Mini egocentric camera를 장착한다. 실제 평가는 tabletop PnP, trash bin·cart를 오가는 whole-body PnP, 다섯 household task의 최대 5분 routine으로 구성된다. novel object·container·layout과 학습에 없던 Task 2→Task 5 early transition을 포함한다. predictor는 별도 RTX 5090, planner와 subtask predictor는 다른 RTX 5090에서 실행된다.

# Method

1. **Subtask predictor:** 전체 instruction을 짧은 active prompt로 분해하고 1초마다 continue/switch와 진행도를 판단한다. 약 70시간, 37k subtask annotation으로 학습한다.
2. **Future-image predictor:** Cosmos3-Nano generation tower가 current image, subtask prompt, $\Delta t$를 받아 한 latent frame만 생성한다. caption과 temporal RoPE frame rate 양쪽에 time horizon을 넣는다.
3. **Variable-length VLM pretraining:** Qwen3-VL-2B 기반 planner가 human egocentric video의 current/future frame 사이 1–4초 action sequence(10–40 step)를 FAST token으로 예측한다. future가 멀수록 target 길이도 늘어난다.
4. **Humanoid post-training:** 약 100시간의 SONIC demonstration으로 670M flow-based MM-DiT action expert를 학습하고, target task에 multi-task fine-tuning한다. VLM은 pretraining 뒤 freeze한다.
5. **Whole-body action:** 14차원 hand joint target, SONIC motion token, 2차원 neck target을 합친 80차원 action을 출력한다.
6. **실시간 실행:** world model은 0.8초마다 2.4초 뒤 이미지를 만들고, planner가 최신 future image에 조건화한 chunk를 RTC로 inpainting·연결해 SONIC에 스트리밍한다.

아래 그림은 원 논문 Figure 2의 **predictor–planner–controller 전체 구조와 세 단계 planner 학습**을 골랐다. 성능의 핵심이 단일 backbone보다 미래 목표를 만드는 모델과 실제 whole-body action을 생성하는 모델의 분업에 있기 때문이다.

# 핵심 그림

![현재 영상과 subtask prompt에서 미래 이미지를 만들고 current future image 쌍에 조건화한 VLA planner가 whole-body action chunk를 생성해 SONIC으로 실행하는 Psi 0.1 구조](/papers/assets/vla/psi-0-1-steerable-humanoid-vla/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §3.2–3.4](https://arxiv.org/html/2612.06431#S3). 캡션: time-conditioned image world model이 시각적 goal을 만들고, variable-length action pretraining과 humanoid post-training을 거친 planner가 이를 80차원 whole-body action chunk로 바꿔 SONIC/RTC로 실행한다.
>
> 추론 입력은 현재 head-camera image, language instruction, proprioception이다. subtask predictor가 active prompt를 고르고 world model이 $I_{t+\Delta t}$를 생성한다. planner의 frozen VLM은 current/future image와 instruction을 읽고 MM-DiT action expert가 chunk를 만든다. 기존 VLA가 현재 관측만 보고 익숙한 동작을 재생하거나 WAM이 video를 출력으로만 생성하는 것과 달리, Ψ₀.₁은 미래 이미지를 action policy의 명시적 goal input으로 사용한다.

# Experiments / Results

## 주요 실험 결과

| 같은 20-trial planner ablation / success (↑) |   Ψ₀.₁ full |                                                비교 기준 |  차이 | 출처             |
| -------------------------------------------- | ----------: | -------------------------------------------------------: | ----: | ---------------- |
| Tabletop PnP                                 | 75% (15/20) |                             Ψ₀ + current-only 15% (3/20) | +60%p | Table 1 (f vs a) |
| Whole-body PnP                               | 80% (16/20) |                             Ψ₀ + current-only 20% (4/20) | +60%p | Table 1 (f vs a) |
| Tabletop PnP                                 | 75% (15/20) | variable-length, humanoid post-training 없음 70% (14/20) |  +5%p | Table 1 (f vs e) |
| Whole-body PnP                               | 80% (16/20) | variable-length, humanoid post-training 없음 65% (13/20) | +15%p | Table 1 (f vs e) |

Table 1은 각 task에서 in-domain 10회와 novel setting 10회를 합친 동일한 20회 평가다. 같은 Ψ₀ VLM에 future image만 추가한 비교(a→c)도 tabletop 15→55%(+40%p), whole-body 20→45%(+25%p)로 올라가 명시적 visual goal 자체의 효과를 분리한다. 전체 5-task routine은 10회 중 3회(30%) 무개입 완주했고 baseline은 0회였지만, 정확한 baseline task-progress 값은 Figure 4의 그래프에만 있어 이 표에는 임의로 옮기지 않았다.

# Limitations / Discussion

성능 상한은 future-image 품질에 묶이며, 잘못된 subtask나 모호한·물리적으로 불가능한 미래 이미지는 planner를 잘못 steer할 수 있다. 모든 실제 결과가 한 연구실의 Unitree G1 한 대에서 나오고 novel setting도 조건당 6회 수준이라 통계적 불확실성이 크다. 시스템은 두 RTX 5090과 여러 학습 모델을 필요로 하며, high-level reasoning agent는 아직 predictor에 통합되지 않았다. 무개입 routine 완주율도 30%여서 장시간 자율성은 여전히 intervention에 의존한다.

# 내가 이해한 핵심

이 논문의 핵심은 world model을 "행동과 함께 미래를 상상하는 보조 loss"가 아니라 **VLA가 따라갈 수 있는 외부 visual command generator**로 바꾼 것이다. 그리고 future image와 action horizon을 결속한 variable-length pretraining이 planner가 그 command를 실제로 읽게 만든다.

# 다음에 연결해서 읽을 논문

- [Ψ₀](https://arxiv.org/abs/2603.12263): planner의 humanoid VLA 출발점
- [Cosmos](https://arxiv.org/search/?query=Cosmos+world+foundation+model&searchtype=all): future-image predictor의 생성 backbone 계열
- [Real-Time Chunking](https://arxiv.org/search/?query=Real-Time+Chunking+robot&searchtype=all): 비동기 action chunk 연결 방식
- [Next-WAM](https://arxiv.org/abs/2612.05971): future prediction과 action 생성을 통합하는 any-to-any WAM 비교축
