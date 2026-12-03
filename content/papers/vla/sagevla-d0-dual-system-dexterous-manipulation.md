---
title: "SageVLA-D0: High-Frequency Interaction-Aware Dexterous Manipulation"
date: 2026-12-03
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Physical Intelligence Team, Shanghai AI Laboratory"
paper: "https://arxiv.org/abs/2612.02556"
code: ""
project: "https://sage-physicalai.github.io/"
thumbnail: "/papers/assets/vla/sagevla-d0-dual-system-dexterous-manipulation/architecture.svg"
---

# 한 줄 요약

SageVLA-D0는 10 Hz 시각·언어 arm–hand 계획기(System 1)와 40 Hz pose–wrench arm 보정기(System 0)를 비동기로 결합해, 7개 실제 접촉 조작 설정의 평균 성공률을 System 1 단독 45.71%에서 85.71%로 높인다.

# 논문 정보

- 제목: SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation
- 저자: Physical Intelligence Team, Shanghai AI Laboratory (전체 기여자 목록은 논문 §10)
- 발표: 확인 필요 (arXiv v1, 2026-12-01)
- 링크: [arXiv](https://arxiv.org/abs/2612.02556) · [HTML](https://arxiv.org/html/2612.02556)
- 코드/프로젝트: [프로젝트 페이지](https://sage-physicalai.github.io/) · 코드 공개 여부 확인 필요
- 키워드: dual-system VLA, dexterous manipulation, force–torque feedback, asynchronous control, pose–wrench pretraining

# 핵심 아이디어

System 1은 이미지·언어·로봇 상태에서 50-step arm trajectory와 hand action, VLM context를 10 Hz로 만들고, 작은 System 0은 그 계획을 cache한 채 최신 end-effector pose와 wrist wrench history를 받아 arm trajectory만 40 Hz로 다시 쓴다. 의미적 목표와 시간축 motion reference를 함께 넘겨 국소 접촉 보정이 task intent에서 벗어나는 문제를 줄인다.

# VLA 관점에서 중요한 이유

느린 semantic planner와 빠른 physical feedback controller 사이의 interface를 명시한다. latent feature만 넘기는 대신 **시간축 arm trajectory + VLM context**를 공유하고 학습과 배포에 같은 guidance를 쓴다. hand는 System 1의 장기 계획을 따르고 arm만 System 0가 빠르게 보정해 dexterous coordination과 contact reactivity를 분리한다.

# Robot / Embodied Setting

실제 실험은 Flexiv Rizon 4s 7-DoF arm에 BrainCo Revo 2(6-DoF) 또는 WUJI 1(20-DoF) hand를 결합한다. cross extraction, box flipping, whiteboard wiping(ID/OOD 높이), deep-hole insertion, test-tube insertion, pipetting의 7개 설정에서 설정당 15회 평가한다. task마다 150개 demonstration을 쓰며 모든 정책은 RTX 5090에서 실행한다. simulation에서는 System 1을 DexJoCo, 19-task DexVerse, Bench2Dex에 별도 적응한다.

# Method

1. **System 1:** 이미지 $I_k$, instruction $\ell$, state $s_k$에서 arm plan $A_k$, hand plan $G_k$, VLM context $C_k^{\mathrm{VLM}}$를 10 Hz로 만든다.
2. **Hybrid guidance:** System 0에 cached VLM context와 시간 정렬된 arm trajectory를 모두 전달한다. guidance age와 관측 시점 pose도 metadata로 준다.
3. **System 0:** 최신 pose–wrench history $H_t$와 cached guidance를 결합해 현재 pose 기준 local arm trajectory $\hat P_t$를 40 Hz로 예측한다.
4. **두 단계 pretraining:** human/robot manipulation과 vision–language data로 System 1을 학습·동결한 뒤, paired pose–wrench sequence에서 future pose를 주목표, future wrench를 보조목표로 System 0를 학습한다.
5. **실행:** arm은 System 0 보정 chunk를, hand는 System 1 plan을 따른다. 새 System 1 chunk가 완료되면 비동기 교체한다.

아래 그림은 원 논문 Figure 2와 Equations 1–2를 바탕으로 직접 재구성했다. 핵심이 두 정책의 주파수보다 **무엇을 cache하고 무엇을 새로 측정하는지**에 있으므로 dual-policy architecture를 선택했다.

# 핵심 그림

![10 Hz System 1 계획과 40 Hz System 0 접촉 보정을 비동기로 결합하는 SageVLA-D0 구조](/papers/assets/vla/sagevla-d0-dual-system-dexterous-manipulation/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2 및 §2.1–2.4](https://arxiv.org/html/2612.02556#S2). 캡션: System 1은 이미지·언어에서 arm–hand plan과 VLM context를 만들고, System 0는 이를 cache한 채 최신 pose·wrench로 arm만 고주파 보정한다.
>
> 흐름은 `(images, instruction, state) → System 1 → arm/hand plan`, `(cached context, arm plan, fresh pose–wrench) → System 0 → refined arm`이다. 학습에서는 System 1을 먼저 동결하고 같은 hybrid guidance로 System 0를 pose/wrench supervision한다. 추론에서는 비싼 VLM을 40 Hz로 반복하지 않고 물리 feedback만 빠르게 갱신한다.

# Experiments / Results

## 주요 실험 결과

| 동일 실제 로봇 protocol / 지표 (↑) | SageVLA-D0 |           비교 기준 |     차이 | 출처    |
| ---------------------------------- | ---------: | ------------------: | -------: | ------- |
| 7-setting 평균 성공률 (%)          |      85.71 | System 1 단독 45.71 | +40.00%p | Table 1 |
| 7-setting 평균 성공률 (%)          |      85.71 |   $\pi_{0.5}$ 53.33 | +32.38%p | Table 1 |
| Cross extraction 성공률 (%)        |      93.33 | System 1 단독 13.33 | +80.00%p | Table 1 |
| Whiteboard wiping OOD 성공률 (%)   |      80.00 |   $\pi_{0.5}$ 66.67 | +13.33%p | Table 1 |

모든 방법은 같은 task-specific demonstration set으로 post-training되고 설정당 15회 평가된다. D0는 7개 설정 중 6개에서 단독 1위, familiar-height wiping에서 $\pi_{0.5}$와 공동 1위다. force feedback을 가린 D0는 평균 43.81%로 떨어진다. cross extraction에서 position–force pretraining은 동일하게 force를 입력받는 initialization 대비 성공률을 60%→80%(+20.0%p), peak force를 37.55→27.93 N(-9.62 N)로 바꾼다.

# Limitations / Discussion

실제 결과는 task별 150 demonstration과 고정 hardware 조합에 의존하며, 설정당 15회라 세부 차이의 불확실성이 작지 않다. refinement rate를 40 Hz에서 60 Hz로 높이면 평균 성공률이 87.50%에서 74.17%로 내려간다. System 0는 arm만 보정하므로 손가락 접촉 자체가 빠르게 변하는 실패에는 한계가 있다. 다양한 센서·embodiment·자유로운 환경으로의 일반화도 아직 확인되지 않았다.

# 내가 이해한 핵심

핵심은 VLA와 force policy를 병렬로 두는 것보다 **느린 계획이 만든 의미와 시간축 reference를 빠른 controller가 재사용하도록 계약을 만든 것**이다. System 0는 순간 힘만 보고 목표를 잃지 않고, System 1은 접촉 변화마다 재추론할 필요가 없다.

# 다음에 연결해서 읽을 논문

- [InternVLA-A1.5](https://arxiv.org/abs/2607.04988): System 1 initialization
- [ForceVLA](https://arxiv.org/abs/2505.22159): force-aware VLA 직접 비교선
- [$\pi_{0.5}$](https://arxiv.org/abs/2504.16054): 실제 로봇 비교 generalist VLA
- [ImplicitRDP 검색](https://arxiv.org/search/?query=ImplicitRDP&searchtype=all): 비동기 visual/force diffusion policy
