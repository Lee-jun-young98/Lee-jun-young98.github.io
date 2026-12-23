---
title: "OneFlow: Parallelizing Flows for One-Pass Action Generation"
date: 2026-12-23
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Kangye Ji, Yanze Zou, Hanyun Cui, Zhijian Fang, Yuzhi Huang, Jingyan Jiang, Chenglei Wu, Yuan Meng, Zhi Wang"
paper: "https://arxiv.org/abs/2612.37079"
code: ""
project: "https://ky-ji.github.io/oneflow/"
thumbnail: "/papers/assets/vla/oneflow-parallel-one-pass-action-generation/architecture.svg"
---

# 한 줄 요약

OneFlow는 flow policy의 여러 denoising step을 재계획 시점에 걸친 rolling action-chunk pipeline으로 바꿔, 재학습 없이 매 시점 한 번의 batched forward만으로 기존 multi-step 성능을 유지하고 OneFlow+에서 최대 30.3배 가속한다.

# 논문 정보

- 제목: Parallelizing Flows for One-Pass Action Generation
- 저자: Kangye Ji, Yanze Zou, Hanyun Cui, Zhijian Fang, Yuzhi Huang, Jingyan Jiang, Chenglei Wu, Yuan Meng, Zhi Wang
- 발표: 확인 필요 (arXiv v1, 2026-12-22)
- 링크: [arXiv](https://arxiv.org/abs/2612.37079) · [HTML](https://arxiv.org/html/2612.37079v1)
- 코드/프로젝트: [공식 프로젝트](https://ky-ji.github.io/oneflow/) · 코드 공개 확인 필요
- 키워드: flow matching, one-pass action generation, rolling pipeline, VLA inference, world action model, streaming control

# 핵심 아이디어

일반 flow sampler는 한 action chunk를 noise에서 action까지 $N$번 직렬 denoise한다. OneFlow는 서로 다른 noise level의 **완전한 action chunk $N+1$개**를 유지하고, 이번 제어 주기에는 각 chunk를 한 단계씩 동시에 전진시킨다. 그러면 한 주기 안에서는 병렬이고 여러 재계획 주기에 걸쳐서는 순차적인 대각선 denoising이 된다. 최신 관측에 맞춰 horizon을 shift·extend하고, 한 번의 batched velocity network 호출 뒤 모든 중간 chunk를 닫힌형식으로 재구성한다.

# VLA 관점에서 중요한 이유

$\pi_0$, GR00T, XR0 같은 flow VLA와 Fast-WAM/OpenWAM은 action quality를 위해 반복 denoising을 쓰지만 closed-loop 응답성이 낮다. OneFlow는 architecture나 weight를 바꾸지 않고 **추론 schedule만 재배치**해 VLA와 WAM에 공통 적용한다. 특히 1-step native가 무너지는 Fast-WAM에서도 10-step 수준의 성공률을 유지하므로, 계산을 버리는 distillation이 아니라 시간축에 분산하는 방식으로 quality–latency trade-off를 바꾼다.

# Robot / Embodied Setting

RoboMimic의 state/RGB flow policy, SimplerEnv의 Xiaomi Robotics 0과 GR00T N1.7, RoboTwin 2.0의 Fast-WAM과 OpenWAM을 평가한다. WAM은 50개 task의 clean/randomized setting을 쓴다. 실제 Franka+GR00T N1.7 평가는 hockey, rolling bottle grasp, conveyor bowl stacking, moving-car following 네 동적 task이며 방법당 task별 50 episode다. 실제 추론은 RTX 4090, simulation latency는 A100 batch 1에서 측정한다.

# Method

1. **Rolling pipeline:** 재계획 $k$에서 noise level $t_0\ldots t_N$에 놓인 action chunk $\{X_i^k\}$를 유지한다. 첫 시점만 native $N$-step으로 초기화하고 이후에는 최종 $X_N^k$의 앞 $E$개 action을 실행하며 중간 chunk를 보존한다.
2. **Streaming alignment:** horizon이 $E$ step 전진하면 각 chunk의 앞 $E$개를 버리고 tail에 새 noise를 붙인다. 마지막 action에서 source noise 성분을 뺀 residual을 반복해 새 tail의 구조를 보존한다.
3. **One batched forward:** 정렬된 후보 $C_i$를 각 noise time과 최신 관측 $o_k$에 넣어 $V_i=v_\theta(C_i,t_i,o_k)$를 한 번의 batch로 계산한다. pretrained network나 weight는 바꾸지 않는다.
4. **Parallel reconstruction:** 각 후보의 denoised endpoint $D_i=C_i+r_iV_i$를 구하고, 미리 계산한 lower-triangular weight matrix로 모든 $X_i^k$를 한 번의 matrix product에서 복원한다. 최종 chunk는 실행하고 중간 chunk는 다음 관측에서 계속 refine한다.
5. **OneFlow+ engine:** CUDA graph, invariant precomputation, I/O optimization, operator fusion, kernel autotuning으로 병렬 schedule의 실제 end-to-end latency를 줄인다.

# 핵심 그림

![여러 noise level의 action chunk를 horizon에 맞춰 이동하고 한 번의 batched velocity 예측과 병렬 재구성으로 최종 실행 chunk를 만드는 OneFlow 구조](/papers/assets/vla/oneflow-parallel-one-pass-action-generation/architecture.svg)

> Figure 2와 §3.2–3.4를 바탕으로 재구성. 출처: [arXiv HTML Figure 2 및 Method](https://arxiv.org/html/2612.37079v1#S3). 캡션: 직렬 denoising을 재계획 시점에 걸친 대각선 rolling pipeline으로 바꾸는 OneFlow 추론 흐름.
>
> hockey 장면보다 **parallel within a pass, sequential across replanning steps**라는 핵심 변환을 보여주기 위해 구조 그림을 골랐다. 이전 중간 chunk는 실행으로 짧아진 horizon만큼 shift되고 같은 noise level의 tail로 확장된다. 최신 관측을 조건으로 모든 level의 velocity를 batch에서 한 번 계산한 뒤, 닫힌형식 reconstruction이 최종 action과 다음 주기에 넘길 중간 상태를 함께 만든다. 학습 단계는 없고 첫 reset에서만 native sequential initialization이 필요하다.

# Experiments / Results

## 주요 실험 결과

| 평가 설정 / 지표 (단위, ↑/↓)                   |       OneFlow 계열 |              비교 기준 |                차이 | 출처    |
| ---------------------------------------------- | -----------------: | ---------------------: | ------------------: | ------- |
| Fast-WAM RoboTwin 2.0 성공률 (%, ↑)            |   OneFlow **91.0** |    10-step Native 89.4 |              +1.6%p | Table 3 |
| Fast-WAM RoboTwin 2.0 성공률 (%, ↑)            |   OneFlow **91.0** |     1-step Native 40.8 |             +50.2%p | Table 3 |
| XR0 WidowX 평균 성공률 (%, ↑)                  |   OneFlow **78.6** | multi-step Native 60.8 |             +17.8%p | Table 2 |
| GR00T N1.7 action latency (A100, ms, ↓)        |  OneFlow+ **9.77** |          Native 111.73 | -101.96 ms (11.44×) | Table 4 |
| Fast-WAM action latency (A100, ms, ↓)          | OneFlow+ **16.62** |          Native 503.53 | -486.91 ms (30.30×) | Table 4 |
| 실제 hockey puck return rate (%, ↑)            |    OneFlow+ **66** |               Native 6 |             +60.0%p | Table 5 |
| 실제 moving-car tracking rate (%, ↑)           |    OneFlow+ **54** |              Native 12 |             +42.0%p | Table 5 |
| 실제 model inference latency (RTX 4090, ms, ↓) | OneFlow+ **11.97** |           Native 46.99 |   -35.02 ms (3.93×) | Table 5 |

Table 4 latency는 A100, batch 1, warm-up 뒤 CPU observation부터 decoded CPU action까지의 median이라 같은 표 안에서만 비교했다. 실제 Table 5는 RTX 4090과 방법당 task별 50 episode 조건이다. OneFlow+의 engine 최적화가 success에도 영향을 줄 수 있어 OneFlow와 OneFlow+를 구분했으며, 실제 hockey에서 순수 OneFlow는 34%, OneFlow+는 66%다.

# Limitations / Discussion

OneFlow는 $E<H$인 overlapping horizon이 필요하고 episode reset 때 한 번은 native sequential initialization을 수행한다. $H,E,N$을 고정하므로 쉬운 구간에서 계산을 줄이고 contact 구간에 budget을 몰아주는 적응성은 없다. WAM 평가는 official current-frame mode의 action denoising만 가속하며 online multi-step video latent까지 대각선 병렬화하지 못했다. engine은 A100·RTX 4090 같은 desktop/server GPU 기준이라 onboard power·memory 제약에서 같은 가속이 보장되지 않는다. 여러 chunk를 batch로 처리하므로 NFE는 1이어도 FLOPs와 메모리 traffic이 1-step native와 같다는 뜻은 아니다.

# 내가 이해한 핵심

OneFlow의 포인트는 denoising 의존성을 없애는 것이 아니라 **로봇이 다음 관측을 기다리는 시간축에 그 의존성을 옮기는 것**이다. 겹치는 action horizon 덕분에 미래 action은 실행 시점이 오기 전 여러 관측에 걸쳐 충분히 refine될 수 있고, 지금 당장 실행할 chunk만 매 주기 완성하면 된다.

# 다음에 연결해서 읽을 논문

- [Real-Time Execution of Action Chunking Flow Policies](https://arxiv.org/abs/2502.02747): 실행 중 비동기 action chunk를 잇는 RTC
- [Rolling-WAM](https://arxiv.org/abs/2609.30247): video와 action을 staggered noise window에서 함께 rolling하는 학습 기반 WAM
- [Fast-WAM](https://arxiv.org/abs/2603.16666): OneFlow가 평가한 대표적인 빠른 WAM backbone
- [$\Delta$ Flow Matching](https://arxiv.org/abs/2610.15794): 이전 관측·action 상태를 source로 재사용하는 flow foundation model
