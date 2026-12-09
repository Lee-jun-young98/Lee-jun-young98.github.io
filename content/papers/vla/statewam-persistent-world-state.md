---
title: "StateWAM: Persistent World State for World Action Models"
date: 2026-12-09
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Guiyu Zhao, Longteng Guo, Jun Fu, Bin Cao, Yanghong Mei, Junyou Zhu, Rui Zhao, Jing Liu"
paper: "https://arxiv.org/abs/2612.11841"
code: "https://github.com/guiyuzhao/StateWAM"
project: ""
thumbnail: "/papers/assets/vla/statewam-persistent-world-state/architecture.svg"
---

# 한 줄 요약

StateWAM은 multi-view RGB-D를 수정 가능한 3D voxel state와 최근·핵심 과거 snapshot으로 유지해, 실제 장기 과제 성공률을 X-WAM 26.0%에서 68.5%로 높이고 전체 시야 blackout에서도 기억을 활용한다.

# 논문 정보

- 제목: StateWAM: Persistent World State for World Action Models
- 저자: Guiyu Zhao, Longteng Guo, Jun Fu, Bin Cao, Yanghong Mei, Junyou Zhu, Rui Zhao, Jing Liu
- 발표: 확인 필요 (arXiv v1, 2026-12-06; 2026-12-09 신규 목록에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.11841) · [HTML](https://arxiv.org/html/2612.11841)
- 코드/프로젝트: [GitHub](https://github.com/guiyuzhao/StateWAM)
- 키워드: world action model, persistent state, 3D voxel memory, long-horizon manipulation, partial observability

# 핵심 아이디어

StateWAM은 WAM이 미래 frame을 예측해도 **다음 의사결정까지 세계 상태가 남는 것은 아니다**라는 문제를 다룬다. State Evolution은 관측 feature를 world-coordinate voxel bank에 누적하고 새 free-space evidence로 오래된 geometry만 지운다. State Retention은 현재 3D state를 proprioception 조건으로 요약해 최근 snapshot과 feature-space에서 서로 다른 핵심 과거 snapshot을 함께 보존한다. 두 state token stream이 video-action diffusion transformer를 직접 조건화한다.

# VLA 관점에서 중요한 이유

일반 VLA/WAM은 현재 frame이나 짧은 history로 반응하므로 물체가 가려지거나 subtask가 끝난 뒤 이전 상태가 사라지면 같은 실수를 반복한다. StateWAM은 memory를 단순 frame cache가 아니라 **현재를 수정하는 공간 상태**와 **과거를 남기는 사건 상태**로 나눈다. 이는 semantic memory를 추가하는 수준을 넘어, perception이 끊겨도 policy가 행동할 수 있는 belief-state에 가까운 interface를 WAM 안에 만든다.

# Robot / Embodied Setting

RoboTwin 2.0의 50개 bimanual task(Clean/Random), RMBench의 9개 memory-dependent task, 실제 장기 과제 4종을 평가한다. 실제 과제는 `Pick Up Twice`, `Move Cubes Across Desk`, `Clean Desk`, `Stack Three Cubes`이며 각 50회, 총 200 trial이다. 추가 평가는 head/wrist camera의 반복 outage와 모든 view가 연속으로 사라지는 blackout을 학습 없이 주입한다.

# Method

1. **Geometry-Grounded State Updating:** frozen VAE feature를 depth·camera pose로 shared 3D frame에 back-project하고 voxel별 EMA로 합친다. 관측 불가만으로 삭제하지 않고, 실제 free-space evidence가 있을 때만 stale voxel을 제거한다.
2. **World Token Retrieval:** 3D position encoding을 더한 voxel feature를 learned query가 읽어 fixed-budget spatial token $W_t$로 압축한다.
3. **Local–Global State Recalling:** proprioception-conditioned query가 $W_t$를 snapshot으로 요약한다. 최근 $K_r$개는 순서대로 보존하고, 오래된 후보에서는 farthest-point sampling으로 서로 다른 $K_h$개를 골라 temporal token $T_t$를 만든다.
4. **World-State-Action modeling:** $[T_t;W_t;V_t;P_t;A_t]$를 joint-attention diffusion transformer에 넣고 future video, proprioception, action chunk를 flow matching으로 공동 생성한다.
5. **State-to-World Prediction:** 학습 때만 world-state hidden에서 현재·미래 multi-view coarse VAE latent를 복원해 state path가 geometry와 dynamics를 담도록 한다. decoder는 배포 시 제거된다.

아래 그림은 실험 장면보다 **현재를 갱신하는 3D bank와 과거를 보존하는 dual-timescale memory가 어떻게 하나의 policy를 조건화하는지**가 핵심 기여를 가장 잘 보여 주므로 원 논문 Figure 2를 바탕으로 재구성했다.

# 핵심 그림

![다중 시점 RGB-D를 수정 가능한 3D voxel bank와 최근 및 핵심 과거 snapshot에 저장하고 spatial·temporal token으로 world-action transformer를 조건화하는 StateWAM 구조](/papers/assets/vla/statewam-persistent-world-state/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §3.1–3.4, 식 (1)–(13)](https://arxiv.org/html/2612.11841#S3). 캡션: State Evolution은 multi-view VAE feature를 3D voxel bank에 통합·수정하고 $W_t$를 읽으며, State Retention은 최근 및 핵심 과거 snapshot을 $T_t$로 압축한다. 두 state stream은 video-action DiT를 조건화한다.
>
> 입력은 RGB-D, camera geometry, proprioception, instruction이다. 현재 관측은 world frame으로 lift되어 누적되지만 visibility evidence와 충돌하는 stale geometry는 제거된다. $W_t$는 현재 공간 상태, $T_t$는 상호작용 역사를 나타내고, 이 둘이 noisy video/proprio/action token보다 앞에 붙어 action chunk 생성을 이끈다. 기존 WAM과 달리 world prediction이 일회성 auxiliary task에 그치지 않으며, 학습 전용 $\mathcal{L}_{world}$가 state token 자체를 현재·미래 visual latent에 정렬한다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 성공률 (%, ↑)          | StateWAM |    비교 기준 |    차이 | 출처     |
| --------------------------------------- | -------: | -----------: | ------: | -------- |
| 실제 장기 과제 4종 평균, task당 50회    |     68.5 |   X-WAM 26.0 | +42.5%p | Table 3  |
| RMBench 9-task 전체, task당 100 rollout |     74.1 | DiM-WAM 69.8 |  +4.3%p | Table 2  |
| RoboTwin 2.0 50-task Clean              |     93.6 | FlowWAM 92.9 |  +0.7%p | Table 1  |
| RoboTwin 2.0 50-task Random             |     93.1 | FlowWAM 92.1 |  +1.0%p | Table 1  |
| 전체 view 50% blackout duty cycle       |     44.6 |   X-WAM 20.3 | +24.3%p | Figure 4 |

실제 Table 3은 동일한 네 과제를 각 50회 평가하며 StateWAM은 `Move Cubes Across Desk`에서 X-WAM 34.0% 대비 70.0%(+36.0%p), 전체 평균에서 +42.5%p다. RMBench는 같은 표준 protocol(과제당 50 demonstration, 100 rollout)에서 가장 가까운 memory-WAM인 DiM-WAM보다 +4.3%p다. blackout은 별도 재학습 없는 zero-shot stress test이며 8/16 decision step에서 모든 view가 사라질 때의 차이다.

# Limitations / Discussion

3D state에는 metric depth와 camera extrinsic이 필요하며, 논문은 sensor 또는 foundation model 추정을 허용하지만 calibration/estimation 오류에 대한 정량 분석은 부족하다. Voxel bank·snapshot buffer는 episode 경계에서 reset되므로 여러 episode에 걸친 장기 기억은 아니다. 실제 평가는 네 과제와 한 setup에 한정되고, 기본 상태에서도 X-WAM 대비 추가 runtime과 memory가 든다. 전체 아키텍처의 성능 향상과 3D sensor 의존성 사이의 비용 비교가 더 필요하다.

# 내가 이해한 핵심

StateWAM의 핵심은 memory를 많이 넣는 것이 아니라 **무엇을 덮어쓰고 무엇을 남길지 분리**한 것이다. 공간 bank는 현실이 바뀌면 수정되어야 하고, task history는 현재 장면에서 사라져도 남아야 한다. 이 두 시간 척도를 분리해야 부분 관측에서도 WAM의 예측 능력이 실제 action 결정에 지속적으로 쓰인다.

# 다음에 연결해서 읽을 논문

- [X-WAM](https://arxiv.org/search/?query=X-WAM&searchtype=all): StateWAM의 직접적인 RGB-D WAM baseline
- [DiM-WAM](https://arxiv.org/abs/2606.27677): historical event memory를 쓰는 가장 가까운 비교 방법
- [MemoryVLA](https://arxiv.org/abs/2508.19236): VLA의 perceptual-cognitive memory 설계
- [Awomo-0.5](https://arxiv.org/abs/2612.11741): 대규모 heterogeneous pretraining 중심의 WAM
