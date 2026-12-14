---
title: "Gesture-in-the-Loop: Continuous and Compositional VLA Interaction"
date: 2026-12-14
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Deng Liang, Jiayin Deng, Gongxin Yao, Ji Ge, Yongsheng Zhao, Ziyi Yang, Han Gao, Lei Zhao, Baoping Cheng"
paper: "https://arxiv.org/abs/2612.17870"
code: ""
project: ""
thumbnail: "/papers/assets/vla/gesture-in-the-loop-continuous-vla-interaction/architecture.svg"
---

# 한 줄 요약

Gesture-in-the-Loop는 별도 gesture classifier 없이 camera에 보이는 사람의 새 gesture로 실행 중 VLA action chunk를 계속 교체하고 constrained feedforward-PD로 이어 붙여, 네 backbone의 mid-execution switching 평균 81.3–95.3%와 24개 4-gesture 조합 성공률 70.8–87.5%를 보인다.

# 논문 정보

- 제목: Gesture-in-the-Loop: Continuous and Compositional Human–Robot Interaction with Vision–Language–Action Policies
- 저자: Deng Liang, Jiayin Deng, Gongxin Yao, Ji Ge, Yongsheng Zhao, Ziyi Yang, Han Gao, Lei Zhao, Baoping Cheng
- 발표: 확인 필요 (arXiv v1, 2026-12-11)
- 링크: [arXiv](https://arxiv.org/abs/2612.17870) · [HTML](https://arxiv.org/html/2612.17870v1)
- 코드/프로젝트: 공개 링크 미확인
- 키워드: human-robot interaction, gesture conditioning, action chunking, asynchronous inference, compositional generalization

# 핵심 아이디어

처음 주어진 language goal이 고정된 기존 VLA 평가와 달리, 사람은 robot이 움직이는 중에도 pointing target을 바꾸거나 handshake를 high-five로 바꾼다. GiL은 persistent instruction은 interaction domain만 지정하고, camera frame의 gesture가 현재 semantic·spatial goal을 계속 갱신하게 한다. policy는 atomic skill demonstration만으로 fine-tune하며 switch trajectory나 완전한 multi-step sequence는 보지 않는다. 추론에서는 새 chunk의 이미 지나간 sample을 버리고 현재 command state에 맞춰 정렬한 뒤, velocity·acceleration bound가 있는 feedforward-PD tracker로 active trajectory를 교체한다.

# VLA 관점에서 중요한 이유

이 논문은 fixed-goal success와 interactive adaptability가 같은 능력이 아님을 수치로 분리한다. static grasp가 똑같이 82.3%인 GR00T N1.5와 N1.6도 mid-reach redirection은 56.7%와 85.0%로 28.3%p 차이가 난다. 또 새로운 symbolic router 없이 visual stream 자체를 online command channel로 사용해, VLA backbone뿐 아니라 chunk scheduling과 low-level stitching이 실제 반응성의 일부임을 보여 준다.

# Robot / Embodied Setting

GiL-Bench는 AgiBot G1과 Ti5 T170c 실제 로봇에서 세 suite를 평가한다. E1은 pointing·dynamic re-pointing·hand following·handover, E2는 네 atomic gesture의 interruption과 24개 순열, E3는 handshake/high-five와 좌우 hand location의 동시 변화를 다룬다. $\pi_{0.5}$와 GR00T N1.5/N1.6/N1.7을 suite별로 fine-tune하며, 총 3,074 demonstration episodes와 1,153,261 raw frames, 2,608 evaluation units를 사용한다.

# Method

1. **Visual gesture conditioning:** policy 입력은 camera image $I_t$, proprioception $s_t$, persistent instruction $\ell$이다. gesture는 별도 class token이 아니라 image 속 evidence로 들어가며 policy가 50-step action chunk를 출력한다.
2. **Atomic-to-compositional learning:** E1 stage, E2 skill, E3 skill-and-side 단위의 독립 demonstration만 학습한다. deployment에서 사람의 cue timing이 완료 후 composition인지 실행 중 interruption인지 결정한다.
3. **Asynchronous inference와 temporal alignment:** control thread가 기존 command를 보내는 동안 inference thread가 최신 frame으로 새 chunk를 예측한다. chunk가 도착하면 capture-to-now 동안 만료된 sample을 버리고 현재 command state에서 유효한 future reference만 취한다.
4. **Constrained feedforward-PD stitching:** active command의 position·velocity에서 새 reference를 추적하되 requested acceleration과 speed를 clip한다. 갑작스러운 target reversal에서도 불연속 jump를 피하면서 가능한 빠르게 새 목표로 전환한다.

아래 그림을 고른 이유는 gesture가 별도 symbolic module을 거치지 않고 visual observation으로 VLA에 들어가며, asynchronous inference와 controller가 shared buffer를 통해 분리되는 전체 실행 구조가 논문의 핵심이기 때문이다.

# 핵심 그림

![사람의 변화하는 gesture를 camera로 관찰한 VLA가 비동기 action chunk를 생성하고 temporal alignment와 제한된 PD stitching으로 로봇 command를 갱신하는 GiL 구조](/papers/assets/vla/gesture-in-the-loop-continuous-vla-interaction/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 1, Figure 3 및 §3–4](https://arxiv.org/html/2612.17870v1#S3). 캡션: 사람의 gesture 변화는 visual stream에서 직접 감지되고, 새 action chunk는 현재 command state와 시간 정렬된 뒤 제한된 feedforward-PD tracker를 통해 실행 중 trajectory를 교체한다.
>
> 입력은 camera image, proprioception, persistent instruction이다. inference thread는 최신 gesture를 반영한 50-step chunk를 비동기로 만들고, temporal alignment는 도착 시점에 이미 지난 sample을 제거한다. control thread는 shared buffer의 새 reference를 velocity·acceleration 한계 안에서 추적한다. 학습에는 atomic demonstration만 쓰고 deployment 시 cue timing으로 sequence와 interruption을 만들어 내는 점이 고정 goal VLA와 다르다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                    | 제안 실행 / 모델 |         비교 기준 |    차이 | 출처    |
| ---------------------------------------------------- | ---------------: | ----------------: | ------: | ------- |
| E2 mid-execution switch 평균, GR00T N1.7 (%, ↑)      |             95.3 |         N1.5 81.3 | +14.0%p | Table 3 |
| E2 4-step 24 permutations, GR00T N1.7 (%, ↑)         |             87.5 |         N1.5 70.8 | +16.7%p | Table 3 |
| E1 re-point turn, 동일 static grasp 82.3% (%, ↑)     |        N1.6 85.0 |         N1.5 56.7 | +28.3%p | Table 2 |
| E3 joint semantic+physical change, GR00T N1.7 (%, ↑) |             81.3 |  $\pi_{0.5}$ 50.0 | +31.3%p | Table 4 |
| E2 4-step 완료, N1.7 Async+Smooth Velocity (%, ↑)    |     87.5 (21/24) | Sync 45.8 (11/24) | +41.7%p | Table 5 |

E2의 각 switch pair는 model당 16 trials이고 4-step 평가는 24개 모든 순열을 한 번씩 수행한다. 마지막 행은 같은 24개 order에서 execution pipeline을 비교한 값이며, async scheduling·temporal alignment·stitching의 결합 효과라 개별 요소의 순수 효과로 해석하면 안 된다. N1.7의 switch mean이 가장 높지만 $\pi_{0.5}$는 dynamic re-point 최종 grasp에서 80.0%로 N1.7의 63.3%보다 +16.7%p 높아 backbone별 장점이 다르다.

# Limitations / Discussion

두 robot platform과 scripted interaction suite에 한정되고, participant gesture의 style·속도·문화적 다양성은 체계적으로 평가하지 않았다. persistent instruction은 고정되며 language와 gesture가 충돌하는 경우의 arbitration도 다루지 않는다. atomic-to-compositional 결과는 학습한 네 gesture와 hand-contact family 안의 조합 일반화이지 새로운 gesture의 zero-shot 이해가 아니다. asynchronous baseline 비교는 scheduling, alignment, stitching이 함께 바뀌므로 어느 요소가 성공률 상승을 만들었는지 완전히 분리되지 않는다.

# 내가 이해한 핵심

VLA의 반응성은 model이 새 frame을 “이해하는가”만으로 결정되지 않는다. **새 결정을 언제 만들고, 기존 action chunk의 어디부터 버리며, 움직이던 robot을 어떻게 연속적으로 새 궤적으로 옮기는가**까지 하나의 policy system이다. GiL은 gesture를 이 system의 실시간 visual command로 사용한다.

# 다음에 연결해서 읽을 논문

- [VLA-RAIL](https://arxiv.org/search/?query=VLA-RAIL&searchtype=all): 비동기 inference와 action chunk fusion의 기반
- [Real-Time Chunking](https://arxiv.org/search/?query=Real-Time+Chunking+robot&searchtype=all): committed prefix를 조건으로 새 chunk를 생성하는 접근
- [FlashVLA](https://arxiv.org/search/?query=FlashVLA&searchtype=all): streaming action buffer를 위한 chunk-wise causal decoding
- [Fermata](https://arxiv.org/abs/2612.17541): partner timing shift와 action leakage를 다루는 같은 날의 complementary 연구
