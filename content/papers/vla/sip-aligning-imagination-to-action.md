---
title: "SIP: Aligning Imagination to Action in World Action Models"
date: 2026-12-04
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Bofang Jia, Xinyang Song, Runxu He, Wei Xiao, Fengyin Ke, et al."
paper: "https://arxiv.org/abs/2612.06153"
code: "https://github.com/BofangJia/SIP"
project: "https://bofangjia.github.io/SIP/"
thumbnail: "/papers/assets/vla/sip-aligning-imagination-to-action/architecture.svg"
---

# 한 줄 요약

SIP는 성공 rollout에서 WAM이 스스로 상상했던 future latent만 world model의 flow-matching target으로 재학습하고 action expert는 동결해, Long-WAM의 실제 로봇 평균 성공률을 표준 63.75→85.00%(+21.25%p), 동적 조명 40.00→77.50%(+37.50%p)로 높인다.

# 논문 정보

- 제목: Aligning Imagination to Action: Self-Imagination Post-Training for World Action Models
- 저자: Bofang Jia, Xinyang Song, Runxu He, Wei Xiao, Fengyin Ke, Haichao Liu, Qi Zhang, Bairan Zhang, Zhenyu Wu, Peizhi Tang, Minghui Lin, Shizhe Zhang, Jingsong Liang, Jingbo Gao, Yuquan Xue, Yudong Lin, Wanhua Li, Ziwei Wang
- 발표: 확인 필요 (arXiv v1, 2026-12-03)
- 링크: [arXiv](https://arxiv.org/abs/2612.06153) · [PDF](https://arxiv.org/pdf/2612.06153)
- 코드/프로젝트: [프로젝트](https://bofangjia.github.io/SIP/) · [코드](https://github.com/BofangJia/SIP)
- 키워드: world action model, self-imagination, flow matching, rollout post-training, success-conditioned learning, inverse dynamics

# 핵심 아이디어

기존 WAM post-training은 rollout 뒤 실제로 관측된 frame에 world model을 맞춘다. 그러나 action expert가 실제로 실행한 행동은 그 전에 world model이 생성한 imagined future에서 decode되므로, 기록 관측과 닮는 것과 **action expert가 실행 가능한 미래를 상상하는 것**은 다르다. SIP는 성공 rollout의 imagined future latent를 그대로 저장하고, binary success label로 선택해 world model 자신의 native flow-matching objective로 다시 학습한다.

# VLA 관점에서 중요한 이유

WAM을 `world model → imagined future → inverse-dynamics action expert`로 볼 때 실패 원인을 action decoder보다 upstream imagination distribution에서 찾는다. 새로운 demonstration, reward model, critic, candidate ranking 없이 rollout당 1-bit success만 사용하고 action expert를 동결한다. 즉 post-training의 supervision target을 observation에서 **성공한 self-imagination**으로 바꾸는 최소 개입이다.

# Robot / Embodied Setting

simulation은 LIBERO 40 task, 10,030개 unseen variant의 LIBERO-Plus, RoboTwin 2.0 50개 bimanual task에서 7개 IDM-based WAM을 평가한다. 실제 실험은 dual-arm AgileX PiPER의 Nest Dolls, Fold Towel, Sweep Trash, Scrub Cup 네 task다. 각 base policy는 task당 100 demonstrations로 fine-tune하고, SIP는 task당 20 rollout 한 round와 rollout당 binary label 하나를 사용한다. 평가는 standard, object perturbation, dynamic colored lighting, OOD placement에서 task·조건당 20회다.

# Method

1. 현재 world model $p_{\psi_k}$가 context $c_t$에서 future latent $F_t$를 상상한다.
2. frozen action expert $q_\phi$가 $F_t$에서 action chunk $a_t$를 decode하고 환경에서 실행한다.
3. rollout 종료 시 binary success $y(\tau)$를 기록하되, 실제 관측은 다음 context에만 들어가며 학습 target으로 쓰지 않는다.
4. 성공 rollout의 imagined futures만 task-balanced empirical distribution으로 구성한다.
5. world model을 self-imagination flow-matching loss로 업데이트하고 action expert는 고정한다.
6. 새 policy를 다시 deploy하며 이 과정을 round별로 반복한다.

아래 그림은 원 논문 Figure 3을 선택했다. SIP의 핵심은 모델 architecture 자체보다 rollout에서 **어떤 latent를 저장하고 어떤 label로 선택해 어느 module을 업데이트하는지**에 있으므로 training loop가 가장 직접적인 설명도다.

# 핵심 그림

![World Action Model이 미래를 상상하고 frozen action expert로 행동한 뒤 성공 rollout의 imagined future만 골라 world model을 flow-matching으로 업데이트하는 SIP 구조](/papers/assets/vla/sip-aligning-imagination-to-action/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 3 및 §3](https://arxiv.org/pdf/2612.06153). 캡션: WAM rollout에서 imagined future와 binary result를 저장하고, 성공한 self-imagination만 world model의 target으로 사용하며 action expert는 동결한다.
>
> 입력은 observation·robot state·instruction context이고, world model이 future latent를, frozen inverse-dynamics expert가 action chunk를 만든다. 학습은 성공 rollout의 future latent에 대한 flow-matching으로 world model만 갱신하며, 추론 graph에는 critic이나 selector가 추가되지 않는다. recorded observation을 target으로 삼는 기존 post-training과 달리 실행 가능성이 이미 검증된 모델 자신의 imagination에 확률 질량을 옮긴다.

# Experiments / Results

## 주요 실험 결과

| 동일 protocol / 지표 (↑)                   | SIP 적용 | base model |     차이 | 출처               |
| ------------------------------------------ | -------: | ---------: | -------: | ------------------ |
| FastWAM-IDM LIBERO-Plus Total SR (%)       |    80.15 |      76.08 |  +4.07%p | Table 1            |
| FlowWAM RoboTwin 2.0 평균 SR (%)           |    93.51 |      91.79 |  +1.72%p | Table 2            |
| Long-WAM 실제 standard 평균 SR (%)         |    85.00 |      63.75 | +21.25%p | Table 8 / Figure 5 |
| Long-WAM 실제 dynamic lighting 평균 SR (%) |    77.50 |      40.00 | +37.50%p | Table 8 / Figure 5 |
| Long-WAM 실제 OOD placement 평균 SR (%)    |    68.75 |      50.00 | +18.75%p | Table 8 / Figure 5 |

LIBERO-Plus는 SIP가 standard LIBERO에서만 post-train된 뒤 10,030개 unseen variant에 zero-shot 평가된다. FastWAM-IDM ablation에서 같은 rollout의 recorded observation을 target으로 쓰면 76.08→68.49%(-7.59%p)지만 imagined future는 77.32%(+1.24%p)가 된다. 12-round 설정에서 모든 rollout의 future를 쓰면 78.99%, success label로 고르면 80.15%로 추가 +1.16%p다. 실제 Long-WAM은 네 조건 모두 개선되며 조건당 4 task×20 trials다.

# Limitations / Discussion

성공 rollout이 전혀 없는 task는 학습 target을 만들 수 없다. 실제 FastWAM-IDM은 Nest Dolls와 Scrub Cup에서 initial success가 0이라 SIP 후에도 0%로 남는다. simulation은 12 round×benchmark당 대규모 rollout이 필요하고, 실제 결과는 task당 20 post-training rollout·20 evaluation trial로 표본이 작다. 모든 base model이 IDM-based flow-matching WAM이라 다른 world-model/action interface로의 일반화는 확인되지 않았다. 성공 여부만으로는 안전성·힘·효율 같은 질적 차이도 구분하지 못한다.

# 내가 이해한 핵심

SIP는 "정답 future frame을 더 잘 복원하면 action도 좋아질 것"이라는 가정을 뒤집는다. WAM의 목적은 관측 예측 정확도가 아니라 **decoder가 행동으로 바꿀 수 있는 미래를 생성하는 것**이다. 성공한 self-sample을 likelihood target으로 삼으면 world model distribution을 action expert의 실행 가능 영역 쪽으로 직접 이동시킬 수 있다.

# 다음에 연결해서 읽을 논문

- [FastWAM 검색](https://arxiv.org/search/?query=FastWAM&searchtype=all): LIBERO 주 비교 backbone
- [Long-WAM 검색](https://arxiv.org/search/?query=Long-WAM&searchtype=all): 실제 로봇 및 RoboTwin 비교 backbone
- [InternW0](https://arxiv.org/abs/2607.17247): clean rollout만으로 randomized setting을 평가한 WAM
- [Rollback](https://arxiv.org/abs/2610.36068): world model의 실패 경험을 되감아 policy를 개선하는 다른 post-training 관점
