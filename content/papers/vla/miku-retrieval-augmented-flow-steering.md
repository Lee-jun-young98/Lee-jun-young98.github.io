---
title: "MIKU: Training-Free Adaptation via Retrieval-Augmented Flow Steering"
date: 2026-12-02
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto"
paper: "https://arxiv.org/abs/2612.00519"
code: ""
project: ""
thumbnail: "/papers/assets/vla/miku-retrieval-augmented-flow-steering/architecture.svg"
---

# 한 줄 요약

MIKU는 flow-matching VLA를 학습시키지 않고도 인간이 한 번 개입한 상태의 latent key와 이동 방향을 저장했다가 비슷한 실패 상태에서 sampling noise에 다시 써 넣어, 한 교정 episode만으로 LIBERO-plus 평균 성공률을 24%에서 68%로 높인다.

# 논문 정보

- 제목: MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering
- 저자: Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto
- 발표: 확인 필요 (arXiv v1, 2026-11-30)
- 링크: [arXiv](https://arxiv.org/abs/2612.00519) · [HTML](https://arxiv.org/html/2612.00519)
- 코드/프로젝트: 공개 확인 필요
- 키워드: flow-matching VLA, human intervention, retrieval memory, test-time steering, LIBERO-plus

# 핵심 아이디어

기존 Flow Control은 사람이 방향키로 현재 action chunk를 고칠 수 있지만 그 효과가 그 순간에만 남고, 재사용하려면 fine-tuning을 기다려야 한다. MIKU는 개입 시점의 VLA 중간 image-token hidden state를 key $\mathbf{k}_t$로 만들고 이동 단위벡터 $\mathbf{u}$와 함께 저장한다. 이후 매 replan에서 가장 가까운 key를 찾고, memory 자체의 nearest-neighbor 간격으로 정한 반경 $\tau$ 안에 있으면 해당 방향을 새 sampling noise의 첫 $L$개 translation 항에 기록한다. action expert의 weight는 전혀 바뀌지 않는다.

# VLA 관점에서 중요한 이유

이 논문은 deployment adaptation을 곧바로 weight update로 보지 않고 **교정을 빠른 episodic memory로 먼저 쓰고, 필요할 때 느린 fine-tuning으로 consolidation**하는 문제로 분리한다. 같은 한 episode를 쓸 때 MIKU 68%는 5,000-step fine-tuning과 같은 평균 성공률이며, 개입이 끝난 즉시 사용할 수 있다. 또한 retrieval된 action chunk 전체가 아니라 coarse translation 방향만 주입하므로 현재 관측에 맞는 나머지 동작은 frozen policy가 다시 생성한다.

# Robot / Embodied Setting

실험은 공개 $\pi_{0.5}$ LIBERO adapter를 동결하고 LIBERO-plus의 여섯 perturbation task에서 수행한다. 초기 joint pose, camera 위치, image noise, instruction paraphrase가 바뀐 bowl·butter·milk·book 조작을 포함한다. task별로 base policy가 실패한 10개 초기 상태를 한 명의 operator가 성공하도록 교정했고, episode당 방향 입력 중앙값은 3회, memory entry는 18–39개다. 각 조건은 교정 상태와 겹치지 않는 20개 초기 상태(한 task는 21개)에서 상태당 5 rollout으로 평가한다. 실제 로봇 실험은 아직 없다.

# Method

1. **Flow Control write:** 첫 $L=10$개 action의 translation noise를 $\sigma\mathbf{u}$로 덮고 rotation noise는 0으로 둔다. gripper와 나머지 action noise는 그대로라서 flow가 정책 분포 안의 교정 동작을 만든다.
2. **Memory key:** language model 8층의 image-token state를 camera별 $4\times4$ grid로 average pooling한 뒤 flatten, mean-centering, normalization한다. 개입한 replan에는 $(\mathbf{k}_t,\mathbf{u})$를 저장하고, 개입하지 않은 key도 반경 계산에는 쓴다.
3. **Recall:** cosine distance가 가장 가까운 intervention key를 찾고, 그 거리가 $\tau$ 이하일 때만 저장 방향을 noise에 다시 쓴다.
4. **Self-calibrated radius:** $\tau$는 교정 episode의 모든 key가 각자 가장 가까운 이웃까지 갖는 거리 중 최댓값이다. 별도 validation이나 threshold tuning은 없다.
5. **Optional consolidation:** 나중에 같은 corrected episode의 executed action으로 LoRA behavior cloning을 할 수 있지만, MIKU 자체는 gradient step이 없다.

아래 그림은 원 논문 Figure 1과 Equations 2–5를 바탕으로 직접 재구성했다. 한 번의 인간 교정이 어떻게 key–direction memory가 되고, 이후 관측에서 retrieval gate를 거쳐 frozen flow sampler를 바꾸는지 한 흐름으로 보여주기 때문에 선택했다.

# 핵심 그림

![인간 교정에서 latent key와 방향을 저장하고 가까운 상태에서 flow noise에 방향을 재주입하는 MIKU 구조](/papers/assets/vla/miku-retrieval-augmented-flow-steering/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 1 및 §III-B–D](https://arxiv.org/html/2612.00519#S3). 캡션: 교정 episode에서는 frozen VLA의 중간 visual latent와 operator 방향을 memory에 기록하고, 새 episode에서는 nearest key가 memory-derived radius 안일 때만 방향을 flow noise에 다시 쓴다.
>
> 입력은 multi-view image·proprioception·instruction과 필요 시 operator의 3D coarse direction이다. backbone layer-8 image token이 retrieval key가 되고, nearest-neighbor gate가 선택한 방향은 action expert의 첫 10개 translation noise에 주입되어 action chunk로 적분된다. 학습 흐름은 없고 추론 중 memory만 커진다는 점, 그리고 retrieved action을 그대로 실행하지 않고 현재 관측에 조건화된 flow가 동작을 완성한다는 점이 Retrieve-then-Steer와 다르다.

# Experiments / Results

## 주요 실험 결과

| 동일 LIBERO-plus protocol / 성공률 (%, ↑) |                         비교 기준 | MIKU |    차이 | 출처              |
| ----------------------------------------- | --------------------------------: | ---: | ------: | ----------------- |
| 6-task 평균, 교정 1 episode               |             frozen $\pi_{0.5}$ 24 |   68 | +44.0%p | Figure 1c / §IV-D |
| 6-task 평균, 교정 10 episodes             | Retrieve-then-Steer (rescaled) 32 |   77 | +45.0%p | Table I           |
| 6-task 평균, 교정 10 episodes             |          random recalled entry 63 |   77 | +14.0%p | §IV-C             |
| Camera-butter, 교정 10 episodes           |             frozen $\pi_{0.5}$ 39 |  100 | +61.0%p | Table I           |

교정 10개에서 고정 5,000-step fine-tuning은 84%, early-stopped FT는 74%, MIKU는 77%다. 따라서 MIKU가 충분한 학습을 항상 이긴다는 결론은 아니다. 중요한 비교는 한 episode에서 MIKU와 FT(5k)가 모두 68%인데 전자는 학습 지연이 없다는 점이다. random direction은 1 episode에서 29%에 그쳐, recall 시점에 아무 noise나 쓰는 것만으로 68%의 향상을 설명할 수 없다.

# Limitations / Discussion

결과는 하나의 $\pi_{0.5}$ adapter와 simulation benchmark에 한정된다. 반경을 가장 고립된 key 하나가 결정하므로 outlier가 memory 전체의 recall 범위를 넓힐 수 있고, 실제로 memory를 5개에서 10개 episode로 늘렸을 때 세 task의 성능이 떨어졌다. coarse translation만 교정하므로 회전·gripper·접촉 timing 오류에는 직접 대응하기 어렵다. fine-tuning 뒤 기존 memory를 그대로 얹으면 이미 학습된 방향을 중복 주입해 Robot-bowl 성능이 92%에서 25%로 붕괴한 사례도 있다. 실제 로봇 검증과 다른 flow VLA로의 일반화는 후속 단계다.

# 내가 이해한 핵심

MIKU의 핵심은 “교정을 학습 데이터로 쌓는다”가 아니라 “교정을 즉시 실행 가능한 작은 latent-indexed patch로 쓴다”는 데 있다. 정책을 다시 학습하기 전에도 실패가 반복되는 국소 상태만 빠르게 고칠 수 있고, recall이 없으면 frozen policy와 정확히 같아 변화의 원인을 분해하기 쉽다.

# 다음에 연결해서 읽을 논문

- [Flow Control](https://arxiv.org/abs/2606.10180): MIKU가 memory write operation으로 쓰는 noise-space 인간 조향
- [FlowDAgger](https://arxiv.org/abs/2607.08877): 인간 개입을 latent policy 학습으로 흡수하는 비교 경로
- [Retrieve-then-Steer](https://arxiv.org/abs/2605.02834): 성공 action retrieval로 flow sampler를 시작하는 가장 가까운 비교 방법
- [$\pi_{0.5}$](https://arxiv.org/abs/2504.16054): 평가에 사용된 flow-matching VLA 계열
