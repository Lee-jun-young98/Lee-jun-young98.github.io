---
title: "FocalRoute: Task-Conditioned Visual Token Routing for VLAs"
date: 2026-12-13
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Shenli Zheng, Yu Zhong, Jiacheng Yang, Rongyu Zhang, Zhou Fang, Enyu Li, Peiwen Lin, Chuang Wang, Yuan Du, Yijiang Liu, Li Du"
paper: "https://arxiv.org/abs/2612.16444"
code: "https://github.com/leoboynju/focalroute"
project: ""
thumbnail: "/papers/assets/vla/focalroute-task-conditioned-visual-token-routing/architecture.svg"
---

# 한 줄 요약

FocalRoute는 여러 camera의 visual token을 instruction에 따라 공동 선택하면서 선택되지 않은 문맥은 소수 aggregate token으로 보존해, pi0.5의 LIBERO 성공률 97.0%를 97.05%로 유지하면서 RTX 4090 추론을 27.39 ms에서 16.76 ms로 줄인다.

# 논문 정보

- 제목: FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models
- 저자: Shenli Zheng, Yu Zhong, Jiacheng Yang, Rongyu Zhang, Zhou Fang, Enyu Li, Peiwen Lin, Chuang Wang, Yuan Du, Yijiang Liu, Li Du
- 발표: 확인 필요 (arXiv v1, 2026-12-10)
- 링크: [arXiv](https://arxiv.org/abs/2612.16444) · [HTML](https://arxiv.org/html/2612.16444)
- 코드/프로젝트: [GitHub](https://github.com/leoboynju/focalroute)
- 키워드: visual token compression, cross-view routing, semantic supervision, pi0.5, GR00T N1.6, edge inference

# 핵심 아이디어

고정 camera quota나 attention magnitude로 token을 줄이면 grasp 직전의 wrist detail과 이동 중의 scene context 중 하나를 놓치기 쉽다. FocalRoute는 object·goal·gripper·arm을 sparse frame에서 grounding/segmentation해 selector supervision과 selection budget을 정한다. 실행 시에는 모든 camera token을 하나의 pool로 보고 instruction-conditioned score가 높은 token을 원래 위치 정보와 함께 보존한다. 동시에 aggregator가 전체 token의 weighted mixture를 만들어 선택 밖의 문맥도 압축한다.

# VLA 관점에서 중요한 이유

이 방법은 “중요한 patch만 남기기”와 “전체 장면을 압축하기”를 경쟁 관계가 아니라 두 병렬 경로로 만든다. 특히 camera마다 token 수를 고정하지 않고 전체 budget을 공유하므로, task phase에 따라 scene view에서 wrist view로 detail을 옮길 수 있다. visual encoder 뒤에서 prefix 길이를 줄여 VLA의 가장 큰 latency 병목인 language backbone을 직접 줄이면서 action denoising step과 image resolution은 유지한다.

# Robot / Embodied Setting

simulation은 pi0.5 기반 LIBERO 40 tasks에서 task당 50 initial states, 총 2,000 episodes를 평가하고, LIBERO-Plus 10,030 perturbation cases로 robustness를 본다. 실제 환경은 AgileX NERO arm의 cup placement·plush placement·object sorting과 AGIBOT A3 Ultra humanoid의 self-charging이다. hardware latency는 RTX 4090과 Jetson AGX Orin에서 5-step denoising 조건으로 측정한다.

# Method

1. **Offline semantic annotation:** 매 8번째 demonstration frame에서 Qwen3-VL-8B가 object·goal·gripper·arm box를 찾고 SAM ViT-H가 mask를 만든다. role별 면적을 정규화한 token score로 sparse positive target과 selection budget을 calibration한다.
2. **Cross-view selector:** instruction token과 visual token의 score를 계산한 뒤 모든 view를 합친 top-$N_{sel}$을 고른다. view별 quota가 없어 현재 단계에 필요한 camera로 budget을 이동할 수 있다.
3. **Instruction-conditioned aggregator:** learned query가 모든 valid token을 weighted aggregation해 $N_{agg}$ context token을 만든다. 선택 token은 local detail, aggregate token은 선택 밖의 broad context를 담당한다.
4. **Joint policy training:** compressed prefix $[N_{sel}+N_{agg}]$를 pi0.5 또는 GR00T에 넣고 action loss로 router와 language/action backend를 함께 학습한다. pi0.5에서는 $\mathcal L=\mathcal L_{flow}+\lambda(k)\mathcal L_{sel}$이며 semantic loss는 학습 전반부에만 켠다.

아래 그림을 고른 이유는 offline label 생성과 online selector/aggregator가 분리되어 있으면서도 최종 VLA prefix에서 다시 합쳐지는 전체 구조를 가장 직접적으로 보여 주기 때문이다.

# 핵심 그림

![희소 semantic annotation으로 budget을 정하고 여러 camera token을 선택 및 집계해 VLA action expert로 보내는 FocalRoute 구조](/papers/assets/vla/focalroute-task-conditioned-visual-token-routing/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2 및 §3.1–3.4](https://arxiv.org/html/2612.16444#S3). 캡션: offline Qwen3-VL/SAM mask는 selector target과 budget만 만들며, deployment에서는 instruction-conditioned selector가 여러 view의 detail token을 공동 선택하고 aggregator가 전체 view의 context token을 만든다.
>
> 입력은 multi-view RGB와 instruction이다. 학습 전용 위 경로는 sparse semantic supervision을 만들고, 추론 경로는 visual encoder 뒤의 token pool을 selector와 aggregator에 병렬로 보낸다. 두 출력은 짧은 visual prefix로 합쳐져 VLA backbone과 action expert를 통과한다. 기존 fixed-per-view pruning과 달리 선택 token 수가 camera 사이를 이동하고, 선택되지 않은 영역도 aggregate token을 통해 남는 것이 핵심이다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                | FocalRoute |                     비교 기준 |              차이 | 출처       |
| ------------------------------------------------ | ---------: | ----------------------------: | ----------------: | ---------- |
| LIBERO 2,000 episodes, 성공률 (%, ↑), 128 tokens |      97.05 | dense pi0.5, 512 tokens 97.00 |           +0.05%p | Table 1    |
| LIBERO, 성공률 (%, ↑), 64-token 동일 budget      |      95.60 |                 VLA-ACL 93.40 |           +2.20%p | Table 1    |
| RTX 4090, end-to-end latency (ms, ↓), 128 tokens |      16.76 |             dense pi0.5 27.39 | -10.63 ms (1.63x) | Table 1, 7 |
| Jetson AGX Orin, latency (ms, ↓), 64 tokens      |      77.57 |            dense pi0.5 153.27 | -75.70 ms (1.98x) | Table 7    |
| A3 Ultra self-charging, 성공률 (%, ↑)            |       86.0 |               GR00T N1.6 80.0 |            +6.0%p | Table 4    |

LIBERO-Plus에서는 128-token FocalRoute가 82.12%로 동일 budget VLA-ACL 81.81%보다 +0.31%p이지만 dense pi0.5 83.98%보다는 -1.86%p다. camera perturbation은 VLA-ACL보다 +7.19%p, noise는 +5.19%p 높지만 robot·language·light·background·layout에서는 모두 뒤져 robustness 개선이 균일하지 않다. NERO 실제 3-task 평균은 dense와 같은 72.67%이며 latency만 39.20→27.44 ms로 감소한다.

# Limitations / Discussion

offline annotation에 Qwen3-VL-8B와 SAM ViT-H가 필요하고, 34,918 observations의 sparse mask 생성 비용은 runtime latency에 포함되지 않는다. router와 full language/action backend를 함께 fine-tune하므로 완전한 training-free plug-in이 아니다. visual encoder 비용은 그대로여서 token을 128에서 64로 다시 반감해도 전체 latency 이득은 작다. 실제 실험의 trial 수와 confidence interval이 본문 표에 제시되지 않았고, LIBERO-Plus 일부 perturbation에서는 dense와 동일-budget baseline보다 낮다.

# 내가 이해한 핵심

visual compression의 핵심은 token을 얼마나 많이 지우느냐가 아니라 **어떤 정보는 원형으로 남기고 어떤 정보는 요약해도 되는지**를 분리하는 것이다. FocalRoute는 local manipulation detail에는 discrete selection을, 주변 문맥에는 learned aggregation을 배정하고, 그 비율을 전체 camera budget 안에서 유지한다.

# 다음에 연결해서 읽을 논문

- [VLA-ACL](https://arxiv.org/search/?query=VLA-ACL&searchtype=all): frozen policy의 action consistency로 token scorer를 학습하는 동일-budget baseline
- [Think Proprioceptively](https://arxiv.org/search/?query=Think+Proprioceptively+VLA&searchtype=all): proprioception으로 visual token selection을 조절하는 방법
- [FRAM](https://arxiv.org/abs/2609.30965): trajectory-guided feature selection으로 작은 manipulation policy를 만드는 접근
- [ActPrune](https://arxiv.org/abs/2611.08827): action-grounded signal을 visual encoder 이전 pruning에 쓰는 비교축
