---
title: "Next-WAM: Any-to-any World Action Model for Robotic Manipulation"
date: 2026-12-06
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang, Ryan Ji, Shuo Jiang, Runwei Guan, Peiwen Sun, Fei Zhou, et al."
paper: "https://arxiv.org/abs/2612.05971"
code: ""
project: ""
thumbnail: "/papers/assets/vla/next-wam-any-to-any-world-action-model/architecture.svg"
---

# 한 줄 요약

Next-WAM은 언어 이해·미래 이미지 생성·연속 행동을 세 개의 전용 Transformer expert와 masked joint attention으로 통합해, 추가 embodied pretraining 없이 LIBERO-Plus 72.5%로 Fast-WAM보다 21.0%p 높은 성공률을 기록한다.

# 논문 정보

- 제목: Next-WAM: Any-to-any World Action Model for Robotic Manipulation
- 저자: Dongming Wu, Xilin He, Yijia Fan, Hangjian Ye, Jiaxu Wang, Ryan Ji, Shuo Jiang, Runwei Guan, Peiwen Sun, Fei Zhou, Chuang Yu, Mingxing Wen, Xiangyu Yue
- 발표: 확인 필요 (arXiv v1, 2026-12-03)
- 링크: [arXiv](https://arxiv.org/abs/2612.05971) · [HTML](https://arxiv.org/html/2612.05971)
- 코드/프로젝트: 코드와 checkpoint는 공개 예정이며 현재 URL은 확인 필요
- 키워드: world-action model, any-to-any, mixture of transformers, text reasoning, future imagination, flow matching

# 핵심 아이디어

text·image/video·robot state/action을 한 모델의 입출력으로 다루되, 서로 다른 표현 요구를 완전히 공유하지 않는다. understanding, generation, action expert가 각자 Q/K/V projection과 FFN을 갖고 structured joint attention으로 정보만 교환한다. 학습에서는 future-image와 action에 독립적인 flow-matching loss를 주고 text reasoning도 공동 학습하지만, action token이 future-image latent를 보지 못하게 mask해 미래 이미지 **생성 없이도** visual prediction supervision의 이득을 행동 표현에 남긴다.

# VLA 관점에서 중요한 이유

VLA의 semantic reasoning과 WAM의 dynamics supervision을 단순 auxiliary head가 아니라 세 expert 사이의 token visibility 문제로 정식화한다. 특히 action stream이 instruction·reasoning·현재 image latent는 보되 future latent는 보지 않는 설계는 학습 시 privileged future leakage와 배포 시 generation 비용을 동시에 피한다. `<Reason>`/`<Act>` control token으로 subtask를 필요할 때만 갱신하고 여러 action call 동안 유지하는 방식은 language plan과 고주파 control의 시간척도도 분리한다.

# Robot / Embodied Setting

시뮬레이션은 LIBERO의 Spatial/Object/Goal/Long 각 10개 task를 task당 50 rollout으로 평가하고, 같은 checkpoint를 추가 적응 없이 LIBERO-Plus 7종 perturbation에 전이한다. 실제 평가는 egocentric camera 1대와 wrist camera 2대를 갖춘 dual-arm mobile robot에서 Conditional Object Grasping과 Coke Restocking을 수행한다. 후자는 목표 캔 수를 읽고 여러 action cycle에 걸쳐 현재 개수를 추적한 뒤 정지해야 한다. 각 조건은 10회 평가한다.

# Method

1. **Token groups:** instruction·visual history·reasoning은 understanding expert, VAE image latent와 noisy future latent는 generation expert, proprioception과 noisy action chunk는 action expert로 보낸다.
2. **Mixture-of-Transformers:** 세 expert는 disjoint projection/FFN을 쓰되 하나의 masked joint-attention 연산으로 cross-modal 정보를 교환한다.
3. **미래 누출 차단:** action query는 language/reasoning, 현재-image latent, action chunk를 볼 수 있지만 future-image latent는 볼 수 없다. generation/understanding stream도 action token을 보지 않는다.
4. **공동 학습:** generation과 action expert는 각각 future latent와 action chunk에 conditional flow matching을 적용하고, understanding expert는 subtask text를 autoregressive loss로 학습한다.
5. **Reason & Act:** policy가 `<Reason>`을 내면 새 subtask를 생성하고 `<Act>`를 내면 유지 중인 subtask에 조건화해 action chunk를 만든다.
6. **폐루프 추론:** 10-step flow integration으로 chunk를 만들고 prefix만 실행한 뒤 새 observation에서 replanning한다. context KV cache와 CUDA Graph를 사용하며 future image는 생성하지 않는다.

아래 그림은 원 논문 Figure 2와 Figure 3을 합친 **세 expert architecture와 visibility 흐름**을 선택했다. 성능의 핵심이 모달리티를 모두 생성할 수 있다는 사실보다, expert별 파라미터 분리와 future-to-action attention 차단에 있기 때문이다.

# 핵심 그림

![언어 이해, 미래 이미지 생성, 연속 행동 expert가 structured joint attention으로 정보를 교환하되 action이 미래 latent를 보지 않는 Next-WAM 구조](/papers/assets/vla/next-wam-any-to-any-world-action-model/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2–3, §3.2–3.3](https://arxiv.org/html/2612.05971#S3). 캡션: understanding·generation·action expert가 각각 전용 Q/K/V와 FFN을 사용하고, action stream은 language/reasoning·현재 image·action token만 읽으며 future-image latent는 mask한다.
>
> 입력은 instruction, visual history/current multi-view image, proprioception이다. 학습에서는 text CE와 image/action flow-matching loss가 세 expert를 공동 최적화한다. 추론에서는 `<Reason>`이 subtask를 갱신하고 `<Act>`가 continuous action chunk를 생성하며, future-image branch는 실행하지 않는다. fully shared VLA/WAM과 달리 expert specialization으로 task interference를 줄이면서 joint attention으로 semantic·visual context를 행동에 전달한다.

# Experiments / Results

## 주요 실험 결과

| 동일 protocol / 성공률 (%, ↑)                    | Next-WAM |     비교 기준 |    차이 | 출처    |
| ------------------------------------------------ | -------: | ------------: | ------: | ------- |
| LIBERO-Plus overall, LIBERO checkpoint zero-shot |     72.5 | Fast-WAM 51.5 | +21.0%p | Table 2 |
| LIBERO-Plus camera perturbation                  |     63.6 | Fast-WAM 16.4 | +47.2%p | Table 2 |
| LIBERO-Plus sensor noise                         |     73.3 | Fast-WAM 37.7 | +35.6%p | Table 2 |
| LIBERO 4-suite average                           |     98.4 | Fast-WAM 97.6 |  +0.8%p | Table 3 |
| LIBERO Long                                      |     97.0 | Fast-WAM 95.2 |  +1.8%p | Table 3 |

Next-WAM과 Fast-WAM은 둘 다 LIBERO 실험에서 추가 embodied pretraining을 쓰지 않는 비교선이다. Next-WAM은 Lance-3B에서 초기화하고 약 382M parameter action expert를 붙여 LIBERO demonstration만 10 epoch 학습한다. LIBERO-Plus는 해당 checkpoint를 fine-tuning 없이 직접 평가한다. 실제 로봇 Figure 4에서 Next-WAM은 text-output $\pi_{0.5}$보다 Conditional Object Grasping +5%p, Coke Restocking +10%p라고 보고하지만 세부 원시 성공 횟수가 본문 표에 없어 위 접근 가능한 수치 표에는 넣지 않았다.

# Limitations / Discussion

"추가 embodied pretraining 없음"은 전체 모델이 무사전학습이라는 뜻이 아니다. visual-language/generation backbone은 pretrained Lance-3B에서 시작한다. visual history를 추가한 실험은 현재 frame만 쓴 98.4%보다 오히려 97.4%로 낮아, history 활용이 아직 일관되게 검증되지 않았다. 실제 평가는 두 task family와 조건당 10회로 작고, 코드·checkpoint는 논문 시점에 공개 예정이다. 세 expert를 모두 공동 최적화하는 학습 비용과 image supervision이 action에 기여하는 정도를 분리한 더 강한 ablation도 필요하다.

# 내가 이해한 핵심

가장 중요한 부분은 "future를 생성하는 WAM"이 아니라 **future를 보지 않고도 future prediction으로 훈련된 표현을 쓰는 action expert**다. attention mask가 학습·추론 사이 정보 경계를 명확히 하고, language subtask는 별도의 느린 상태처럼 유지된다. 즉 semantic 계획, visual dynamics, continuous control을 한 모델에 넣되 각기 다른 시간척도와 정보 접근권을 준 설계다.

# 다음에 연결해서 읽을 논문

- [Fast-WAM](https://arxiv.org/search/?query=Fast-WAM&searchtype=all): future generation 없이 video supervision을 활용하는 직접 비교선
- [SageVLA-A2](https://arxiv.org/abs/2612.06090): reasoning·future·action을 unified autoregressive sequence로 결합하는 대안
- [WorldVLA](https://arxiv.org/search/?query=WorldVLA&searchtype=all): future image generation을 VLA에 결합한 계열
- [Motus](https://arxiv.org/search/?query=Motus+world+action+model&searchtype=all): joint video-action generative modeling 비교선
