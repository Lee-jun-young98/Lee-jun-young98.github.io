---
title: "Awomo-0.5: Image/Video Generator 기반 World Action Model"
date: 2026-12-09
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Awomo-WAM Team"
paper: "https://arxiv.org/abs/2612.11741"
code: "https://github.com/Awomo-WestlakeDI/Awomo-0.5"
project: "https://awomo-westlakedi.github.io/Awomo-0.5-page/"
thumbnail: "/papers/assets/vla/awomo-0-5-world-action-model/architecture.png"
---

# 한 줄 요약

Awomo-0.5는 3.6만 시간 이상의 로봇·인간 데이터를 통합 action space에서 학습하고, action을 image patch처럼 생성하는 Awomo-0.5I로 실제 Piper의 미학습 복합 지시 6개 중 5개를 성공한다.

# 논문 정보

- 제목: Awomo-0.5 Technical Report
- 저자: Awomo-WAM Team
- 발표: 확인 필요 (arXiv v1, 2026-10-23; 2026-12-09 신규 목록에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.11741) · [HTML](https://arxiv.org/html/2612.11741)
- 코드/프로젝트: [GitHub](https://github.com/Awomo-WestlakeDI/Awomo-0.5) · [Project](https://awomo-westlakedi.github.io/Awomo-0.5-page/)
- 키워드: world action model, heterogeneous pretraining, flow matching, atomic skills, cross-embodiment

# 핵심 아이디어

Awomo-0.5는 pretrained visual generator를 로봇 정책으로 바꾸는 두 경로를 비교한다. **Awomo-0.5I**는 action chunk를 image-like patch로 reshape해 future image patch와 같은 image transformer 입출력 projection을 재사용한다. **Awomo-0.5V**는 video transformer에 별도 action encoder/decoder를 붙여 future video와 action을 공동 생성한다. 두 모델은 80차원 unified action, source별 validity mask, 16개 atomic-skill family를 이용해 서로 다른 embodiment와 action 없는 인간 영상까지 하나의 pretraining 체계에 넣는다.

# VLA 관점에서 중요한 이유

이 논문은 WAM의 핵심이 추론 때 고해상도 미래를 오래 생성하는 데 있지 않고, 대규모 visual prior와 action을 같은 생성 objective로 정렬하는 데 있음을 보인다. 특히 image backbone의 patch interface 자체를 action interface로 재사용한 Awomo-0.5I가 video variant보다 실제 복합 지시에서 크게 앞선 결과는, VLA/WAM 설계에서 더 긴 video generation보다 **action과 visual latent의 표현 정합성**이 중요할 수 있음을 시사한다.

# Robot / Embodied Setting

Pretraining은 36,000시간이 넘는 실제 로봇 trajectory, simulation, UMI 인간 시연, egocentric video를 포함하며 single-arm, bimanual, dexterous hand, mobile platform을 포괄한다. 평가는 RoboDojo, RoboCasa365, LIBERO-Plus, MolmoSpaces, RoboTwin 2.0과 실제 AgileX Piper Atomic Skill Benchmark에서 수행한다. 실제 평가는 3-camera mosaic, 24-step action chunk, RTX 5090 host를 사용하며 44개 seen, 19개 unseen, 6개 held-out compositional entry를 포함한다.

# Method

1. **통합 입력:** instruction, multi-view observation, robot state를 context로 만들고 future visual latent와 80D action chunk를 같은 flow time에서 noise 처리한다.
2. **Awomo-0.5I:** FLUX.2-klein-base-4B image transformer를 초기화로 쓰고 action chunk를 image-shaped patch로 바꿔 visual patch projection을 공유한다. transformer가 future image velocity와 action velocity를 함께 예측한다.
3. **Awomo-0.5V:** video backbone이 future video chunk를, learned action interface가 같은 시간 구간의 action을 예측한다. clean visual history를 보존하고 future leakage를 막는 block-causal mask를 사용한다.
4. **이종 데이터 학습:** embodiment별 action을 80D unified space에 배치하고 validity mask로 존재하는 차원만 loss에 포함한다. action 없는 egocentric video도 visual objective에는 기여한다.
5. **Atomic skill organization:** 모든 trajectory를 Pick & Place, Insertion, Pour 등 16개 family로 정리하고 복합 episode를 atomic segment DAG로 분해해 coverage와 composition을 명시적으로 관리한다.

아래 Figure 2는 결과 montage보다 두 variant가 같은 입력·flow objective를 사용하면서 action을 backbone에 넣고 꺼내는 방식이 어떻게 다른지를 직접 보여 주므로 핵심 그림으로 골랐다.

# 핵심 그림

![텍스트·카메라 관측·로봇 상태에서 future image 또는 video와 action chunk를 공동 flow matching하는 Awomo-0.5I 및 Awomo-0.5V 학습 구조](/papers/assets/vla/awomo-0-5-world-action-model/architecture.png)

> 원 논문 Figure 2. 출처: [Awomo-0.5 HTML, Figure 2](https://arxiv.org/html/2612.11741#S2), CC BY-NC-SA 4.0. 캡션: Awomo-0.5I는 image transformer의 patch interface로 future image와 image-shaped action을 함께 생성하고, Awomo-0.5V는 video backbone과 별도 action interface로 future video-action chunk를 공동 생성한다.
>
> 입력은 instruction, 현재 카메라 관측, robot state이며 visual target과 action target은 동일한 flow time에서 noising된다. 각 encoder가 token을 만든 뒤 pretrained transformer가 visual/action velocity를 출력한다. Awomo-0.5I의 차별점은 action 전용 거대 expert 대신 image patch projection을 재사용한다는 점이고, Awomo-0.5V는 시간축 video prior를 유지하는 대신 learned action interface를 추가한다. 학습 시 두 velocity loss를 함께 최적화하고, 실행 시에는 action chunk만 로봇에 보낸다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 성공률 (%, ↑)    |       Awomo-0.5I |                    비교 기준 |    차이 | 출처         |
| --------------------------------- | ---------------: | ---------------------------: | ------: | ------------ |
| 실제 Piper 전체 69 entry          |     79.7 (55/69) |     $\pi_{0.5}$ 65.2 (45/69) | +14.5%p | Table 11     |
| 실제 held-out 복합 지시 6개       |       83.3 (5/6) |        $\pi_{0.5}$ 0.0 (0/6) | +83.3%p | Table 11, 14 |
| RoboCasa365 전체 1,500 rollout    | 64.4 (966/1,500) |       Xiaomi-Robotics-1 57.4 |  +7.0%p | Table 5      |
| LIBERO-Plus 7-category mean       |             95.9 | Qwen-RobotManip-Context 92.0 |  +3.9%p | Table 6      |
| RoboTwin 2.0 clean-to-random 평균 |             86.2 |                 OLA-Sem 71.3 | +14.9%p | Table 9      |

실제 Table 11의 전체 값은 서로 동일한 69 entry에서 얻었다. 특히 Table 14의 복합 평가는 Piper fine-tuning에 없던 compound instruction이며 Awomo-0.5I가 5/6, 두 baseline이 모두 0/6이다. 다만 각 복합 prompt는 한 번만 평가되어 83.3%의 통계적 불확실성이 크다. LIBERO-Plus의 95.9%는 10,030 rollout을 합친 pooled rate가 아니라 일곱 perturbation category에 같은 가중치를 둔 산술평균이다.

# Limitations / Discussion

4B급 visual generator의 계산량이 크고 논문도 inference cost를 한계로 든다. 실제 composition은 단 6개 prompt를 각 1회 평가했고, unseen `left` 배치와 미학습 drawer level에서는 모든 모델이 0%라 새로운 atomic operation으로의 일반화는 여전히 약하다. 인간 영상은 action supervision이 없으므로 visual representation에는 도움을 주지만 precise control을 직접 가르치지는 못한다. 데이터의 상당 부분이 in-house이고 정제 pipeline도 완전 재현하기 어렵다.

# 내가 이해한 핵심

Awomo-0.5의 설득력 있는 지점은 단순히 데이터가 크다는 사실보다, action을 visual generator의 native patch language로 바꾸었을 때 composition이 나타났다는 점이다. future image는 부가 출력이고, 실제 자산은 서로 다른 embodiment와 인간 영상에서 공통으로 학습된 action-visual correspondence다.

# 다음에 연결해서 읽을 논문

- [JAM](https://arxiv.org/abs/2612.00657): world/action stream을 양방향 joint attention으로 결합하는 대안
- [Fast-WAM](https://arxiv.org/search/?query=Fast-WAM&searchtype=all): test-time video generation을 제거한 WAM
- [$\pi_{0.5}$](https://arxiv.org/abs/2504.16054): 실제 Piper 평가의 VLA baseline
- [StateWAM](https://arxiv.org/abs/2612.11841): 관측 간 persistent state를 명시적으로 유지하는 WAM
