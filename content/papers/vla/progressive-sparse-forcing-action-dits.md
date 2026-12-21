---
title: "Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs"
date: 2026-12-21
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
  - "World-Action Model"
  - "Sparse Attention"
venue: "ICLR 2027"
authors: "Hua Hu, Zikang Zhou, Chengtai Cao, Peiliang Li, Xiaozhi Chen, Jianping Wang"
paper: "https://arxiv.org/abs/2612.30683"
code: "https://github.com/ZYT-AIM/PSF"
project: ""
thumbnail: "/papers/assets/vla/progressive-sparse-forcing-action-dits/architecture.svg"
---

# 한 줄 요약

Progressive Sparse Forcing(PSF)은 Action DiT의 깊은 층으로 갈수록 world visual token을 단계적으로 줄이고 현재 action feature로 필요한 token을 선택해 WAM의 OOD 강건성과 계산 효율을 함께 높인다.

# 논문 정보

- 제목: Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs
- 저자: Hua Hu, Zikang Zhou, Chengtai Cao, Peiliang Li, Xiaozhi Chen, Jianping Wang
- 발표: ICLR 2027 (arXiv 공식 comments에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.30683), [HTML](https://arxiv.org/html/2612.30683v1)
- 코드/프로젝트: [GitHub](https://github.com/ZYT-AIM/PSF)
- 키워드: world-action model, Action DiT, sparse attention, visual routing, LIBERO-Plus

# 핵심 아이디어

기존 WAM은 모든 Action DiT layer에서 noisy action token이 전체 world context를 본다. 저자 분석에서는 깊은 층의 attention이 task phase와 무관하게 비슷해지고, 조작 물체 대신 로봇 베이스나 테이블 경계 같은 정적 영역에 머무르는 현상이 나타났다.

PSF는 얕은 층에서는 전체 문맥을 유지하되 깊어질수록 visual token retention을 0.8→0.6→0.4로 줄인다. 각 boundary에서 Depth-Adaptive Action-World Router(DAAR)가 현재 action/world feature로 relevance를 계산해 top-$K$ token을 고른다. 선택 score는 sparse attention logit bias로도 주입되어 routing과 denoising이 원래 flow-matching objective로 end-to-end 학습된다.

# VLA 관점에서 중요한 이유

PSF는 world prediction을 더 크게 만드는 대신 action branch가 world context를 **어떻게 읽는지**를 바꾼다. action과 무관한 visual token을 계속 노출하는 것이 오히려 깊은 층의 grounding을 흐릴 수 있다는 문제를 제기한다. 같은 모듈을 FastWAM, IDM-WAM, JD-WAM에 적용하고 manipulation과 driving 모두에서 검증해 특정 conditioning layout에 종속되지 않는다는 점도 중요하다.

# Robot / Embodied Setting

- 로봇 조작: LIBERO closed-loop, LIBERO-Plus 7개 OOD perturbation 축
- WAM layouts: first-frame FastWAM, inverse-dynamics IDM-WAM, joint-denoising JD-WAM
- backbone: pretrained Wan2.2-5B 기반 video DiT + Action DiT, T5 language features
- 평가: LIBERO 태스크당 50 trials, 독립 seed 3개; LIBERO-Plus checkpoint당 10,030 episodes
- 자율주행: PhysicalAI-Autonomous-Vehicles 4K/20K/100K clips, 3초·4초 ADE/FDE

# Method

앞부분 Action DiT는 전체 visual context로 coarse grounding을 형성한다. boundary layer $\{10,20,25\}$에서 DAAR가 action query와 world key를 낮은 차원 routing space로 투영해 relevance를 계산한다. 각 단계는 후보 visual token의 $\{0.8,0.6,0.4\}$만 남기며 제거된 token은 뒤에서 다시 보지 않는다.

선택 token과 score bias는 sparse action-to-world attention에 들어간다. 학습 objective, DiT 깊이, hidden dimension, tokenizer, language encoder, action horizon은 dense baseline과 같다. attention 비용은 $\mathcal{O}(N_a|V_c|)$에서 $\mathcal{O}(N_aK)$로 바뀐다.

아래 그림은 원 논문 Figure 2와 Appendix C/D의 3-stage schedule을 재구성했다. PSF의 핵심이 최종 heatmap보다 layer depth에 따라 token visibility가 어떻게 변하는지에 있어 구조 그림을 골랐다.

# 핵심 그림

![전체 시각 토큰에서 시작해 DAAR가 깊은 Action DiT 층마다 80%, 60%, 40%로 토큰을 줄이는 PSF 구조](/papers/assets/vla/progressive-sparse-forcing-action-dits/architecture.svg)

> 그림 1. Progressive Sparse Forcing의 3-stage routing 파이프라인. 원 논문 [Figure 2](https://arxiv.org/html/2612.30683v1#S3.F2), §3, Appendix D를 바탕으로 재구성. world token과 noisy action token이 얕은 층에서는 dense attention으로 결합되고 layer 10/20/25의 DAAR가 각각 80%/60%/40%만 깊은 층으로 전달한다.

학습과 추론은 같은 routing을 쓴다. DAAR 선택은 별도 token label이 아니라 action denoising loss의 gradient로 학습되며, score bias가 어떤 token을 남길지와 얼마나 강하게 볼지를 연결한다. 세 WAM layout은 world token 출처가 다르지만 PSF가 Action DiT에 개입하는 위치는 같다.

# Experiments / Results

FastWAM+PSF는 LIBERO 평균을 96.3%에서 97.3%, LIBERO-Plus를 51.4%에서 58.9%로 높였다. Camera OOD는 18.3%에서 35.9%로 17.6%p 증가했다. 동일 progressive schedule의 random top-$K$는 LIBERO-Plus 54.1%, constant sparsity는 52.7%였지만 전체 PSF는 62.4%여서 단순 pruning만으로는 결과를 설명하기 어렵다.

## 주요 실험 결과

| 평가 설정 / 지표 (단위, ↑/↓)              |   PSF | dense baseline |            차이 | 출처    |
| ----------------------------------------- | ----: | -------------: | --------------: | ------- |
| FastWAM, LIBERO 전체 성공률 (%, ↑)        |  97.3 |           96.3 |          +1.0%p | Table 1 |
| FastWAM, LIBERO-Plus 전체 성공률 (%, ↑)   |  58.9 |           51.4 |          +7.5%p | Table 4 |
| FastWAM, LIBERO-Plus Camera 성공률 (%, ↑) |  35.9 |           18.3 |         +17.6%p | Table 4 |
| DriveWAM, 4초 ADE (m, ↓), 100K clips      |  0.79 |           0.84 | -0.05 m (-6.0%) | Table 2 |
| 1440p×1 action forward p50 (ms, ↓)        | 129.9 |          184.5 | -54.6 ms, 1.42× | Table 6 |

수치와 조건은 원 논문 [Tables 1, 2, 4, 6](https://arxiv.org/html/2612.30683v1#S4.T1)에서 직접 대조했다. LIBERO 값은 동일 baseline/PSF 쌍의 세 seed 평균이고 LIBERO-Plus는 추가 학습 없는 zero-shot 평가다. 480p×1에서는 routing overhead로 96.7→106.8 ms로 느려지므로 고해상도 속도 향상을 모든 설정에 일반화하면 안 된다.

# Limitations / Discussion

이득은 visual token 수가 많을수록 커지고 저해상도에서는 router overhead가 더 클 수 있다. retention schedule과 boundary는 고정 hyperparameter라 새 backbone·센서에서 재조정이 필요하다. attention/routing score가 원인적 중요성과 항상 같지는 않으며, 실제 로봇 하드웨어 실험 없이 LIBERO와 자율주행 trajectory prediction에 집중한다. ICLR 2027은 arXiv comments로 확인했지만 최종 proceedings 링크는 아직 확인 필요하다.

# 내가 이해한 핵심

PSF는 WAM이 world를 더 많이 보는 것이 항상 좋은가를 묻고, action denoising이 진행될수록 필요한 세계 정보만 남기는 편이 낫다고 답한다. 중요한 것은 pruning 자체보다 action feature가 선택을 주도하고 깊이에 따라 선택 압력을 높이는 방식이다.

# 다음에 연결해서 읽을 논문

- FastWAM: first-frame conditioned WAM baseline
- Lingbot-VA / IDM-WAM: future-state inverse-dynamics conditioning
- DreamZero / JD-WAM: video-action joint denoising
- LIBERO-Plus: VLA OOD robustness benchmark
