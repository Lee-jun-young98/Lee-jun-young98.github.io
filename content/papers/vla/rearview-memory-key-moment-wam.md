---
title: "REARVIEW: Memory-Augmented WAM with Key-Moment Lookahead"
date: 2026-12-22
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Xinyuan Lv, Zhen Zhao, Bowei Zhang, Shuanghao Bai, Xinhua Wang, Shufang Zhang, Jian Tang, Lei Sun, Zhengping Che"
paper: "https://arxiv.org/abs/2612.35153"
code: ""
project: "https://theia0001.github.io/rearview/"
thumbnail: "/papers/assets/vla/rearview-memory-key-moment-wam/architecture.svg"
---

# 한 줄 요약

REARVIEW는 긴 episode의 과거를 선택적으로 쓰는 고정 크기 slot memory로 압축하고, 예측 미래에서는 action에 필요한 한 순간만 골라 비동기 policy에 전달하는 humanoid whole-body WAM이다.

# 논문 정보

- 제목: REARVIEW: A Memory-Augmented World-Action Model with Key-Moment Lookahead for Humanoid Whole-Body Manipulation
- 저자: Xinyuan Lv, Zhen Zhao, Bowei Zhang, Shuanghao Bai, Xinhua Wang, Shufang Zhang, Jian Tang, Lei Sun, Zhengping Che
- 발표: 확인 필요 (arXiv v1, 2026-12-21)
- 링크: [arXiv](https://arxiv.org/abs/2612.35153) · [HTML](https://arxiv.org/html/2612.35153v1)
- 코드/프로젝트: 코드 공개 확인 필요 · [프로젝트 페이지](https://theia0001.github.io/rearview/)
- 키워드: world-action model, streaming memory, key-moment selection, humanoid manipulation, asynchronous control

# 핵심 아이디어

head camera를 돌리면 초기 cue가 사라지고, 긴 작업에서는 비슷한 장면이 여러 stage에 반복된다. REARVIEW는 매 observation chunk를 적은 token으로 압축한 뒤 slot별 routing과 gate로 “어디에 쓸지”와 “쓸지 말지”를 학습한다. 동시에 world model이 예측한 미래 latent 전부를 policy에 주지 않고, 현재·이웃 frame과의 변화량을 점수화해 한 frame만 고른다. 두 선택은 별도 relevance label 없이 action loss로 배운다.

# VLA 관점에서 중요한 이유

기존 memory VLA는 저장 규칙이 수작업이거나 episode가 길수록 context가 커지고, WAM은 예측 미래를 모두 전달해 control loop를 막기 쉽다. REARVIEW는 **과거와 미래를 모두 선택 문제로 바꿔 fixed context budget을 유지**한다. 다섯 실제 humanoid task에서 MemoryVLA의 57.8%보다 82.1% Stage-Completion Score를 기록하고, 비동기화로 blocking latency를 1051.7 ms에서 369.8 ms로 줄였다.

# Robot / Embodied Setting

실제 humanoid가 torso, 두 팔, 손을 함께 쓰는 다섯 task를 평가한다. Pour Coffee와 Place Switch는 초기에 사람이 가리킨 target이 시야 밖으로 사라지는 early-cue task다. Cook Rice, Collect Switches, Retrieve Switches in Order는 비슷한 관측이 다른 stage에서 반복된다. 모든 방법은 같은 demonstration으로 fine-tuning하고, task당 동일 초기 배치에서 12번 실제 rollout한다.

# Method

1. **Streaming slot memory:** 최근 observation chunk $C_t$를 learnable query로 압축하고, token-to-slot routing으로 새 내용이 갈 slot을 정한다.
2. **Selective write:** routed mass와 learned gate를 곱한 $g_{t,n}$으로 slot을 갱신한다. 내용이 배정돼도 gate가 닫히면 초기 cue가 그대로 남는다. fill regularizer는 빈 slot을 먼저 쓰게 한다.
3. **Fixed-size readout:** learnable query가 slot에서 고정 개수 history token $H_t$를 읽으므로 episode 길이와 무관하게 policy context가 일정하다.
4. **Key-moment lookahead:** Cosmos-Predict2-2B-Video2World가 $F$개 미래 latent frame을 예측한다. scorer는 현재로부터의 진행, 국소 변화, 선형 외삽에서 벗어난 motion change를 보고 contact·release 같은 한 순간을 고른다.
5. **Label-free end-to-end learning:** straight-through Gumbel 선택으로 forward에는 한 frame만 전달하면서 action loss의 gradient는 scorer까지 보낸다. world model은 모든 미래 frame objective도 유지한다.
6. **비동기 추론:** slow loop는 미래 예측·선택 결과를 buffer에 쓰고, fast loop는 최신 관측·memory·buffer latent로 flow-matching action chunk를 생성한다. memory는 fast loop에 있어 과거 context가 낡지 않는다.

# 핵심 그림

![느린 world-model loop가 미래 key moment를 고르고 빠른 memory-policy loop가 선택적 slot memory와 함께 action chunk를 만드는 REARVIEW 구조](/papers/assets/vla/rearview-memory-key-moment-wam/architecture.svg)

> Figure 2와 §3.2–3.5를 바탕으로 재구성. 출처: [arXiv HTML Figure 2 및 Method](https://arxiv.org/html/2612.35153v1#S3). 캡션: 과거의 선택적 slot memory, 미래의 key-moment selector, 비동기 flow-action policy를 결합한 REARVIEW 전체 구조.
>
> 실험 장면보다 **과거 선택과 미래 선택이 서로 다른 주기의 loop에서 policy context로 합쳐지는 방식**이 핵심 기여라서 architecture figure를 골랐다. 입력 head RGB·state·language 중 최근 frame은 slow world model과 fast memory 양쪽으로 간다. slow loop는 여러 미래 중 한 latent만 buffer에 쓰고, fast loop는 gated slots에서 읽은 history token과 최신 key latent를 DiT action head에 결합한다. 학습에서는 Gumbel straight-through와 action loss로 selector·memory를 함께 학습하고, 추론에서는 slow loop 결과가 늦어도 fast policy가 멈추지 않는다.

# Experiments / Results

## 주요 실험 결과

| 평가 설정 / 지표 (단위, ↑/↓)                      |    REARVIEW |      비교 기준 |               차이 | 출처    |
| ------------------------------------------------- | ----------: | -------------: | -----------------: | ------- |
| 실제 5-task 전체 SCS (%, ↑)                       |        82.1 | MemoryVLA 57.8 |            +24.3%p | Table 1 |
| early-cue 2-task 평균 SCS (%, ↑)                  |        83.8 |  $\Psi_0$ 58.7 |            +25.1%p | Table 1 |
| aliased-stage 3-task 평균 SCS (%, ↑)              |        81.0 | MemoryVLA 57.8 |            +23.2%p | Table 1 |
| Cook Rice SCS, full vs memory 제거 (%, ↑)         |        82.5 |           26.7 |            +55.8%p | Table 2 |
| Cook Rice SCS, learned key vs final latent (%, ↑) |        82.5 |           63.3 |            +19.2%p | Table 2 |
| RTX 5090 blocking replanning latency (ms, ↓)      | 369.8 async |    1051.7 sync | -681.9 ms (-64.8%) | Table 3 |

SCS는 정해진 stage마다 틀리거나 미수행이면 0, 올바른 결정 뒤 execution failure면 0.5, 성공이면 1을 주고 평균낸다. Table 1의 각 방법은 task당 12회 실제 rollout이며, 같은 demonstration과 초기 layout을 쓴다. Table 3은 같은 trained model을 단일 RTX 5090에서 offline replay한 scheduling 비교라 실로봇 SCS와 같은 행에서 인과 비교하지 않았다. asynchronous 실행은 mean latent age가 1.05초에서 1.89초로 늘어난다.

# Limitations / Discussion

전체 SCS는 다섯 task × 12 rollout으로 표본이 작고 humanoid 한 platform에 한정된다. SCS는 올바른 초기 동작에 부분 점수를 주므로 end-to-end 성공률보다 관대할 수 있다. selector가 motion turning point를 선호하는 수식은 정적인 결정 순간이나 world-model 예측 오류에 취약할 수 있다. 비동기화는 blocking latency를 줄이지만 action-policy latency 자체는 100.1 ms에서 352.9 ms로 늘고, key latent가 최대 2.25초 오래될 수 있다.

# 내가 이해한 핵심

긴 로봇 작업에서 필요한 context는 전체 과거와 전체 미래가 아니라, **지금의 선택을 바꾸는 몇 개의 과거 사건과 다음 stage를 규정하는 한 미래 순간**이다. REARVIEW는 이 선택을 action supervision에 맡겨 memory와 world model을 고정 예산 안에 넣었다.

# 다음에 연결해서 읽을 논문

- [MemoryVLA](https://arxiv.org/search/?query=MemoryVLA&searchtype=title): feature-similarity 기반 memory consolidation 비교
- [Fast-WAM](https://arxiv.org/abs/2603.16666): test-time world model을 제거한 효율 중심 비교
- [GR00T N1](https://arxiv.org/search/?query=GR00T+N1&searchtype=title): REARVIEW action head와 humanoid foundation policy의 기반
- [LingBot-VA](https://arxiv.org/search/?query=LingBot-VA&searchtype=title): prediction과 execution을 겹치는 비동기 WAM 계열
