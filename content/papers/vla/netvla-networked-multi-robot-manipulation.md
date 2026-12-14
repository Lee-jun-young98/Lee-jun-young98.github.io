---
title: "NetVLA: Networked VLA for Coordinated Multi-Robot Manipulation"
date: 2026-12-14
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Jiahe Cao, Qiang Liu"
paper: "https://arxiv.org/abs/2612.17748"
code: ""
project: ""
thumbnail: "/papers/assets/vla/netvla-networked-multi-robot-manipulation/architecture.svg"
---

# 한 줄 요약

NetVLA는 여러 로봇의 RGB-D 관측을 persistent 3D scene으로 합쳐 edge server에서 한 번만 공동 추론하고 각 로봇이 fresh local observation으로 action chunk를 생성하게 해, RoboFactory 8개 협업 task 평균 성공률을 $\pi_{0.5}$의 63.2%에서 80.9%로 높인다.

# 논문 정보

- 제목: NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation
- 저자: Jiahe Cao, Qiang Liu
- 발표: 확인 필요 (arXiv v1, 2026-12-10)
- 링크: [arXiv](https://arxiv.org/abs/2612.17748) · [HTML](https://arxiv.org/html/2612.17748v1)
- 코드/프로젝트: 공개 링크 미확인
- 키워드: multi-robot manipulation, shared reasoning, persistent 3D scene, edge robotics, flow matching

# 핵심 아이디어

완전 분산 VLA는 로봇마다 서로 다른 장면과 task progress를 추론하고, 완전 중앙화 joint policy는 매 action update가 network round trip에 묶인다. NetVLA는 이 둘을 분리한다. edge server는 여러 wrist RGB-D를 world coordinate의 persistent 3D memory로 합친 뒤 shared LLM backbone으로 team coordination state와 robot별 context를 만든다. 각 로봇의 local 3D action expert는 이 context를 최신 local token·proprioception과 결합해 자기 action chunk만 생성한다.

# VLA 관점에서 중요한 이유

일반적인 VLA의 “한 observation, 한 backbone, 한 robot” 구조를 **공유되는 의미 추론**과 **로봇별 물리 실행**으로 factorize한다. handover처럼 현재 wrist view에 보이지 않는 teammate·object 상태는 shared memory가 보완하고, network update 사이에도 local expert가 fresh observation으로 action을 갱신할 수 있다. 즉 multi-robot VLA에서 통신과 제어 주기를 동일하게 묶지 않는 architecture를 제시한다.

# Robot / Embodied Setting

RoboFactory simulation의 2–4 arm 협업 task 8개를 사용한다. task당 demonstration은 150개이며 wrist RGB-D와 end-effector pose·gripper state를 입력으로 쓴다. policy와 task마다 200 episodes를 평가하고, 2-arm task는 최대 500 control steps, 3-arm 및 Take Photo는 800 steps, Long Pipeline Delivery는 1,500 steps로 제한한다. 실제 로봇 평가는 없으며 component latency는 NVIDIA RTX PRO 6000에서 따로 측정한다.

# Method

1. **3D spatial token과 persistent memory:** DINOv2·SigLIP patch feature를 depth와 calibration으로 world frame에 lift한다. 4 cm voxel마다 신뢰도 높은 raw observation을 보존하며 5초 half-life confidence decay, depth free-space evidence, gripper path로 stale geometry를 지운다.
2. **Shared LLM reasoning:** OpenVLA-OFT backbone이 instruction, fused scene, `[TEAM]`, robot별 `[ACT]` token을 bidirectional attention으로 처리한다. 출력은 모든 robot이 공유하는 coordination state $g$, robot별 3D context $c_i$, scene-conditioned instruction context $\tilde\ell$이다.
3. **Local 3D action expert:** 각 robot의 3D FlowMatch Actor가 $g,c_i,\tilde\ell$과 fresh local spatial token, proprioception을 받아 pose와 gripper action chunk를 낸다. expert parameter는 공유하지만 local geometry와 robot별 context가 출력을 분리한다.
4. **세 단계 학습:** fusion pretraining, backbone alignment, joint optimization 순으로 학습하며 joint stage에서 collaboration phase를 auxiliary supervision해 공동 state가 진행도와 action readiness를 담게 한다.

아래 그림을 고른 이유는 scene memory의 갱신, server-side shared reasoning, robot-side action generation이라는 논문의 핵심 경계와 통신 방향을 한 번에 보여 주기 때문이다.

# 핵심 그림

![여러 로봇의 RGB-D token이 persistent 3D scene과 shared LLM reasoning을 거쳐 robot별 local action expert로 전달되는 NetVLA 구조](/papers/assets/vla/netvla-networked-multi-robot-manipulation/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 1 및 §III–VII](https://arxiv.org/html/2612.17748v1#S3). 캡션: 각 로봇은 RGB-D에서 만든 spatial token을 server로 보내고, server는 persistent 3D scene과 instruction을 한 번 추론해 common coordination state와 robot-specific context를 돌려준다.
>
> 입력은 각 robot의 RGB-D·proprioception과 공통 language instruction이다. server의 memory는 현재 관측과 과거의 유효한 3D evidence를 fuse하고, shared backbone은 team state와 robot별 spatial context를 만든다. 각 local flow-matching expert는 이 context를 최신 local observation과 다시 결합해 action chunk를 출력한다. 기존 중앙 joint-action policy와 달리 action 생성 자체는 robot 쪽에 남아 network round trip과 local control update를 분리한 것이 핵심이다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                | NetVLA |            비교 기준 |    차이 | 출처     |
| ------------------------------------------------ | -----: | -------------------: | ------: | -------- |
| RoboFactory 8 tasks 평균 성공률 (%, ↑)           |   80.9 |     $\pi_{0.5}$ 63.2 | +17.7%p | Table I  |
| Pass Shoe, 2 arms, 성공률 (%, ↑)                 |   70.5 |     $\pi_{0.5}$ 19.0 | +51.5%p | Table I  |
| Place Food, 2 arms, 성공률 (%, ↑)                |   78.5 |         $\pi_0$ 31.0 | +47.5%p | Table I  |
| Long Pipeline Delivery, 4 arms, 성공률 (%, ↑)    |   98.0 | DP3/$\pi_{0.5}$ 86.0 | +12.0%p | Table I  |
| Pass Shoe, persistent memory 제거, 성공률 (%, ↑) |   70.5 |     memory 없음 40.5 | +30.0%p | Table II |

각 값은 policy·task당 200 episodes의 동일 성공 판정이다. NetVLA는 8개 중 6개 task에서 최고지만 Camera Alignment는 $\pi_{0.5}$보다 -1.5%p, Take Photo는 -7.5%p 낮다. persistent memory 제거 시 Pass Shoe가 30.0%p 하락해 partial view handover에서 과거 공간 evidence가 핵심임을 보인다. 다만 local-only expert도 65.0%이므로 full NetVLA의 같은 task 이득은 +5.5%p다.

# Limitations / Discussion

평가는 simulation 한 benchmark에 한정되고 known camera/robot/world transform을 가정한다. team size마다 learned robot embedding과 action slot이 정해져 있어 unseen team size의 즉시 확장은 검증되지 않았다. 2.5 Hz update 기준 robot당 uplink 19.5–22.52 Mbit/s, downlink 3.0–10.04 Mbit/s가 필요하며 실제 end-to-end network latency는 측정하지 않았다. multi-task single model은 2-arm 평균 63.0%로 task별 model 84.1%보다 21.1%p 낮고, 3-arm cube stacking도 23.5%에 머문다.

# 내가 이해한 핵심

NetVLA의 중심은 multi-robot action을 한 model에서 동시에 뽑는 것이 아니라, **모두가 같은 task·scene state를 믿게 만들고 물리 action은 각자의 최신 관측으로 생성하는 것**이다. 공유해야 하는 정보의 semantic horizon과 local control의 시간 해상도를 분리한 설계로 읽힌다.

# 다음에 연결해서 읽을 논문

- [OpenVLA-OFT](https://arxiv.org/abs/2502.19645): shared backbone 초기화와 continuous action chunk baseline
- [3D FlowMatch Actor](https://arxiv.org/search/?query=3D+FlowMatch+Actor&searchtype=all): local 3D action expert의 기반 구조
- [MA-VLA](https://arxiv.org/search/?query=MA-VLA+multi-agent&searchtype=all): 중앙 joint-action multi-arm VLA 비교축
- [CHORUS](https://arxiv.org/search/?query=CHORUS+multi-robot+VLA&searchtype=all): 독립 per-robot VLA 접근과의 비교
