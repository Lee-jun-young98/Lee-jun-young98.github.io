---
title: "Hy-Embodied-Apexio-1.0: Always-On PerAction with On-Demand Cognition"
date: 2026-12-10
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang, Zeyu Huang, Yuchun Guo, Haitao Lin, Minghui Wang, Yubo Dong, Kaixuan Wang, Xingyu Zhou, Mingming Yu, Lingzhu Xiang, Ling Chen, Yajuan Zhu, Yueyu Long, Yuchen Si, Zisheng Lu, He Zhang, Zhengyou Zhang"
paper: "https://arxiv.org/abs/2612.13810"
code: "https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0"
project: "https://tairos.tencent.com/openSourceModels/hy-embodied-apexio-1.0"
thumbnail: "/papers/assets/vla/hy-embodied-apexio-always-on-peraction/architecture.png"
---

# 한 줄 요약

Hy-Embodied-Apexio-1.0은 goal을 control loop 밖에서 cache하고, 행동 결과를 예측하는 항상 켜진 PerAction이 이상·완료 때만 cognition을 깨워 실제 연속 운용 성공률 95%를 유지하면서 System 2 입력 token을 74% 줄인다.

# 논문 정보

- 제목: Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations
- 저자: Weijie Zhou 외 20인
- 발표: 확인 필요 (arXiv v1, 2026-12-08; 2026-12-10 신규 목록에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.13810) · [HTML](https://arxiv.org/html/2612.13810)
- 코드/프로젝트: [GitHub](https://github.com/Tencent-Hunyuan/Hy-Embodied-Apexio-1.0) · [Project](https://tairos.tencent.com/openSourceModels/hy-embodied-apexio-1.0)
- 키워드: continuous autonomy, stratified embodied agent, world-action model, event trigger, Mixture-of-Transformers

# 핵심 아이디어

로봇이 계속 켜져 있을 때 semantic goal은 느리게 바뀌지만 접촉과 장면은 매 순간 변한다. Apexio는 이를 **on-demand cognition**, **15 Hz 이상 PerAction**, **100 Hz 이상 execution/reflex**의 세 시간 척도로 분리한다. Cognition-Sys1은 instruction과 시작 장면을 cached goal token으로 만들고, PerAction은 현재 관측에서 action chunk와 progress를 예측하는 동시에 이미 정한 action의 물리적 결과를 goal과 독립적으로 예측한다. 실제 결과와의 오차나 subgoal 완료가 생길 때만 Cognition-Sys2를 호출한다.

# VLA 관점에서 중요한 이유

기존 VLA는 매 chunk마다 큰 VLM으로 같은 goal을 다시 읽거나, 실행 결과가 목표대로 되었는지 외부 critic에 맡기는 경우가 많다. Apexio는 느린 semantic grounding을 control loop 밖으로 옮기고, policy와 dynamics model이 시각 encoder와 KV cache를 공유하도록 만든다. 특히 world prediction을 목표 달성 장면 생성이 아니라 **committed action이 실제로 만들 결과**로 정의하고 goal token을 차단한다. 이 설계는 행동 생성, 결과 검증, cognition 호출 시점을 하나의 배포 가능한 loop로 연결한다.

# Robot / Embodied Setting

실제 평가는 dual 7-DoF arm, mobile base, head/dual-wrist RGB camera를 갖춘 AgiBot G2의 tea-room에서 수행한다. 표준 연속 운용은 4개 round를 한 trial로 묶어 20회 평가하고, 30분 동안 12 round를 반복하는 reset-free run도 3회 수행한다. 별도로 real manipulation/navigation skill을 각 40회(주간 20, 야간 20) 평가한다. simulation은 RoboTwin 2.0의 50개 bimanual task에서 Clean-to-Clean(C2C)과 Clean-to-Random(C2R)을 측정한다.

# Method

1. **Top-down cached delegation:** Router가 단일 skill은 Cognition-Sys1로, 복잡한 task와 runtime event는 Cognition-Sys2로 보낸다. Sys1은 세 camera view와 subgoal을 32개 register 기반 goal token $G_t$로 압축해 control step 사이에 재사용한다.
2. **Goal-blind perception:** frozen DINOv3 feature와 proprioception을 shared perceptual state $O_t$로 만든다. semantic goal을 이 branch에 넣지 않아 perception을 여러 역할이 공유한다.
3. **Goal-conditioned action:** Action Expert는 $O_t$, $G_t$, deterministic intent query $Q$로 noisy action token을 denoise해 action chunk를 만들고 progress $\hat{\rho}_t$를 예측한다.
4. **Goal-isolated prediction:** Prediction Expert는 clean committed action $A_t$와 current state만 받아 future observation/state $\hat{O}_{t+H}$를 예측한다. block attention으로 $G_t$와 goal-conditioned action hidden state를 보지 못하게 해 standby에서도 의미 있는 dynamics를 유지한다.
5. **Non-blocking escalation:** action을 먼저 dispatch한 뒤 prediction을 KV cache로 계산한다. realized outcome과의 discrepancy 또는 높은 progress가 Event Context가 되어 cognition을 깨우므로 verification이 actuation latency를 막지 않는다.

아래 Figure 3을 고른 이유는 세 층짜리 개념도보다 **실제 1.0 구현에서 goal token, 세 expert, action/prediction token이 어떤 경로로 연결되고 어디서 goal이 차단되는지**를 직접 보여 주기 때문이다.

# 핵심 그림

![Cognition-Sys2와 Sys1이 cached goal token을 만들고 Perception, Action, Prediction Expert가 action chunk와 goal-isolated future를 생성해 event를 다시 cognition으로 올리는 Hy-Embodied-Apexio-1.0 구조](/papers/assets/vla/hy-embodied-apexio-always-on-peraction/architecture.png)

> 원 논문 Figure 3 원본. 출처: [arXiv HTML Figure 3, §3.3](https://arxiv.org/html/2612.13810#S3.F3), 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 캡션: 위쪽 cognition은 subgoal을 현재 장면에 grounding해 $G_t$로 cache하고, 아래쪽 causal-role MoT는 goal-blind perception, goal-conditioned action, goal-isolated prediction을 하나의 backbone에서 분리한다.
>
> 입력 $O_t$는 multi-view DINOv3 feature와 proprioception이고, $G_t$는 instruction과 subgoal의 scene-grounded 의미다. Action Expert는 intent query와 noisy action에서 $\hat{a}_{t:t+H}$와 progress를 만들며, Prediction Expert는 **실행하기로 한 clean action** $A_t$에서 $\hat{O}_{t+H}$를 생성한다. realized $O_{t+H}$와의 차이는 Trigger Router를 통해 위로 올라간다. 기존 goal-conditioned WAM과 달리 prediction branch가 goal을 볼 수 없어 성공 장면을 상상하는 shortcut과 goal-free standby의 정의 불가능 문제를 줄인다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                   | Apexio |                 비교 기준 |    차이 | 출처     |
| --------------------------------------------------- | -----: | ------------------------: | ------: | -------- |
| Tea-room 4-round trial 성공률 (%, ↑), 각 20회       |   95.0 |   Fixed-period agent 95.0 |   0.0%p | Table 3  |
| 위 설정 Cognition-Sys2 입력 token/min (↓)           | 18,294 | Fixed-period agent 71,585 |  -74.4% | Table 3  |
| RoboTwin 2.0 C2R 성공률 (%, ↑), m + generative Sys2 |   71.3 |               UniWAM 67.6 |  +3.7%p | Table 6  |
| RoboTwin 2.0 C2C/C2R 평균 성공률 (%, ↑)             |   79.4 |               UniWAM 71.4 |  +8.0%p | Table 6  |
| 실제 manipulation 3-task 평균 (%, ↑), task당 40회   |   83.3 |          $\pi_{0.5}$ 66.7 | +16.6%p | Figure 8 |
| 4-step action latency (ms, ↓), RTX 5090 D v2        |   17.5 |          $\pi_{0.5}$ 44.0 |  -60.2% | Table 4  |

연속 운용의 95%는 polling baseline과 같지만 호출률과 token 비용을 줄인 결과다. RoboTwin의 generative Sys2는 episode 시작 때 distractor를 제거한 view를 한 번 만들고 cache하므로 control-loop latency는 늘지 않지만, 동일 m core 단독 C2R 57.8%에서 71.3%로 +13.5%p 오른다. 실제 manipulation 평균은 `Put cup right` 95%, `Wipe stain` 100%, `Tidy box` 55%다. 반면 standalone navigation 평균은 42.5%로 $\pi_{0.5}$의 60.0%보다 낮다.

# Limitations / Discussion

논문이 제안한 native execution tier와 Reflex Trigger는 아직 구현되지 않았고 외부 low-level controller를 쓴다. Cognition-Sys2는 joint training하지 않은 frozen model이며 주로 language subgoal만 전달하므로 공간적 모호성이 남는다. Tea-room은 한 장소와 제한된 event pattern에 집중되어 있다. 실제 navigation은 엄격한 terminal tolerance에서 약하고, benign wiping contact가 prediction error를 일으켜 불필요한 wake-up을 만드는 문제도 보고한다. generative Sys2의 C2R 향상은 특정 image-editing model과 episode-start intervention에 의존하므로 더 일반적인 검증이 필요하다.

# 내가 이해한 핵심

Apexio의 핵심은 System 2를 빠르게 만드는 것이 아니라 **언제 느린 의미 추론이 필요한지 sensorimotor model 자체가 판정하게 한 것**이다. action branch와 dynamics branch가 같은 perception을 공유하되 goal의 영향 범위를 attention mask로 제한했기 때문에, policy는 goal을 따르고 world model은 실제 물리를 검증하는 역할 분담이 가능해진다.

# 다음에 연결해서 읽을 논문

- [LaWAM](https://arxiv.org/abs/2606.15768): compact latent prediction을 쓰는 직접 비교 WAM
- [WAVE-0](https://arxiv.org/abs/2610.18568): VLA와 lightweight latent future prediction의 결합
- [RynnBrain](https://arxiv.org/search/?query=RynnBrain&searchtype=all): cognition과 motor control을 나눈 dual-system 계열
- [StateWAM](https://arxiv.org/abs/2612.11841): prediction보다 persistent world state에 초점을 둔 WAM
