---
title: "EM-WAM: Endogenous and Exogenous Memory for World Action Models"
date: 2026-11-30
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Zerui Gong et al."
paper: "https://arxiv.org/abs/2611.35690"
code: "https://github.com/PAWTeam-EAI/em-wam"
project: "https://pawteam-eai.github.io/em-wam/"
thumbnail: "/papers/assets/vla/em-wam-endogenous-exogenous-memory/architecture.svg"
---

# 한 줄 요약

EM-WAM은 목표 진행을 기록하는 내생 메모리와 예측 밖 사건을 포착하는 외생 메모리를 분리해, 긴 history를 무작정 보관하지 않고도 동적 장기 manipulation에서 기억을 갱신한다.

# 논문 정보

- 제목: Endogenous and Exogenous Memory for World Action Models
- 저자: Zerui Gong, Marina Barannikov, Zhonghua Wu et al.
- 발표: 확인 필요 (arXiv v1, 2026-11-26)
- 링크: [arXiv](https://arxiv.org/abs/2611.35690) · [HTML](https://arxiv.org/html/2611.35690)
- 코드/프로젝트: [GitHub](https://github.com/PAWTeam-EAI/em-wam) · [프로젝트 페이지](https://pawteam-eai.github.io/em-wam/) · [모델·데이터](https://huggingface.co/collections/zrgong/em-wam-6b07e421b14d1c8e0abc50db)
- 키워드: world action model, long-horizon memory, surprise, event bank, RMBench-Dynamic, dual-arm manipulation

# 핵심 아이디어

과거 프레임을 모두 남기면 비용이 선형 증가하고, 위치 기준으로 압축하면 중요한 순간을 버릴 수 있다. EM-WAM은 video expert의 gated layer가 내는 `state-refresh score`로 목표 진행에 중요한 프레임은 full token으로 남기고 나머지는 summary token으로 압축한다. 한편 사람이 물체를 옮기거나 잠깐 불이 켜지는 돌발 사건은 history에서 예측한 다음 latent와 실제 관측의 RMS 오차를 surprise로 계산해, 가장 크게 바뀐 공간 영역만 event bank에 기록한다. action expert는 이 bank를 직접 cross-attention하고 adaLN으로 조절된다.

# VLA 관점에서 중요한 이유

장기 VLA/WAM의 memory 문제를 단순한 context length 문제가 아니라 **무엇을 보존할지**와 **무엇을 반드시 행동에 반영할지**로 분리한다. LingBot-VA처럼 모든 과거 프레임을 가지고도 작은 transient cue를 놓칠 수 있는데, EM-WAM은 world prediction error를 별도 감독 없는 novelty signal로 재사용한다. RMBench-Dynamic에서 exogenous memory가 8개 task 모두를 개선한 결과는 동적 환경에서 memory update가 retention만큼 중요함을 보여준다.

# Robot / Embodied Setting

simulation은 기존 RMBench 9개 task와, 예상 밖 사건을 포함한 8개 dual-arm task의 RMBench-Dynamic을 사용한다. real-world는 head camera 1대와 wrist camera 2대를 단 AgileX Nero 두 팔에서 `Cover Blocks`와 `Restore Layout`을 평가하며 task당 300 demonstrations, 방법당 동일한 30 trials를 쓴다. backbone은 pretrained Kairos video expert에서 시작하는 WAM이며 action은 flow matching chunk로 생성한다.

# Method

1. **Endogenous score:** video expert GDN의 현재 hidden과 이전 state를 gate로 섞는 정도를 평균해 state-refresh score $\rho_i$를 만든다.
2. **Hybrid cache:** 최근 $R=4$ observations는 full token으로 유지한다. 오래된 관측은 $\rho_i\ge\tau_\rho$면 full $Z_i$, 아니면 $M=4$ summary tokens $G_i$로 저장한다.
3. **Surprise detection:** 이전 step의 video expert가 $K=4$ denoising steps로 예측한 $\hat z_t$와 실제 $z_t$의 RMS를 observation·2×2 token region 단위로 계산한다.
4. **Event bank:** surprise가 running quantile $q=0.9$를 넘은 관측의 top-$P$ regions를 위치·age·regional/total surprise metadata와 함께 bounded bank에 기록한다.
5. **Action modulation:** action token이 event bank와 null token을 cross-attention하고, zero-initialized projection이 action expert 각 block의 adaLN shift·scale·gate를 조절한다.
6. **Two-stage training:** Stage 1은 endogenous cache로 next-video와 action flow-matching loss를 학습하고, Stage 2는 gradient-free prediction으로 event writes를 고정한 뒤 event-conditioned action loss를 추가한다. inference도 같은 causal cache와 online write 규칙을 쓴다.

아래 그림은 논문 Figure 2를 그대로 복제하지 않고 구조와 수식 연결을 한국어로 재구성했다. 이 그림을 고른 이유는 두 memory가 같은 history를 다르게 처리하고 action expert에 들어가는 경로도 다르다는 점을 가장 직접적으로 설명하기 때문이다.

# 핵심 그림

![video expert의 state-refresh 점수로 장기 관측을 압축하고 예측 오차로 사건 영역을 event bank에 기록해 action expert를 조절하는 EM-WAM 구조](/papers/assets/vla/em-wam-endogenous-exogenous-memory/architecture.svg)

> 논문 내용을 바탕으로 재구성. 근거: [원 논문 Figure 2와 §3.1–3.3](https://arxiv.org/html/2611.35690#S2.F2). 캡션: video expert의 내부 gate는 목표 진행에 중요한 관측을 선택하고, predicted/observed latent 차이는 예상 밖 사건 영역을 골라 action expert에 직접 전달한다.
>
> 입력 관측·태스크 조건은 video expert와 action expert의 shared history가 된다. 내생 경로의 $\rho_i$는 full $Z_i$/summary $G_i$ 보존을 결정하고, 외생 경로의 $s_t=\mathrm{RMS}(\hat z_t-z_t)$는 event write와 top-region selection을 결정한다. 학습은 내생 memory를 먼저 안정화한 뒤 외생 bank를 추가하며, 추론에서는 두 결정을 매 step online으로 갱신한다. 모든 과거 프레임을 동일하게 읽거나 episode 위치로 압축하는 기존 방식과 달리, **goal-driven retention과 surprise-driven action modulation을 분리**한다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 성공률 (%, ↑)   |                  비교 기준 |       EM-WAM |    차이 | 출처    |
| -------------------------------- | -------------------------: | -----------: | ------: | ------- |
| RMBench-Dynamic 8-task 평균      |            LingBot-VA 44.6 |         58.8 | +14.2%p | Table 1 |
| Restore Layout (simulation)      |           w/o exogenous 54 |           81 | +27.0%p | Table 1 |
| Put Back Block Relocate          |           w/o exogenous 86 |           98 | +12.0%p | Table 1 |
| RMBench 9-task 평균              |             MemoryWAM 80.6 |         81.7 |  +1.1%p | Table 2 |
| Restore Layout (real, 30 trials) | w/o exogenous 22/30 (73.3) | 27/30 (90.0) | +16.7%p | Table 5 |

real `Cover Blocks`에서는 EM-WAM과 w/o exogenous가 모두 30/30으로, 예상 밖 사건보다 내생 memory가 핵심이다. `Restore Layout`에서는 사람이 episode 중 블록을 재배치하므로 exogenous bank가 22/30에서 27/30으로 올린다. Table 1의 full EM-WAM은 dynamic task 8개 모두에서 w/o exogenous 이상이며, 평균 visual token은 full-history 대비 38.8% 줄었다. 단, RMBench의 +1.1%p는 MemoryWAM과 학습 구현이 완전히 동일한 직접 ablation이 아니라 논문에 인용된 baseline 비교다.

# Limitations / Discussion

surprise는 실제 환경 변화와 video expert의 예측 불확실성을 혼동할 수 있다. $K=1$일 때 `Restore Layout`이 53%로 떨어진 ablation이 이 문제를 보여준다. running quantile, bank 크기, region granularity는 환경별 calibration에 민감하며, 장기 task가 여전히 단순한 tabletop dual-arm 조작에 집중되어 있다. real-world 평가는 두 task·각 30 trials이고, 별도 high-level planner와 결합했을 때의 latency·memory scaling은 더 확인해야 한다.

# 내가 이해한 핵심

기억해야 할 프레임과 반드시 행동에 영향을 줘야 할 사건은 같은 문제가 아니다. EM-WAM은 첫째를 gated video dynamics의 내부 변화량으로, 둘째를 prediction residual로 풀어 각각 cache와 action modulation에 연결한다. world model이 만든 예측 오차를 failure가 아니라 memory write 신호로 바꾼 점이 가장 인상적이다.

# 다음에 연결해서 읽을 논문

- [MemoryWAM](https://arxiv.org/abs/2606.20562): position-based history compression과 RMBench 기준선
- LingBot-VA / Causal World Modeling for Robot Control (RSS 2026): 긴 visual history를 쓰는 world-action baseline
- [Kairos](https://arxiv.org/abs/2606.16533): EM-WAM video expert 초기화의 기반 WAM
- [RMR-VLA](https://arxiv.org/abs/2611.30145): recurrent memory와 reasoning을 결합한 VLA
