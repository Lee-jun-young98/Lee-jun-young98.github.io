---
title: "InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning"
date: 2026-12-05
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li, et al."
paper: "https://arxiv.org/abs/2612.04415"
code: "https://github.com/InSync-robotics/InSync"
project: "https://InSync-robotics.github.io"
thumbnail: "/papers/assets/vla/insync-system1-system2-agentic-robotics-rl/architecture.svg"
---

# 한 줄 요약

InSync는 학습 전용 world-state verifier로 System 2 VLM 계획의 실행 전·후 모순을 turn 단위로 찾아 GRPO credit에 반영해 frozen VLA/WAM과 고수준 계획을 정렬한다.

# 논문 정보

- 제목: InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning
- 저자: Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li, Joseph E. Gonzalez, Adam Yala, David M. Chan, XuDong Wang, Trevor Darrell
- 발표: 확인 필요 (arXiv v1, 2026-12-01)
- 링크: [arXiv](https://arxiv.org/abs/2612.04415) · [HTML](https://arxiv.org/html/2612.04415)
- 코드/프로젝트: [프로젝트](https://InSync-robotics.github.io) · [코드](https://github.com/InSync-robotics/InSync) · [모델/데이터](https://huggingface.co/insync-robotics)
- 키워드: agentic robotics, System 1/System 2, VLM planner, VLA, WAM, GRPO, world-state verifier

# 핵심 아이디어

마지막 성공 여부만으로 학습하면 어느 계획 turn이 잘못됐는지 알 수 없다. InSync는 privileged world state를 읽는 verifier를 학습 rollout에만 붙여, 같은 plan 안에서 앞선 명령의 예상 효과를 무시하거나 다음 turn이 실제 실행 결과에 적응하지 못한 경우를 센다. rollout 보상은 성공 $S_i$에서 모순 수 $V_i$의 가중 합을 빼고, turn advantage는 그 모순을 발생시킨 turn에 집중해 배분한다. 성공 rollout도 잘못된 turn을 벌점화할 수 있다는 점이 episode-only GRPO와 다르다.

# VLA 관점에서 중요한 이유

VLA 자체를 다시 학습하지 않고 **언어 planner가 frozen VLA/WAM의 실제 행동 결과를 추적하도록** 만든다. 동일 planner가 $\pi_{0.5}$에서 Cosmos3-Nano-Policy로 추가 학습 없이 옮겨 가므로, agentic VLA stack의 병목이 저수준 action 품질뿐 아니라 planner–executor state alignment임을 보여 준다. privileged verifier는 배포 시 제거된다.

# Robot / Embodied Setting

System 1이 predefined symbolic skill인 EB-ALFRED/EB-Habitat와 learned policy인 RoboLab-120/LIBERO-PRO를 평가한다. RoboLab-120에서는 frozen $\pi_{0.5}$ VLA 또는 Cosmos3-Nano-Policy WAM을 실행기로 두고 vague instruction 120개를 task당 3회 평가한다. EB-ALFRED는 공식 validation 300 episode, 최대 30 command 또는 invalid command 10회 제한을 사용한다.

# Method

1. System 2 VLM이 관측 $o_t$와 history $h_t$에서 명령열 $y_t$를 만들고 고정된 System 1이 실행한다.
2. 학습 중 object location·gripper holding state로 plan 내부 예상 효과와 실제 실행 뒤 상태를 검사해 turn별 모순 $v_{i,t}$를 기록한다.
3. $R_i=S_i-\lambda\sum_t v_{i,t}$에 성공 floor $\phi$를 적용해 task completion 우선순위를 보존한다.
4. $w_{i,t}=v_{i,t}/V_i$로 벌점을 원인 turn에 배분하고 $A_{i,t}$로 clipped policy gradient를 갱신한다.
5. 배포 때 verifier와 privileged state를 제거하고 planner와 원래 frozen System 1만 실행한다.

아래 그림은 원 논문 Figure 2와 Algorithm 1을 함께 재구성했다. 핵심 기여가 실행 전·후 검증 신호가 rollout reward와 turn credit로 들어가는 학습 경로이므로 이 흐름을 골랐다.

# 핵심 그림

![System 2 계획을 System 1 VLA 또는 WAM이 실행하고 verifier가 모순을 turn-level RL 신호로 되돌리는 InSync 구조](/papers/assets/vla/insync-system1-system2-agentic-robotics-rl/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, Algorithm 1 및 §2](https://arxiv.org/html/2612.04415#S2). 캡션: System 2 planner의 명령을 frozen System 1이 실행하면 학습 전용 verifier가 예상 상태와 실제 상태의 모순을 찾아 episode reward와 turn advantage에 반영한다.
>
> 입력은 instruction·camera observation·history이고, 주요 모듈은 VLM planner, frozen skill/VLA/WAM, training-only verifier다. 출력은 명령과 robot action이다. 학습에서는 privileged state로 $v_{i,t}$를 계산하지만 추론에서는 새 관측과 실행 feedback만 사용한다. GRPO와 달리 모순을 만든 turn에 벌점을 귀속한다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (↑/↓)               | InSync | 비교 기준 |    차이 | 출처    |
| ----------------------------------------- | -----: | --------: | ------: | ------- |
| EB-ALFRED, Qwen3.5-4B SR (%) ↑            |   83.7 | GRPO 72.7 | +11.0%p | Table 1 |
| EB-ALFRED, planning inconsistency (%) ↓   |   2.18 | GRPO 7.65 | -5.47%p | Table 1 |
| RoboLab-120, $\pi_{0.5}$ planner SR (%) ↑ |   30.3 | GRPO 25.6 |  +4.7%p | Table 2 |
| RoboLab-120, Cosmos3 planner SR (%) ↑     |   40.8 | GRPO 34.2 |  +6.6%p | Table 2 |

EB-ALFRED 수치는 같은 Qwen3.5-4B SFT initialization·RL 설정과 300 episode를 사용한다. episode penalty만 넣으면 SR 75.7%, inconsistency 7.85%지만 turn credit까지 넣으면 83.7%와 2.18%가 된다. RoboLab도 같은 실행기 안에서 비교했으며 서로 다른 VLA와 WAM 수치는 같은 행에서 비교하지 않았다.

# Limitations / Discussion

verifier에는 simulator state나 실행 가능한 predicate처럼 신뢰할 training-time 상태가 필요하다. 저자도 자동 verifier와 real-world deployment를 향후 과제로 남긴다. RoboLab 절대 SR은 30.3%/40.8%로 아직 낮고, planner가 정렬돼도 System 1의 grasp·motion 실패는 해결하지 못한다.

# 내가 이해한 핵심

성공 rollout 전체를 강화하지 않고, 성공했더라도 세계 상태를 잘못 이해한 turn을 억제한다. 이 attribution이 planner가 executor의 상태 전이를 기억하게 하고 다른 저수준 policy로 바꿔도 남는 planning 능력을 만든다.

# 다음에 연결해서 읽을 논문

- [SimpleVLA-RL](https://arxiv.org/abs/2505.19749): VLA post-training의 outcome reward 비교
- [$\pi_{0.5}$](https://arxiv.org/abs/2504.16054): RoboLab의 frozen System 1
- [SIP](https://arxiv.org/abs/2612.06153): imagined future와 실제 action 정렬
- [Atomic-WAM 검색](https://arxiv.org/search/?query=Atomic-WAM&searchtype=all): RoboLab agentic WAM 비교선
