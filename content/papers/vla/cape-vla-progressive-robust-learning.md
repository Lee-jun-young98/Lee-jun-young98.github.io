---
title: "CAPE-VLA: Progressive Robust Learning for Continuous-Action VLAs"
date: 2026-12-15
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Dakai Wang, Shuanghao Bai, Lei Xing, Haoran Zhang, Wanqi Zhou, Yicong He, Badong Chen"
paper: "https://arxiv.org/abs/2612.21666"
code: "https://github.com/Cognition2Action-Lab/CAPE-VLA"
project: "https://cognition2action-lab.github.io/CAPE-VLA/"
thumbnail: "/papers/assets/vla/cape-vla-progressive-robust-learning/architecture.svg"
---

# 한 줄 요약

CAPE-VLA는 action chunk 위치별 correntropy loss와 clean→atomic→compositional→recovery curriculum을 결합해, Qwen-$\pi_0$의 LIBERO medium atomic perturbation 평균 성공률을 33.3%에서 86.0%로 높이고 clean 성공률 96.8%를 유지한다.

# 논문 정보

- 제목: CAPE-VLA: Correntropy-Based Progressive Robust Learning for Continuous-Action VLA Models
- 저자: Dakai Wang, Shuanghao Bai, Lei Xing, Haoran Zhang, Wanqi Zhou, Yicong He, Badong Chen
- 발표: 확인 필요 (arXiv v1, 2026-12-14)
- 링크: [arXiv](https://arxiv.org/abs/2612.21666) · [HTML](https://arxiv.org/html/2612.21666)
- 코드/프로젝트: [GitHub](https://github.com/Cognition2Action-Lab/CAPE-VLA) · [프로젝트 페이지](https://cognition2action-lab.github.io/CAPE-VLA/)
- 키워드: robust VLA, correntropy, action chunk, perturbation curriculum, continuous control

# 핵심 아이디어

deployment perturbation은 observation·action·environment 여러 channel에서 발생하고 큰 action residual을 만든다. MSE는 residual이 클수록 gradient가 선형으로 커져 극단값이 학습을 지배할 수 있다. CAPE-VLA는 action chunk 전체에 loss 하나를 적용하지 않고 각 time position residual에 Gaussian-kernel correntropy weight를 따로 준다. 동시에 perturbation 노출을 clean behavior acquisition, atomic adaptation, compositional adaptation, clean-dominant recovery 순으로 조절한다.

# VLA 관점에서 중요한 이유

강건 VLA를 별도 inference-time safety module이나 architecture 변경이 아니라 **학습 objective와 data schedule의 결합**으로 다룬다. Transformer regression, diffusion noise prediction, flow-matching velocity prediction 모두에서 action을 복원한 뒤 같은 residual-space objective를 적용할 수 있다. nominal skill을 먼저 확보하고 복합 교란을 점진적으로 노출한 뒤 clean distribution으로 되돌리는 과정이 실제 deployment robustness와 clean performance의 trade-off를 명시적으로 관리한다.

# Robot / Embodied Setting

Simulation은 LIBERO-Spatial/Object/Goal/Long 네 suite에서 observation 4종, action 4종, environment 2종의 atomic perturbation과 7개 composition, 6개 held-out perturbation을 평가한다. 주 결과는 Qwen-$\pi_0$ backbone이며 작은 Transformer와 diffusion policy에도 objective를 적용한다. 실제 환경은 Kinova Gen3 + Robotiq 2F-85 + OV5640 RGB camera로 네 manipulation tasks를 수행한다. task마다 15 Hz demonstration 100개를 쓰고, 4 perturbations × 4 tasks × 조건당 12회로 method당 192 physical rollouts를 평가한다.

# Method

1. **Action-Chunk MCC(AC-MCC):** chunk position $h$의 dimension-normalized residual $e_h$에 $\rho_\sigma(e_h)=1-\exp(-\lVert e_h\rVert^2/(2\sigma^2))$를 적용한다. 작은 residual은 MSE처럼 학습하고 큰 residual의 influence는 0으로 줄인다.
2. **Position-wise weighting:** 한 위치의 극단 residual이 chunk 전체 weight를 낮추지 않도록 각 position을 독립적으로 가중한다. diffusion/flow matching은 예측 noise·velocity에서 action을 복원한 뒤 residual을 계산한다.
3. **Structured Robust Curriculum Training(SRCT):** clean acquisition → 단일 channel atomic perturbation → cross-channel composition → clean-dominant recovery로 진행한다. 마지막 단계에도 약한 composition 일부를 남겨 robustness를 보존한다.
4. **학습-추론 분리:** perturbation sampler와 AC-MCC는 training에만 쓰며 deployment architecture와 inference cost는 바꾸지 않는다.

아래 그림을 고른 이유는 SRCT가 “어떤 data를 언제 보여 주는가”를, AC-MCC가 “각 action residual을 얼마나 학습하는가”를 담당하는 두 축을 한눈에 연결하기 때문이다.

# 핵심 그림

![Clean, atomic, compositional, recovery 단계의 perturbation curriculum과 위치별 correntropy weighting을 결합한 CAPE-VLA 학습 구조](/papers/assets/vla/cape-vla-progressive-robust-learning/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2 및 §3–4](https://arxiv.org/html/2612.21666#S4). 캡션: SRCT는 perturbation 노출 확률과 복잡도를 단계적으로 조절하고, AC-MCC는 VLA가 낸 action chunk의 각 위치 residual을 크기에 따라 독립 가중한다.
>
> 입력은 visual observation·language instruction과 observation/action/environment perturbation이다. VLA backbone은 continuous action chunk를 예측하고, AC-MCC는 작은 오차는 quadratic하게, 극단 오차는 낮은 influence로 학습한다. 추론 시에는 perturbation generator와 loss가 제거되어 원래 VLA만 실행된다. 단순 augmentation과 달리 노출 schedule과 residual influence를 함께 제어하는 것이 핵심이다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                              | CAPE-VLA |                       비교 기준 |    차이 | 출처           |
| -------------------------------------------------------------- | -------: | ------------------------------: | ------: | -------------- |
| LIBERO 10 medium atomic perturbations 평균 TSR (%, ↑)          |     86.0 | clean-trained Qwen-$\pi_0$ 33.3 | +52.7%p | Table 4        |
| LIBERO 7 low compositional perturbations 평균 TSR (%, ↑)       |     94.0 |                   baseline 39.9 | +54.1%p | Table 5        |
| LIBERO 6 low held-out perturbations 평균 TSR (%, ↑)            |     85.2 |                   baseline 59.3 | +25.9%p | Table 6        |
| LIBERO-Long, medium object occlusion TSR (%, ↑)                |     85.0 |                    baseline 0.0 | +85.0%p | Table 4        |
| Kinova 4 tasks × 4 perturbations, 192 rollouts 평균 TSR (%, ↑) |     65.6 |                   baseline 26.6 | +39.0%p | Fig. 6 / S1    |
| LIBERO clean TSR (%, ↑)                                        |     96.8 |          AC-MCC clean-only 97.2 |  -0.4%p | 본문 / Table 3 |

simulation의 평균은 서로 같은 severity와 suite 조건에서 비교했다. 가장 큰 이득은 observation/environment channel이며, held-out action calibration bias·constant offset의 평균은 64.3%에서 66.9%로 +2.6%p에 그쳐 persistent control error에는 여전히 약하다. 실제 robot은 모든 16 task–perturbation pair에서 개선되지만 method당 192회, 각 pair 12회로 표본이 작다.

# Limitations / Discussion

학습 때 perturbation 종류와 severity를 정의해야 하며, held-out 결과도 시각·조명 변화에는 강하지만 지속적인 action calibration error에는 이득이 작다. 실제 평가는 한 arm·camera 구성과 네 tabletop tasks에 한정된다. 동일 compute budget을 사용하지만 SRCT는 여러 stage와 perturbation rendering을 요구해 총 data pipeline 복잡도가 커진다. clean TSR 96.8%는 유지되지만 AC-MCC-only의 97.2%보다 0.4%p 낮고, 실험의 confidence interval이나 real-world 통계적 유의성은 보고되지 않는다.

# 내가 이해한 핵심

CAPE-VLA는 robustness를 “어려운 augmentation을 더 많이 넣기”로만 보지 않는다. **학습 초기에 nominal mapping을 보호하고, 어려운 sample이 들어왔을 때도 큰 residual 하나가 chunk 전체 update를 지배하지 않게 하는 것**이 핵심이다. curriculum이 exposure를, correntropy가 influence를 제어하는 짝이다.

# 다음에 연결해서 읽을 논문

- [STRONG-VLA](https://arxiv.org/search/?query=STRONG-VLA&searchtype=all): progressive perturbation post-training 비교축
- [Qwen-$\pi_0$](https://arxiv.org/search/?query=Qwen+pi0+VLA&searchtype=all): 대규모 flow-matching backbone
- [Diffusion Policy](https://arxiv.org/abs/2303.04137): noise-prediction residual에 AC-MCC를 적용하는 기반
- [LIBERO](https://arxiv.org/abs/2306.03310): simulation robustness 평가에 사용한 benchmark
