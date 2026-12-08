---
title: "RoboMOPD: Interaction-Efficient Multi-Teacher On-Policy Distillation for Flow-Based Vision-Language-Action Models"
date: 2026-12-08
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Xinyu Zhou, Jie Peng, Yifan Li, Bo Yan, Song Wang, Yu Kong, Xiaobo Tan, Tianlong Chen"
paper: "https://arxiv.org/abs/2612.09185"
code: ""
project: "https://zh-xinyu.github.io/robomopd-page/"
thumbnail: "/papers/assets/vla/robomopd-multi-teacher-on-policy-distillation/architecture.svg"
---

# 한 줄 요약

RoboMOPD는 student가 방문한 상태에서 여러 frozen specialist의 flow velocity를 analytic-KL로 증류하고 rollout 재사용·격차 기반 할당을 결합해, 같은 trajectory budget에서 standard MOPD 대비 RoboTwin 학습구간 성공률을 +15.80%p 높이고 최대 teacher gap을 40.4% 줄인다.

# 논문 정보

- 제목: RoboMOPD: Interaction-Efficient Multi-Teacher On-Policy Distillation for Flow-Based Vision-Language-Action Models
- 저자: Xinyu Zhou, Jie Peng, Yifan Li, Bo Yan, Song Wang, Yu Kong, Xiaobo Tan, Tianlong Chen
- 발표: 확인 필요 (arXiv v1, 2026-12-05; 2026-12-08 신규 목록에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.09185) · [HTML](https://arxiv.org/html/2612.09185)
- 코드/프로젝트: [프로젝트](https://zh-xinyu.github.io/robomopd-page/) · 코드 공개 여부는 확인 필요
- 키워드: multi-teacher distillation, on-policy distillation, flow VLA, specialist consolidation, rollout allocation, rollout reuse

# 핵심 아이디어

task별 post-training으로 생긴 여러 specialist checkpoint를 하나의 shared VLA로 합칠 때, offline teacher trajectory만 따라 하면 student가 실제로 방문하는 상태와 supervision이 어긋난다. RoboMOPD는 student rollout 중 얻은 observation과 conditional-flow state를 해당 task specialist로 route하고, student/teacher velocity가 정의하는 Gaussian transition 사이 analytic KL을 MSE 형태로 최소화한다. 여기에 같은 observation에서 flow noise와 teacher target을 새로 뽑아 여러 번 업데이트하는 **rollout reuse**와, specialist 대비 상대 success gap이 큰 group에 rollout·query를 더 주는 **adaptive allocation**을 결합한다.

# VLA 관점에서 중요한 이유

VLA post-training은 task별 SFT·RL specialist를 만들기 쉽지만, 여러 checkpoint를 배포하거나 단순 weight merge하면 capability interference와 state-distribution mismatch가 생긴다. RoboMOPD는 flow-based action expert의 velocity를 직접 비교해 별도 value model 없이 specialist를 합치고, 실제 robot interaction이 비싼 상황에서 trajectory 하나로 더 많은 conditional-flow supervision을 만든다. 평균 성능뿐 아니라 가장 뒤처진 specialist gap을 명시적으로 줄인다는 점도 generalist policy 운영에 중요하다.

# Robot / Embodied Setting

RoboTwin 2.0에서는 `Open laptop`, `Handover mic`, `Dump bin`, `Stack two bowls` 네 양팔 task 각각의 $\pi_{0.5}$ SFT specialist를 하나의 $\pi_{0.5}$ student로 합친다. 매 round 32 trajectory, task당 100 evaluation episode를 사용한다. LIBERO에서는 Spatial·Object·Goal·Long suite별 PPO-trained GR00T N1.5 specialist 네 개를 하나의 GR00T N1.5 student로 합쳐 40 task를 다루며, round당 64 trajectory를 수집한다.

# Method

1. **Closed-loop student collection:** condition $o_t$는 image·proprioception·language instruction을 포함한다. student velocity field $v_\theta$가 Gaussian noise에서 action chunk $x_0$까지 ODE를 적분하고 action prefix를 실행해 다음 observation을 만든다.
2. **Task-routed supervision:** query $(o_t,x_\tau,\tau,i)$는 group $i$의 frozen specialist $\pi_{\phi_i}$로 전달된다. student와 teacher가 같은 flow state·time·condition에서 velocity를 예측한다.
3. **Analytic KL:** 같은 covariance를 갖는 auxiliary Gaussian transition을 두 velocity로 정의하면 공통 항이 소거되어 $D_{KL}\propto\|v_\theta-v_{\phi_i}\|_2^2$가 된다. action element 수로 정규화한 weighted MSE가 실제 distillation loss다.
4. **Gap-guided allocation:** specialist reference success $S_i^T$와 최근 student success의 상대 gap을 계산해 큰 gap을 가진 group에 다음 round의 rollout quota와 batch query share를 함께 늘린다. 총 trajectory·query budget은 고정한다.
5. **Rollout reuse:** 한 round의 observation pool을 $R=2$ update에 재사용하되, 두 번째 update에서는 변화한 student로 flow state를 다시 적분하고 teacher target도 갱신한다. observation은 재사용하지만 conditional-flow supervision은 stale하지 않게 만든다.

아래 그림은 단순 specialist 목록보다 **student rollout → group routing → analytic-KL update → gap 기반 quota → observation 재사용**이라는 전체 학습 loop가 기여의 중심이므로 원 논문 Figure 2·4와 Algorithm 1을 합쳐 재구성했다.

# 핵심 그림

![student가 환경에서 observation을 수집하고 task별 specialist로 flow query를 route해 analytic KL로 학습하며 gap 기반 할당과 rollout 재사용으로 다음 round를 구성하는 RoboMOPD 구조](/papers/assets/vla/robomopd-multi-teacher-on-policy-distillation/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, Figure 4, Algorithm 1, Equations 2–9](https://arxiv.org/html/2612.09185#S4). 캡션: shared student가 제한된 rollout budget으로 observation을 모으고, 각 query를 대응 specialist에 route해 velocity 기반 analytic KL로 업데이트한다. specialist 대비 gap은 다음 group quota를 정하고, 같은 observation pool은 새 flow state·teacher target과 함께 한 번 더 사용된다.
>
> 입력은 student가 방문한 image·proprioception·instruction과 conditional ODE의 중간 state $x_\tau$다. task ID가 frozen specialist를 선택하고, 동일 입력에서 두 velocity의 차이가 KL/MSE loss가 된다. 학습은 환경 interaction round와 flow update를 분리해 $R=2$번 갱신하고, 추론에는 specialist나 allocation logic 없이 shared student 하나만 남는다. standard MOPD의 균등 quota·$R=1$과 달리 학습 자원을 teacher gap에 맞춰 이동시키는 것이 핵심이다.

# Experiments / Results

## 주요 실험 결과

| 동일 trajectory budget / 학습구간 지표 |       RoboMOPD |  Standard MOPD |              차이 | 출처       |
| -------------------------------------- | -------------: | -------------: | ----------------: | ---------- |
| RoboTwin rounds 15–40 평균 성공률 (↑)  |  72.79% ± 2.88 |  56.99% ± 4.79 |          +15.80%p | Table I(a) |
| RoboTwin 평균 최대 teacher gap (↓)     | 39.10%p ± 0.57 | 65.60%p ± 7.92 | -26.50%p (-40.4%) | Table I(a) |
| LIBERO rounds 20–80 평균 성공률 (↑)    |  75.06% ± 2.21 |  68.89% ± 0.08 |           +6.17%p | Table I(b) |
| LIBERO 평균 최대 teacher gap (↓)       | 20.94%p ± 2.80 | 34.94%p ± 1.74 | -14.00%p (-40.1%) | Table I(b) |
| RoboTwin round-40 checkpoint mean (↑)  |  76.63% ± 6.54 |  69.00% ± 2.83 |           +7.63%p | Table I(a) |

두 online 방법은 같은 초기 student·frozen specialist·query batch와 동일 round별 trajectory budget을 사용하며 두 seed 평균이다. RoboTwin은 round당 32 trajectory, LIBERO는 64 trajectory다. endpoint만 보면 RoboTwin +7.63%p지만, warmup 이후 전체 학습구간 normalized AUC는 +15.80%p이므로 reuse·allocation이 **더 빨리** capability를 획득하게 했음을 보여 준다. 다만 RoboTwin `Open laptop` checkpoint는 72.0%로 standard 76.5%보다 -4.5%p이고 LIBERO `Object`도 -0.5%p라 모든 group이 동시에 좋아진 것은 아니다.

# Limitations / Discussion

physical robot 배포와 specialist target 밖 새 task 일반화는 평가하지 않았다. student가 방문한 낯선 상태에서 specialist target이 신뢰할 수 있는지 판정하지 않고 항상 증류한다. allocation은 success gap이 큰 group이 추가 data에서 더 큰 학습 이득을 얻는다고 가정하지만 이를 직접 추정하지 않으며, reuse factor $R=2$도 policy 변화량에 맞춰 조절하지 않는다. 두 seed와 benchmark simulator 결과이므로 분산 추정도 제한적이다.

# 내가 이해한 핵심

RoboMOPD의 핵심은 여러 teacher를 단순히 더 많이 질의하는 것이 아니라, **비싼 것은 environment trajectory이고 flow target 재생성은 상대적으로 싸다**는 비대칭을 이용한 것이다. 같은 observation을 재사용해도 현재 student의 flow state와 teacher velocity를 다시 계산하므로 on-policy 성격을 일부 보존한다. 동시에 절대 성능이 낮은 task가 아니라 자기 specialist에 비해 뒤처진 task를 우선해 서로 다른 난이도를 보정한다.

# 다음에 연결해서 읽을 논문

- [Flow-OPD](https://arxiv.org/search/?query=Flow-OPD&searchtype=all): analytic Gaussian-transition KL의 직접 기반
- [$\pi_{0.5}$](https://arxiv.org/search/?query=pi0.5&searchtype=all): RoboTwin specialist/student backbone
- [GR00T N1.5](https://arxiv.org/search/?query=GR00T+N1.5&searchtype=all): LIBERO specialist/student backbone
- [RoboTwin 2.0](https://arxiv.org/search/?query=RoboTwin+2.0&searchtype=all): task별 specialist consolidation 평가 환경
