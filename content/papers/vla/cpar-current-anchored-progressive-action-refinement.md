---
title: "CPAR: Current-Anchored Future Prediction with Progressive Action Refinement"
date: 2026-12-22
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Qipeng Liu, Zeyu Yan, Qingbo Duan, Haojun Li, Wenzhao Lian"
paper: "https://arxiv.org/abs/2612.35237"
code: ""
project: ""
thumbnail: "/papers/assets/vla/cpar-current-anchored-progressive-action-refinement/architecture.svg"
---

# 한 줄 요약

CPAR는 현재 관측 latent를 미래 예측의 anchor로 삼아 한 번에 미래를 만들고, video DiT의 중간·최종 feature로 action을 두 단계 보정해 WAM의 미래 정보는 유지하면서 추론 비용을 크게 줄인다.

# 논문 정보

- 제목: CPAR: Current-Anchored Future Prediction with Progressive Action Refinement for World Action Models
- 저자: Qipeng Liu, Zeyu Yan, Qingbo Duan, Haojun Li, Wenzhao Lian
- 발표: 확인 필요 (arXiv v1, 2026-12-21)
- 링크: [arXiv](https://arxiv.org/abs/2612.35237) · [HTML](https://arxiv.org/html/2612.35237v1)
- 코드/프로젝트: 공개 확인 필요
- 키워드: world action model, current-anchored prediction, inverse dynamics, progressive action refinement, efficient inference

# 핵심 아이디어

기존 WAM은 Gaussian noise에서 미래 영상을 여러 번 denoise하고 깊은 action expert도 반복 실행한다. CPAR는 로봇 조작의 인접 프레임이 크게 다르지 않다는 점을 이용해 현재 latent에 horizon별로 점점 큰 noise를 섞고, video DiT 한 번으로 미래 latent를 직접 예측한다. 예측 미래를 현재와 다시 encode해 얻은 중간층 geometry feature와 최종층 future feature는 각각 작은 decoder의 coarse block과 refine block에 들어간다.

# VLA 관점에서 중요한 이유

FastWAM처럼 test-time 미래 생성을 없애면 빠르지만 미래 dynamics를 직접 쓰지 못하고, dual-DiT WAM은 견고하지만 느리다. CPAR는 **미래 예측의 시작점과 action decoder의 깊이를 함께 바꿔** 이 trade-off를 다룬다. LIBERO-Plus 78.2%와 A100 end-to-end 91.47 ms가 동시에 나온 것은 미래 정보를 유지하는 WAM도 약 10 Hz 수준의 제어 주기에 접근할 수 있음을 보여준다.

# Robot / Embodied Setting

시뮬레이션은 LIBERO의 네 suite에서 학습·ID 평가하고, 동일 policy를 LIBERO-Plus의 일곱 perturbation과 LIBERO-Pro의 네 OOD 범주에 zero-shot 평가한다. 실제 환경은 Franka FR3 단일 팔로 banana pick-and-place, eggplant를 drawer에 넣고 닫기, test tube insertion을 수행한다. 실제 task당 teleoperation 50개로 학습하고, 각 task 40회(ID 20, OOD 20) 평가한다.

# Method

1. **Current-anchored initialization:** 현재 latent $f_t$를 각 미래 horizon의 공통 기준으로 두고 $\tilde f_{t+h}=(1-\sigma_h)f_t+\sigma_h\epsilon_h$로 초기화한다. 먼 horizon일수록 $\sigma_h$가 커진다.
2. **Single-step future prediction:** 현재·초기 미래 latent, robot state, language를 video DiT에 넣어 clean future latent $\hat F_t$를 한 번에 회귀한다. video loss는 VAE로 encode한 실제 미래와의 MSE다.
3. **K/V feature encoding:** 예측 미래와 현재를 video DiT에 다시 넣고, 중간층의 geometry-guided feature $Z_t^g$와 마지막층의 fine future feature $Z_t^f$만 뽑는다.
4. **Progressive action decoder:** coarse block은 $Z_t^g$로 전체 action chunk의 초안을 만들고, refine block은 $Z_t^f$를 보며 초안을 다시 전체 chunk로 보정한다. 두 block은 각각 regression loss를 받고 추론 때 직렬로 연결된다.
5. **비대칭 학습/추론:** 학습의 refine 입력은 ground-truth action에 작은 Gaussian noise를 더한 값이고, 추론에서는 coarse prediction을 넣는다. 즉 반복 denoising 없이 두 번의 직접 회귀로 끝낸다.

# 핵심 그림

![현재 관측을 horizon별 noisy future latent로 확장하고 video DiT의 중간·최종 feature가 coarse action과 refined action을 만드는 CPAR 구조](/papers/assets/vla/cpar-current-anchored-progressive-action-refinement/architecture.svg)

> Figure 3과 §3.1–3.3을 바탕으로 재구성. 출처: [arXiv HTML Figure 3 및 Method](https://arxiv.org/html/2612.35237v1#S3). 캡션: 현재 관측 anchor에서 한 번에 미래 latent를 예측하고, 계층적 video feature로 action을 coarse-to-fine 보정하는 CPAR 추론 흐름.
>
> 실제 로봇 장면보다 **single-step future와 2-block action refinement가 어디서 연결되는지**가 속도·견고성 기여를 가장 직접적으로 설명하므로 구조 그림을 골랐다. 입력 RGB·state·language는 VAE와 video DiT로 들어가며, 첫 pass는 미래를 예측하고 두 번째 pass는 action용 K/V를 뽑는다. 중간층은 장면 geometry로 coarse action을, 최종층은 세부 future dynamics로 refined chunk를 만든다. 학습 때는 실제 미래 latent와 noisy ground-truth action을 쓰지만 추론 때는 예측 미래와 coarse action을 사용한다.

# Experiments / Results

## 주요 실험 결과

| 평가 설정 / 지표 (단위, ↑/↓)         |  CPAR |        비교 기준 |               차이 | 출처              |
| ------------------------------------ | ----: | ---------------: | -----------------: | ----------------- |
| LIBERO 평균 성공률 (%, ↑)            |  98.1 |     FastWAM 97.6 |             +0.5%p | Table 1           |
| LIBERO-Plus 평균 성공률 (%, ↑)       |  78.2 |     FastWAM 51.5 |            +26.7%p | Table 1           |
| LIBERO-Pro 평균 성공률 (%, ↑)        |  50.3 |     FastWAM 42.7 |             +7.6%p | Table 2           |
| Franka Insert Tube OOD 성공률 (%, ↑) |  50.0 |   FasterWAM 25.0 |            +25.0%p | Figure 4 / §4.3.2 |
| A100 전체 latency (ms, ↓)            | 91.47 |   FastWAM 465.53 | -374.06 ms (5.09×) | Table 3           |
| A100 action latency (ms, ↓)          |  2.78 | FasterWAM 282.42 |         -279.64 ms | Table 3           |

LIBERO와 LIBERO-Plus는 같은 학습 protocol의 success rate라 직접 비교했다. 실제 Insert Tube 수치는 각 방법이 같은 OOD 설정에서 20회 평가된 결과다. latency는 단일 A100, $224\times448$ 관측, batch 1에서 10회 warm-up 뒤 50회 forward 평균이므로 다른 GPU 수치와 섞지 않았다. CPAR가 LIBERO-Pro의 position OOD에서 0.6%에 그친다는 점은 평균만으로 가려지는 약점이다.

# Limitations / Discussion

video DiT를 미래 예측과 K/V 추출에 두 번 실행하므로 91.47 ms 중 visual branch가 78.88 ms를 차지한다. 실제 로봇 평가는 한 종류의 단일 팔, 세 task, task당 OOD 20회로 제한적이다. LIBERO-Pro 평균 50.3%는 $\pi_{0.5}$ 53.3%보다 낮고 position perturbation은 거의 풀지 못한다. 학습 때 ground-truth future를 K/V encode하지만 추론 때 predicted future를 쓰는 간극도 남는다.

# 내가 이해한 핵심

WAM 가속에서 중요한 것은 미래를 완전히 제거하는 것이 아니라, **현재 장면과 연속적인 미래는 처음부터 거의 정답 근처에 있다**는 inductive bias를 써서 반복 생성 문제를 직접 회귀 문제로 바꾸는 것이다. action도 같은 방식으로 geometry 초안과 dynamics 보정으로 분리할 수 있다.

# 다음에 연결해서 읽을 논문

- [Fast-WAM](https://arxiv.org/abs/2603.16666): test-time 미래 상상을 제거한 직접 비교
- [FasterWAM](https://arxiv.org/abs/2608.04404): one-step 미래 feature를 반복 action denoising에 재사용하는 비교
- [DIDO](https://arxiv.org/abs/2609.15570): interaction supervision으로 one-step 미래를 distill하는 계열
- [$\Delta$ Flow Matching](https://arxiv.org/abs/2610.15794): history observation에서 denoising을 시작하는 인접 아이디어
