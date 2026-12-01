---
title: "RS-JEPA: Recursive Self-Models for Efficient Long-Horizon Planning"
date: 2026-12-01
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Zhenhua Li, Shuaihang Yuan, Yi Fang"
paper: "https://arxiv.org/abs/2611.39342"
code: ""
project: ""
thumbnail: "/papers/assets/vla/rs-jepa-recursive-self-models-for-long-horizon-planning/architecture.svg"
---

# 한 줄 요약

RS-JEPA는 상위 world model이 이상적인 미래를 예측하게 하지 않고, 하위 planner가 주어진 subgoal을 실제로 추구했을 때 어디에 도착하는지를 self-model로 학습해 도달 가능한 stepping stone만 재귀적으로 고른다.

# 논문 정보

- 제목: Recursive Self-Models for Efficient and Long-Horizon JEPA Planning
- 저자: Zhewen He, Junyi Hu, Jiazhao Liang, Haomian Huang, Zhenhua Li, Shuaihang Yuan, Yi Fang (New York University)
- 발표: 확인 필요 (arXiv v1, 2026-11-29)
- 링크: [arXiv](https://arxiv.org/abs/2611.39342) · [HTML](https://arxiv.org/html/2611.39342)
- 코드/프로젝트: 공개 확인 필요
- 키워드: latent world model, JEPA, hierarchical planning, self-model, subgoal search, grounded self-improvement

# 핵심 아이디어

latent world model의 먼 목표까지의 distance는 완벽한 predictor에서도 control distance와 어긋날 수 있다. 기존 hierarchy가 상위 world model로 미래 state를 제안하면 하위 planner가 닿지 못하는 subgoal이 선택된다. RS-JEPA의 상위 모델 $P_\theta(z,g,k)$는 세계가 아니라 level-$k-1$ planner가 $g$를 추구한 뒤 실제로 도착한 latent의 조건부 median을 예측한다. 각 level은 저차원 subgoal code를 learned prior에서 뽑아 CEM으로 평가하고, level 0만 frozen JEPA predictor로 action chunk를 탐색한다. 자기개선은 상상 결과가 아닌 executed landing과 hindsight relabel로 self-model을 반복 보정한다.

# VLA 관점에서 중요한 이유

직접적인 VLA policy는 아니지만 language goal을 pixel-level closed-loop action으로 바꾸는 embodied foundation model 계열에서 중요한 설계 대안을 제시한다. 더 큰 action expert를 학습하기보다 frozen visual world model 위에 “내 planner가 실제로 할 수 있는 범위”를 학습하면 LIBERO-Long이 flat V-JEPA 2-AC 11.6%에서 50.7%로 오른다. 특히 upper-level world model control은 27.4%에 그쳐, 장기 계획에서 predictive accuracy와 controllable reachability가 다른 대상임을 보여준다.

# Robot / Embodied Setting

simulation은 Franka arm의 LIBERO 네 suite와 RoboCasa standard task를 language-conditioned 및 image-goal protocol로 평가한다. 각 suite는 self-improvement 5 round, round당 약 2,000 episode의 disjoint pool을 쓰며 3 seed 평균을 보고한다. 실제 로봇은 external/wrist camera를 단 B601-RS arm이고 image goal로 6개 task를 수행한다. 공통 V-JEPA 2-AC world model을 180 teleoperation demonstration에 맞춘 뒤 각 method가 360 robot episode를 self-improvement 또는 Dyna에 쓴다.

# Method

1. **Stage 1 backbone:** visual encoder $E$와 action-conditioned JEPA predictor $P_0$를 demonstration으로 학습한다. V-JEPA 2-AC에서는 $E$를 사용하고 benchmark action distribution에 맞춰 $P_0$를 학습한다.
2. **Self-model:** $P_\theta(z,g,k)$가 level-$k-1$ planner가 subgoal $g$를 추구해 도달하거나 budget을 소진한 실제 landing $z^{reach}$의 조건부 median을 예측한다. level embedding을 써 모든 상위 level이 파라미터를 공유한다.
3. **Recursive CEM:** learned prior가 low-dimensional subgoal code 후보를 만들고 self-model이 예상 landing의 goal distance로 채점한다. 선택한 첫 subgoal을 하위 level이 도달/실패할 때까지 유지한다.
4. **Level 0 action search:** frozen $P_0(z_t,a_t)$로 action chunk를 CEM 탐색하고 폐루프로 실행한다.
5. **Grounded self-improvement:** 실행된 pursuit만 $(z,g,k,z^{reach})$ label로 저장하고 실패 landing을 hindsight goal로도 재사용한다. imagined outcome은 search가 좋아 보이는 오류를 고르는 selection bias를 다시 label에 넣으므로 사용하지 않는다.

아래 도식은 원 논문 Figure 2의 학습·추론·자기개선 세 흐름을 한 장에서 분리해 보여주기 위해 골랐다. 원본은 arXiv perpetual license라 그대로 복제하지 않고, 논문 Figure 2와 §3.1–3.4에 확인된 요소만 재구성했다.

# 핵심 그림

![관측과 목표를 latent로 인코딩하고 self-model이 도달 가능한 subgoal을 고른 뒤 frozen JEPA가 action을 탐색하며 실제 landing으로 자기개선하는 RS-JEPA 구조](/papers/assets/vla/rs-jepa-recursive-self-models-for-long-horizon-planning/architecture.svg)

> 논문 Figure 2와 §3.1–3.4를 바탕으로 재구성. 출처: [arXiv HTML Figure 2](https://arxiv.org/html/2611.39342#S3.F2). 캡션: 상위 level은 저차원 subgoal code를 self-model로 채점하고, level 0은 frozen world model로 action chunk를 찾으며, 실행 뒤 관측한 landing만 self-model 학습 label로 되돌린다.
>
> 입력은 현재 image observation과 language 또는 image goal이고 encoder가 $z_t,z_g$를 만든다. 추론 시 상위 CEM은 “이 subgoal 뒤 세계”가 아니라 “하위 planner가 실제 도착할 곳”을 $P_\theta$로 예측한다. level 0의 $P_0$가 action을 생성·평가하고 robot이 실행한 landing을 수집한다. 학습 시 $E,P_0$는 Stage 1 뒤 고정되고 self-model/prior만 executed outcome과 hindsight로 갱신되는 점이 world-model hierarchy와 핵심적으로 다르다.

# Experiments / Results

## 주요 실험 결과

| 동일 V-JEPA 2-AC backbone·interaction budget / 성공률 (%, ↑) |                    비교 기준 |     RS-JEPA |    차이 | 출처    |
| ------------------------------------------------------------ | ---------------------------: | ----------: | ------: | ------- |
| language-goal LIBERO-Long, 3 seed 평균                       |                Metro-WM 37.2 |        50.7 | +13.5%p | Table 1 |
| language-goal LIBERO-Long, upper-level design ablation       | world-model upper level 27.4 |        50.7 | +23.3%p | Table 3 |
| image-goal LIBERO-Long, 3 seed 평균                          |                Metro-WM 36.5 |        51.9 | +15.4%p | Table 1 |
| 실제 blocked-drawer, 20 trials                               |          Metro-WM 7/20 (35%) | 12/20 (60%) | +25.0%p | Table 4 |
| 실제 peg insertion 적응, 20 trials                           |          Metro-WM 3/20 (15%) | 11/20 (55%) | +40.0%p | Table 4 |

RS-JEPA는 language-goal 5개 suite 중 4개에서 최고이며, 짧은 decomposition만 필요한 LIBERO-Object에서는 Metro-WM 63.4%보다 1.1%p 낮은 62.3%다. planning radius는 self-improvement 중 27 step에서 179 step으로 늘고, 동일 성공률에서 flat V-JEPA 2-AC보다 decision당 model evaluation이 약 44배 적다. 다만 suite당 자기개선 계산은 약 200 GPU-hour이고 약 10,000 interaction episode를 사용한다. 실제 6 task 합계는 round 0의 26/120에서 64/120으로 증가한다.

# Limitations / Discussion

이론은 deterministic dynamics, perfect world model, exact search를 가정하지만 실제 시스템은 모두 위반한다. self-model이 landing의 median 하나만 예측해 multimodal failure·uncertainty를 직접 표현하지 못한다. suite당 약 10,000 episode와 200 GPU-hour는 data/compute 효율 부담이 크며, language goal도 곧바로 semantic planning하는 대신 candidate final latent로 매핑된다. 실제 로봇은 image goal과 6개 task, task당 20 trial로 제한되고, baseline도 논문 protocol에서 재구현되어 기존 출판 수치와 직접 비교한 것은 아니다.

# 내가 이해한 핵심

장기 계획의 상위 모델은 “세상이 어디로 갈까”보다 “현재 내 하위 controller가 이 목표를 쫓으면 어디까지 갈까”를 예측해야 한다. 실행된 실패 지점은 단순한 negative sample이 아니라 planner의 능력 경계를 보정하는 가장 직접적인 supervision이다.

# 다음에 연결해서 읽을 논문

- [V-JEPA 2](https://arxiv.org/abs/2506.09985): RS-JEPA의 주 visual encoder·action-conditioned world-model backbone
- [Hierarchical Planning with Latent World Models](https://arxiv.org/abs/2604.03208): 상위 world model을 쓰는 HWM 비교 기준
- [Metro-WM](https://arxiv.org/abs/2609.31868): 실제 경험 graph에서 realizable subgoal을 retrieval하는 강한 baseline
- [RISE](https://arxiv.org/abs/2602.11075): compositional world model로 robot policy를 자기개선하는 관련 접근
