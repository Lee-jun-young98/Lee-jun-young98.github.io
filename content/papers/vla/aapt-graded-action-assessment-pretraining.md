---
title: "AAPT: Graded Action Assessment Pre-Training for VLA Models"
date: 2026-11-30
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Jayaraman J. Thiagarajan, Rushil Anirudh, Bharathan Balaji"
paper: "https://arxiv.org/abs/2611.35161"
code: ""
project: ""
thumbnail: "/papers/assets/vla/aapt-graded-action-assessment-pretraining/architecture.png"
---

# 한 줄 요약

AAPT는 로봇 장면을 설명하게 하는 대신 수 mm·수 도 차이의 후보 grasp가 물리적으로 얼마나 실행 가능한지 추론·채점하게 VLM을 사전학습해, 그 backbone으로 초기화한 VLA의 강건성과 데이터 효율을 높인다.

# 논문 정보

- 제목: What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models
- 저자: Jayaraman J. Thiagarajan, Rushil Anirudh, Bharathan Balaji (Amazon AGI)
- 발표: 확인 필요 (arXiv v1, 2026-11-25)
- 링크: [arXiv](https://arxiv.org/abs/2611.35161) · [HTML](https://arxiv.org/html/2611.35161)
- 코드/프로젝트: 공개 확인 필요
- 키워드: action assessment, VLM pre-training, grasp viability, physical reasoning trace, GRPO, VLA robustness

# 핵심 아이디어

일반적인 embodied VQA는 장면을 설명하지만 어느 행동이 물리적으로 가능한지 비교하도록 요구하지 않는다. AAPT는 성공 grasp 주위에 6-DoF pose와 gripper width를 perturb한 near-miss 후보를 만들고, 각 후보에 접촉 기하를 설명하는 reasoning trace와 연속 viability score를 붙인다. Stage 1의 supervised fine-tuning으로 후보별 등급을 학습한 뒤 Stage 2에서 ranking과 calibration reward를 쓰는 GRPO로 같은 물체의 후보 순서를 정교화한다. 이후 assessment interface는 버리고 backbone만 VLM4VLA·ACoT-VLA 정책 초기값으로 사용한다.

# VLA 관점에서 중요한 이유

이 논문은 VLA backbone을 더 크게 만드는 문제보다 **어떤 embodied objective가 control로 전이되는가**를 분리해 본다. 동일 장면·동일 후보를 쓰는 통제 실험에서 binary collision/stability 예측보다 graded trace와 score가 낫고, 추가 SFT 계산보다 ranking reward가 더 큰 이득을 준다. 즉 물리적 실패를 “성공/실패”로만 분류하는 것보다 near-miss의 순서를 이해하게 하는 것이 downstream action learning에 유용하다는 증거다.

# Robot / Embodied Setting

평가는 Qwen3-VL-4B backbone을 공유하는 VLM4VLA와 ACoT-VLA, 네 개 LIBERO suite, zero-shot LIBERO-Plus의 7개 perturbation, CALVIN ABC→D, SimplerEnv의 WidowX·Google Robot에서 수행한다. 핵심 비교는 ACoT-VLA recipe와 policy training schedule을 고정하고 pre-training objective만 바꾼 3-seed 평균이다. action assessment 데이터는 주석된 성공 grasp 주변의 후보이며 6-DoF pose와 gripper width를 입력한다.

# Method

1. **Candidate synthesis:** 성공 grasp 주위의 위치·회전·gripper width를 perturb해 성공에 매우 가까운 실패까지 포함한 후보 집합을 만든다.
2. **Physical target construction:** RGB-D 장면과 후보 pose에서 접촉 기하, 충돌, 접근 방향을 다룬 reasoning trace와 nearest success에 대한 graded score를 만든다.
3. **Stage 1 — graded SFT:** VLM이 후보를 보고 trace 뒤에 연속 viability score를 출력하도록 학습한다.
4. **Stage 2 — GRPO:** 같은 물체의 여러 후보를 묶어 pairwise ranking과 score calibration을 함께 최적화한다. 논문의 통제 실험에서 ranking term이 Stage 2 이득의 대부분을 설명한다.
5. **Policy transfer:** assessment head와 prompt는 폐기하고 학습된 VLM backbone만 VLA policy의 초기값으로 넘겨 demonstration action learning을 수행한다.

아래 Figure 2를 고른 이유는 후보 생성부터 graded SFT, ranking GRPO, backbone transfer까지 학습 흐름 전체를 한 장에 보여주기 때문이다. 실제 정책 추론에서는 assessment prompt나 score를 쓰지 않는다는 점도 명확히 드러난다.

# 핵심 그림

![성공 grasp 주변 후보를 등급화하고 SFT와 GRPO를 거쳐 VLA backbone으로 전이하는 AAPT 구조](/papers/assets/vla/aapt-graded-action-assessment-pretraining/architecture.png)

> 원 논문 Figure 2 원본(CC BY 4.0). 출처: [arXiv HTML Figure 2](https://arxiv.org/html/2611.35161#S1.F2). 캡션: 성공 grasp 주변의 후보를 물리적 reasoning trace와 graded score로 평가하고, SFT 뒤 ranking·calibration GRPO를 수행한 후 backbone을 VLA에 전이한다.
>
> 입력은 RGB-D 장면과 candidate grasp의 6-DoF pose·gripper width다. Stage 1은 후보별 trace와 score를 학습하고, Stage 2는 동일 물체 후보의 상대 순서를 강화한다. 출력 backbone은 VLM4VLA/ACoT-VLA의 action 학습에 쓰이며, 배포 시 assessment interface는 제거된다. 기존 embodied VQA와 달리 장면 설명이 아니라 **행동의 물리적 실행 가능성 순서**를 사전학습 신호로 삼는 것이 핵심이다.

# Experiments / Results

## 주요 실험 결과

| 고정 ACoT-VLA recipe, 3-seed 평균 / 지표 (↑) | Base VLM | AAPT |   차이 | 출처    |
| -------------------------------------------- | -------: | ---: | -----: | ------- |
| zero-shot LIBERO-Plus 성공률 (%)             |     87.0 | 88.8 | +1.8%p | Table 2 |
| CALVIN ABC→D 평균 sequence length            |     4.36 | 4.54 |  +0.18 | Table 2 |
| LIBERO 평균 성공률 (%)                       |     97.8 | 98.2 | +0.4%p | Table 4 |
| CALVIN 5/5 완료율 (%)                        |     77.6 | 84.8 | +7.2%p | Table 4 |

같은 후보와 입력을 쓰는 matched progression에서 collision/stability prediction은 LIBERO-Plus 87.5%, graded SFT는 88.1%, 최종 AAPT는 88.8%다. compute-matched continued SFT는 88.2%에 그쳤고, trace와 score를 다른 후보와 섞은 permuted-target control은 82.6%로 base보다 4.4%p 낮아졌다. Table 4의 다른 출판 방법은 backbone·data가 달라 직접적인 동일 조건 비교가 아니므로 위 표에서는 ACoT-VLA의 초기화 차이만 비교했다.

# Limitations / Discussion

사전학습 target은 성공 grasp 주위에서 절차적으로 만들어지므로 조립, 밀기, 유연물체처럼 grasp viability만으로 설명되지 않는 action family에 그대로 일반화된다고 보기는 어렵다. 가장 강한 인과 통제는 Qwen3-VL-4B와 두 VLA recipe 중심이며, 실제 로봇 장기 rollout에서의 안전성과 실패 분포는 별도 검증이 필요하다. LIBERO-Plus의 +1.8%p는 일관되지만 절대 폭은 작고, trace·score 생성 비용과 품질에 대한 의존성도 남는다.

# 내가 이해한 핵심

VLA에 도움이 되는 시각 표현은 “무엇이 보이는가”만 잘 말하는 표현이 아니라 “조금 다른 이 행동이 왜 더 위험한가”를 순서화할 수 있는 표현이다. 특히 동일 데이터에서 binary outcome보다 graded near-miss supervision이 낫다는 결과가 핵심이다.

# 다음에 연결해서 읽을 논문

- [ACoT-VLA](https://arxiv.org/abs/2601.11404): AAPT를 전이한 action chain-of-thought policy recipe
- [VLM4VLA](https://arxiv.org/abs/2601.03309): 두 번째 transfer pipeline
- [LIBERO-Plus](https://arxiv.org/abs/2510.13626): camera·sensor perturbation을 포함한 zero-shot robustness 평가
- [OpenVLA](https://arxiv.org/abs/2406.09246): 범용 VLA backbone·action 학습의 대표 기준
