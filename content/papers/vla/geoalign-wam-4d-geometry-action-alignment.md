---
title: "GeoAlign-WAM: 4D Geometry–Action Alignment for Robust Robot Manipulation"
date: 2026-12-11
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Zirui Li, Yujie Yan, Zhi Hou, Runjia Tan, Lei Yang, Yangang Ren, Ziwei Liu, Chen Lv"
paper: "https://arxiv.org/abs/2612.16256"
code: ""
project: "https://lzrbit.github.io/GeoAlign-WAM/"
thumbnail: "/papers/assets/vla/geoalign-wam-4d-geometry-action-alignment/architecture.svg"
---

# 한 줄 요약

GeoAlign-WAM은 RGB와 robot-base 좌표계의 pixel-aligned pointmap을 함께 미래로 예측하고, 미래 latent에서 읽은 보조 action과 action expert를 정렬해 실제 Franka 세 과제 평균 성공률을 RGB-only Fast-WAM의 70.7%에서 84.0%로 높인다.

# 논문 정보

- 제목: GeoAlign-WAM: A 4D World Action Model for Generalizable and Robust Robot Manipulation Using Video Foundation Prior
- 저자: Zirui Li, Yujie Yan, Zhi Hou, Runjia Tan, Lei Yang, Yangang Ren, Ziwei Liu, Chen Lv
- 발표: 확인 필요 (arXiv v1, 2026-12-10; 2026-12-11 신규 목록에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.16256) · [HTML](https://arxiv.org/html/2612.16256)
- 코드/프로젝트: [Project](https://lzrbit.github.io/GeoAlign-WAM/) (코드는 논문 공개 시점 기준 미확인)
- 키워드: world action model, 4D pointmap, video foundation model, geometry–action alignment, flow matching

# 핵심 아이디어

영상 기반 WAM은 appearance와 motion prior를 얻지만, pixel은 ray만 정할 뿐 robot workspace의 metric 위치를 직접 주지 않는다. GeoAlign-WAM은 main/wrist RGB-D를 robot-base 좌표계의 XYZ pointmap으로 바꾸고 RGB와 같은 grid에 맞춘다. 두 modality의 latent를 width 방향으로 이어 붙여 Wan2.2-5B 기반 world branch가 미래 RGB/XYZ를 함께 복원하게 하고, 별도 action expert는 현재 context에서 action chunk를 예측한다. 학습 때 미래 latent를 읽는 작은 CNN이 보조 action을 만들며, 이 예측을 action expert와 대칭 MSE로 정렬한다.

# VLA 관점에서 중요한 이유

이 논문의 핵심은 3D feature를 action 입력에 단순 추가하는 것이 아니라 **예측된 미래 geometry가 실제 controller command와 같은 action을 설명하도록 학습 신호를 건다**는 점이다. 동시에 causal mask로 현재 context가 미래 token을 읽지 못하게 해 배포 때 world-generation branch와 보조 head를 제거할 수 있다. 즉, expensive future prediction을 training-time teacher로 쓰면서 배포 policy 경로는 유지한다.

# Robot / Embodied Setting

simulation은 LIBERO 40개 task, 7종 perturbation의 LIBERO-Plus, main-view occluder가 있는 LIBERO-Occ를 사용한다. main과 wrist RGB-D를 고정된 view 순서로 pack하고, action은 7차원 Cartesian translation/axis-angle increment와 gripper command다. 실제 평가는 7-DoF Franka, external/wrist RGB-D 15 Hz, 20 Hz controller에서 Pick Cup, Stack the Cup, Color Match를 수행한다. task별 50 demonstration으로 두 epoch 학습하고 policy-task 조합마다 25회, 총 75회를 평가한다.

# Method

1. **Metric pointmap:** depth와 camera intrinsic/extrinsic으로 각 pixel을 robot-base XYZ로 변환한다. RGB와 동일한 crop·resize·view packing을 적용해 pixel correspondence를 보존한다.
2. **Paired latent grid:** RGB와 normalized XYZ를 video-compatible encoder로 각각 latent화한 뒤 width 방향으로 결합한다. 이 방식이 channel/batch/frame/height 결합보다 세 benchmark 모두 높았다.
3. **World/action mixture:** Wan video backbone은 미래 RGB/XYZ flow를 denoise하고 action expert는 현재 multimodal context와 instruction에서 action flow를 예측한다.
4. **Causal separation:** current context token은 future/action token을 읽지 못하고, future와 action branch는 같은 current context만 공유한다. 따라서 미래 정보가 deployed action path로 새지 않는다.
5. **Geometry–action alignment:** predicted future RGB/XYZ latent를 CNN으로 읽어 clean auxiliary action을 만들고, action expert의 clean action과 $\mathcal{L}_{\mathrm{align}}=\|\hat A^{aux}-\hat A^{exp}\|_F^2/(H_Ad_a)$로 맞춘다.
6. **Deployment:** 미래 생성 branch와 auxiliary head를 제거하고 current-context KV cache와 action expert만으로 action chunk를 denoise한다.

아래 재구성 그림을 고른 이유는 pointmap 등록부터 width-fusion, 두 예측 branch, alignment loss, 배포 시 제거되는 경로까지 논문의 인과적 구조를 한 번에 보여 주기 때문이다.

# 핵심 그림

![RGB-D 관측을 robot-base pointmap으로 바꾸고 미래 4D world와 action expert를 학습 시 정렬한 뒤 배포에는 action 경로만 남기는 GeoAlign-WAM 구조](/papers/assets/vla/geoalign-wam-4d-geometry-action-alignment/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, Figure 4 및 §4.1–4.7](https://arxiv.org/html/2612.16256#S4). 캡션: RGB와 등록된 XYZ pointmap을 width-fused latent로 만든 뒤, training에서는 미래 world branch와 action expert가 병렬로 예측한다. 미래 latent의 auxiliary action과 expert action을 정렬하지만, inference에서는 점선 영역을 제거한다.
>
> 입력은 두 view의 RGB-D, instruction, robot state다. calibration block이 depth를 base-frame XYZ로 바꾸고 multimodal encoder가 appearance와 metric geometry를 같은 spatial grid에 보존한다. causal mask 때문에 현재 context는 미래 token을 읽지 못한다. 따라서 alignment loss는 미래 geometry와 action의 일치를 학습시키되 미래 ground truth를 policy shortcut으로 만들지 않으며, 배포 출력은 현재 관측에서 생성한 executable action chunk다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 성공률 (%, ↑)         | GeoAlign-WAM |           비교 기준 |    차이 | 출처    |
| -------------------------------------- | -----------: | ------------------: | ------: | ------- |
| LIBERO 40-task 평균                    |         97.4 |       Fast-WAM 97.6 |  -0.2%p | Table 2 |
| LIBERO-Plus 28 suite–perturbation 평균 |         81.0 |       Fast-WAM 50.0 | +31.0%p | Table 2 |
| LIBERO-Occ 평균, main+wrist 동일       |         83.1 |       Fast-WAM 71.2 | +11.9%p | Table 4 |
| 실제 3-task 평균, task당 25회          |         84.0 |       Fast-WAM 70.7 | +13.3%p | Table 6 |
| 실제 3-task 평균, task당 25회          |         84.0 |    $\pi_{0.5}$ 62.7 | +21.3%p | Table 6 |
| LIBERO-Plus, alignment ablation        |         81.0 | alignment 없음 75.1 |  +5.9%p | Table 2 |

같은 Fast-WAM backbone과 demonstration을 고정한 비교에서 pointmap과 alignment의 효과가 특히 camera shift, sensor noise, occlusion에서 크다. 다만 LIBERO-Plus에서 $\pi_{0.5}$는 84.6%로 GeoAlign-WAM보다 3.6%p 높고, GeoAlign-WAM은 language·lighting·layout 일부 조건에서 baseline보다 낮다. width fusion은 LIBERO/LIBERO-Plus/LIBERO-Occ에서 97.4/81.0/83.1%로 가장 강한 대안보다 각각 +16.1/+15.8/+26.9%p 높다.

# Limitations / Discussion

성능은 calibrated RGB-D와 robot-base 좌표 등록에 의존하며 missing depth와 wrist extrinsic drift를 일관되게 처리해야 한다. alignment loss는 두 action 예측의 agreement만 보장하므로 둘이 함께 틀리거나 CNN이 XYZ 대신 appearance shortcut을 쓸 수 있다. 논문 자체가 pointmap conditioning, future XYZ prediction, alignment의 효과를 완전히 분리하지 못했다고 밝힌다. 실제 평가는 task별 25회인 descriptive estimate이며 failure 원인 통계가 없다. language와 lighting shift의 약점, 6.3B 규모, depth sensor 의존성도 open-world 배포의 제약이다.

# 내가 이해한 핵심

GeoAlign-WAM의 가장 좋은 설계 선택은 metric geometry를 action에 직접 concatenate하는 데서 멈추지 않고, **미래 4D latent가 action을 복원할 수 있어야 한다는 consistency constraint**로 action representation을 훈련한 것이다. 다만 이 constraint가 physical correctness 자체는 아니므로, 다음 단계는 contact/dynamics까지 검증하는 objective와 calibration-free geometry가 될 것이다.

# 다음에 연결해서 읽을 논문

- [Fast-WAM](https://arxiv.org/search/?query=Fast+World+Action+Model&searchtype=all): backbone과 action expert를 공유하는 직접 비교 기준
- [WAM4D](https://arxiv.org/search/?query=WAM4D&searchtype=all): training-time geometric supervision을 배포 때 제거하는 선행 4D WAM
- [X-WAM](https://arxiv.org/search/?query=X-WAM&searchtype=all): RGB-D와 robot information을 함께 예측하는 spatial WAM
- [Spatial-UMI-Dream](https://arxiv.org/search/?query=Spatial-UMI-Dream&searchtype=all): metric geometry를 활용한 UMI 기반 world-action modeling
