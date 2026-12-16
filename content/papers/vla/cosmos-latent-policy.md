---
title: "Cosmos-Latent-Policy: Acting Through a Video World Model's Latent Gateway"
date: 2026-12-16
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Ziyu Shan, Xiao Ma, Gaoyuan Wu, Dikai Liu, Yatian Pang, Lu Shi, Daquan Zhou, Ruihua Zhang, Duomin Wang, Ming-Yu Liu, Ziwei Wang"
paper: "https://arxiv.org/abs/2612.23913"
code: ""
project: "https://zyshan0929.github.io/Cosmos-Latent-Policy/"
thumbnail: "/papers/assets/vla/cosmos-latent-policy/architecture.svg"
---

# 한 줄 요약

Cosmos-Latent-Policy는 frozen video world model의 motion prior를 256개 latent query에 압축한 뒤 generator를 버리고 action expert만 학습해, 실제 UR7e 평균 성공률을 $\pi_{0.5}$의 54.5%에서 81.0%로 높인다.

# 논문 정보

- 제목: Cosmos-Latent-Policy: Video Foundation Model is Action Policy Learner in Latent Space
- 저자: Ziyu Shan, Xiao Ma, Gaoyuan Wu, Dikai Liu, Yatian Pang, Lu Shi, Daquan Zhou, Ruihua Zhang, Duomin Wang, Ming-Yu Liu, Ziwei Wang
- 발표: 확인 필요 (arXiv v1, 2026-12-15)
- 링크: [arXiv](https://arxiv.org/abs/2612.23913)
- 코드/프로젝트: [프로젝트 페이지](https://zyshan0929.github.io/Cosmos-Latent-Policy/)
- 키워드: latent world model, video foundation model, action expert, flow matching, cross-embodiment

# 핵심 아이디어

Cosmos3-Nano의 reasoner와 video generator 사이에 256개 learnable query를 유일한 conditioning interface로 넣는다. Stage 1에서는 reasoner·generator·VAE를 동결하고 약 105만 query parameter만 video denoising loss로 학습한다. Stage 2에서는 generator와 VAE를 완전히 제거하고, action expert가 reasoner 각 layer의 visual state와 query state만 읽어 16-step action chunk를 만든다. 즉 video world model은 motion prior를 query에 가르치는 training-time teacher이고 실제 policy는 video를 생성하지 않는다.

# VLA 관점에서 중요한 이유

기존 WAM은 미래 frame을 생성하지 않더라도 거대한 video backbone을 policy 안에 남기거나 robot action 학습 중 future representation을 계속 맞춘다. 이 논문은 generator의 conditioning state가 이미 motion 정보를 담아야 한다는 점을 이용해 **world-model knowledge와 실행 계산을 분리**한다. instruction은 query를 통해서만 action expert에 전달되고 visual state는 공간 세부를 직접 제공하므로 semantic task 정보와 geometry의 역할도 구조적으로 나뉜다.

# Robot / Embodied Setting

Stage 1은 web·egocentric·robot 10 datasets, 50 sources에서 284만 clips·9,400만 frames·약 3,000시간을 사용한다. Stage 2는 22 datasets·9 embodiments의 20.3만 robot episodes·1,690만 frames로 mid-training한다. Simulation은 LIBERO, LIBERO-Plus, RoboTwin 2.0, SimplerEnv를 평가한다. 실제 환경은 UR7e arm, 외부 camera 1대와 wrist cameras 2대로 pushing, stacking, ring assembly, covering, placing 5 tasks를 method·task당 40회 수행한다.

# Method

1. **Stage 1 — Imagine:** caption 뒤에 256 queries를 붙이고 frozen generator가 text state가 아니라 query state만 보도록 attention mask를 제한한다. generator의 native flow-matching loss로 query만 학습한다.
2. **Latent gateway:** 1.05M parameter의 query가 prompt가 암시하는 미래 motion을 generator conditioning space에 담는다.
3. **Stage 2 — Act:** generator·VAE를 제거한다. camera views, instruction, query를 처리한 reasoner와 1.3B action expert를 action supervision으로 공동 학습한다.
4. **분리된 context:** expert는 text token을 직접 읽지 않고 layer별 visual state와 query state에 cross-attend한다. visual state는 geometry, query는 instruction-conditioned task semantics를 전달한다.
5. **추론:** noisy action token 16개를 10 Euler steps로 denoise한다. policy는 9B parameter이며 training·inference 모두 video를 생성하지 않는다.

아래 그림을 고른 이유는 “generator로 query를 학습하는 단계”와 “generator 없이 query로 행동하는 단계”의 분리가 이 논문의 가장 중요한 계산·표현 설계이기 때문이다.

# 핵심 그림

![Stage 1에서 frozen video generator가 latent query를 가르치고 Stage 2에서 generator 없이 action expert가 visual·query state로 행동하는 Cosmos-Latent-Policy 구조](/papers/assets/vla/cosmos-latent-policy/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2 및 프로젝트 Method §2.1–2.3](https://zyshan0929.github.io/Cosmos-Latent-Policy/#method). 캡션: Stage 1은 generator의 denoising objective로 latent gateway만 학습하고, Stage 2는 generator와 VAE를 제거해 visual/query state가 action expert를 조건화한다.
>
> Stage 1 입력은 clip caption과 첫 frame이며, frozen reasoner 뒤 query 256개가 frozen generator의 유일한 prompt interface다. Stage 2 입력은 camera views·instruction·robot state이고, 같은 query와 visual state가 1.3B action expert의 16-step flow-matching action을 조건화한다. 기존 WAM과 달리 미래 video를 만들거나 generator를 실행 policy에 보존하지 않는다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                                | Cosmos-Latent-Policy |                   비교 기준 |      차이 | 출처    |
| ---------------------------------------------------------------- | -------------------: | --------------------------: | --------: | ------- |
| UR7e 5 tasks × 40 trials 평균 성공률 (%, ↑)                      |                 81.0 |            $\pi_{0.5}$ 54.5 |   +26.5%p | Table 3 |
| UR7e ring-on-peg 성공률 (%, ↑)                                   |                 62.5 |            $\pi_{0.5}$ 15.0 |   +47.5%p | Table 3 |
| LIBERO-Plus 7 perturbations 평균 성공률 (%, ↑)                   |                 91.5 |       16B Cosmos3-Nano 90.7 |    +0.8%p | Table 1 |
| RoboTwin 2.0 clean/random 평균 (%, ↑)                            |                 90.8 |       16B Cosmos3-Nano 85.9 |    +4.9%p | Table 1 |
| matched SimplerEnv success의 post-training FLOPs (×$10^{18}$, ↓) |                  183 | midtrained Cosmos3-Nano 497 |    -63.2% | §3.4    |
| action-chunk latency (상대, ↓)                                   |                 1.0× |           Cosmos3-Nano 5.0× | 5.0× 빠름 | §3.4    |

실제 robot에서 모든 5 tasks의 평균이 가장 높고 ring assembly의 격차가 가장 크다. ablation에서 query-only는 LIBERO-Plus 36.8%, visual-only는 16.4%로 완전 모델 91.5%보다 크게 낮아 두 context가 상보적임을 보인다. 다만 16B base 대비 LIBERO-Plus +0.8%p는 seed variation 범위로 해석해야 한다.

# Limitations / Discussion

Cosmos3-Nano라는 특정 16B video foundation model에 의존하며 Stage 1만 해도 284만 clips와 frozen generator의 denoising 계산이 필요하다. generator를 deployment에서 제거하지만 9B policy와 1.3B action expert는 여전히 edge robot에 가볍지 않다. 실제 평가는 한 UR7e setup과 5 tabletop tasks에 한정되고, query가 담는 motion prior의 causal 해석보다는 성능 ablation이 중심이다. 프로젝트 페이지는 상세 표를 제공하지만 arXiv v1의 목표 학회 채택과 공개 code URL은 확인되지 않았다.

# 내가 이해한 핵심

이 방법은 world model을 “미래 영상을 내는 module”이 아니라 **행동에 필요한 미래 정보를 query에 증류하는 훈련 환경**으로 사용한다. visual state와 query를 분리해 geometry와 intent를 각각 전달하고, 가장 비싼 generator는 그 interface를 만든 뒤 버린다는 점이 핵심이다.

# 다음에 연결해서 읽을 논문

- [HWM-0](https://arxiv.org/abs/2612.24933): video와 action branch를 공동 실행하는 통합형 WAM
- [Fast-WAM](https://arxiv.org/search/?query=Fast-WAM&searchtype=all): video co-training을 유지하되 inference 생성은 생략하는 비교축
- [World Guidance](https://arxiv.org/search/?query=World+Guidance+robot+policy&searchtype=all): future-feature alignment와 latent query 학습 비교
- [π₀.₅](https://arxiv.org/search/?query=pi+0.5+robot&searchtype=all): 실제 robot 주 비교 baseline
