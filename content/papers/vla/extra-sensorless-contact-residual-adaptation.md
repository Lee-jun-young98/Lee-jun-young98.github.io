---
title: "ExTra: Sensorless Contact Residual Adaptation for VLAs"
date: 2026-12-20
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Wenrui Xie, Ziyu Wan, Jialong Li, Davide Tateo, Maj Stenmark, Lin Zhao, Volker Krueger"
paper: "https://arxiv.org/abs/2612.24864"
code: ""
project: ""
thumbnail: "/papers/assets/vla/extra-sensorless-contact-residual-adaptation/architecture.svg"
---

# 한 줄 요약

ExTra는 demonstration의 command–reach 차이를 접촉 offset으로 분리하고 motor effort 기반 외력 추정 residual로 더해, 별도 힘 센서 없이 π₀.₅의 실제 접촉 task 평균 성공률을 40.0%에서 85.0%로 높인다.

# 논문 정보

- 제목: Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors
- 저자: Wenrui Xie, Ziyu Wan, Jialong Li, Davide Tateo, Maj Stenmark, Lin Zhao, Volker Krueger
- 발표: 확인 필요 (arXiv v1, 2026-12-15)
- 링크: [arXiv](https://arxiv.org/abs/2612.24864) · [HTML](https://arxiv.org/html/2612.24864v1)
- 코드/프로젝트: 공개 링크 확인 필요
- 키워드: contact-rich manipulation, force-aware VLA, residual adaptation, external torque observer, compliant control

# 핵심 아이디어

Compliance controller에서 접촉 중 command position과 실제 reached position 사이의 작은 차이에는 힘 정보가 들어 있다. ExTra는 VLA를 reached position으로 학습해 “어디로 움직일지”만 맡기고, motor effort와 joint motion으로 추정한 external torque를 읽는 약 1M-parameter residual이 “얼마나 더 눌러야 할지”를 joint-space offset으로 복원한다. 두 출력을 더해 원 demonstration의 force-producing command를 재구성한다.

# VLA 관점에서 중요한 이유

기존 force-aware VLA는 torque/tactile signal을 입력에 추가하지만 label에서 접촉 offset이 사라졌다면 힘을 관측해도 행동으로 복원하기 어렵다. ExTra는 modality 추가보다 supervision 분해가 먼저라는 증거를 제시한다. Base VLA architecture를 바꾸지 않고 π₀.₅, TA-VLA, FACT에 같은 원리를 적용하며, KUKA torque sensor 대신 sensorless estimate만 사용해 UR5e까지 전이한다.

# Robot / Embodied Setting

KUKA LBR iiwa 7 두 대와 UR5e에서 plug insertion, USB insertion, button pressing, bimanual socket unplugging을 평가한다. Task당 robot별 demonstration은 60개, 물체 위치는 30×20 cm 범위에서 무작위화한다. Policy는 scene/wrist camera, instruction, robot state를 받고 50-step joint-position chunk를 예측하며, 15 Hz에서 앞 10 step을 실행한 뒤 재계획한다. 각 policy–task cell은 20 trials이다.

# Method

1. **Command–reach disparity:** demonstration의 `Δ = command - reached`를 기록한다. 준정적 접촉에서는 `Δ ≈ -K⁻¹τ_ext`이므로 외력과 직접 연결된다.
2. **Motion base:** pretrained VLA를 command가 아니라 reached joint position으로 fine-tuning한 뒤 freeze해 시각·언어 기반 motion plan을 얻는다.
3. **Sensorless torque observer:** 약 13분의 contact-free motion으로 dynamics/friction parameter를 맞추고, motor effort와 joint motion을 100 Hz generalized momentum observer에 넣어 external torque를 추정한다.
4. **Contact residual:** state, 31-frame torque history, base motion plan을 세 MLP branch로 encoding해 앞 20 plan step의 contact offset을 낸다.
5. **Closed-loop 실행:** offset을 reached-position plan에 더해 compliant controller로 보내고 10 step 뒤 새 관측으로 반복한다. Gripper는 base VLA 출력을 그대로 쓴다.

아래 그림은 원 논문 Figure 2의 학습·추론 pipeline을 재구성했다. ExTra의 핵심은 residual 자체가 아니라 base label을 reached position으로 바꿔 motion과 contact target을 명시적으로 갈라놓는 데 있으므로 두 supervision 경로를 함께 표시했다.

# 핵심 그림

![이미지와 언어를 받은 frozen reached-position VLA의 motion plan에 motor effort와 joint motion에서 추정한 torque 기반 contact residual을 더해 compliant controller command를 만드는 ExTra 구조](/papers/assets/vla/extra-sensorless-contact-residual-adaptation/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §3.1–3.4, Equations 1–11](https://arxiv.org/html/2612.24864v1#S3). 캡션: reached-position VLA가 motion을, sensorless torque residual이 contact offset을 맡고 두 출력을 command로 합치는 ExTra pipeline.
>
> 학습 시 base VLA는 image·language·state에서 reached joint plan을 맞춘 뒤 freeze된다. Residual target은 demonstration command와 frozen base prediction의 차이이며, command–reach disparity와 base motion error를 포함한다. 추론 시 momentum observer가 motor effort·joint motion에서 외력 history를 만들고, residual MLP가 plan별 offset을 출력한다. `motion + contact offset`을 compliant controller가 실행하므로 별도 force/torque sensor가 필요 없다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                               |              ExTra |                 비교 기준 |    차이 | 출처    |
| --------------------------------------------------------------- | -----------------: | ------------------------: | ------: | ------- |
| KUKA 4 tasks, π₀.₅ 평균 SR, task당 20 trials (%, ↑)             |               85.0 | command-trained π₀.₅ 40.0 | +45.0%p | Table 1 |
| KUKA 4 tasks, FACT (Joint) 평균 SR (%, ↑)                       |               80.0 | measured-torque FACT 51.3 | +28.7%p | Table 1 |
| UR5e Plug+Button, π₀.₅ 평균 SR (%, ↑)                           |               82.5 | command-trained π₀.₅ 42.5 | +40.0%p | Table 1 |
| UR5e Plug+Button, FACT (Wrench) 평균 SR (%, ↑)                  |               90.0 |   sensor-wrench FACT 77.5 | +12.5%p | Table 1 |
| KUKA single-arm 3 tasks, π₀.₅ residual의 base-label 효과 (%, ↑) | Next+residual 83.3 |         Cmd+residual 45.0 | +38.3%p | Table 3 |

모든 ExTra 행은 sensorless estimated torque를 사용하고, 비교 force-aware baseline은 Table 1의 measured sensor signal을 사용한다. 특히 Next VLA만으로는 π₀.₅가 세 single-arm task 평균 6.7%지만 residual을 더하면 83.3%가 된다. 반대로 command-trained base에 같은 residual을 얹으면 45.0%에 그쳐 “residual 추가”보다 motion/contact 분리가 성능의 핵심임을 뒷받침한다.

# Limitations / Discussion

Task당 60 demonstrations와 20-trial 단일 seed 평가라 신뢰구간 및 대규모 variation은 제한적이다. 물체 randomization도 demonstration과 같은 30×20 cm 영역이며, task는 주로 준정적 접촉이다. Torque observer는 robot별로 약 13분 contact-free identification이 필요하고 dynamics/friction model 정확도에 의존한다. 고속 충돌, 변형 물체, 미끄럼처럼 `Δ ≈ -K⁻¹τ_ext` 근사가 약한 상황은 추가 검증이 필요하다.

# 내가 이해한 핵심

ExTra가 보여주는 것은 힘 센서의 대체재보다 **행동 label 안에 섞여 있던 motion과 force-producing offset을 각기 설명 가능한 입력에 배정하는 supervision 설계**다. Vision-language policy는 기하와 의미를, torque-conditioned residual은 작은 접촉 correction을 맡을 때 둘 다 훨씬 쉽게 학습된다.

# 다음에 연결해서 읽을 논문

- [CompVLA](https://arxiv.org/abs/2609.23614): compliance action을 직접 모델링하는 contact-rich VLA
- [ForeTac-VLA](https://arxiv.org/abs/2609.20980): tactile forecasting을 사용하는 대조적 force-aware 접근
- [Camera is All You Need / ExTra Table 3](https://arxiv.org/html/2612.24864v1#S4): base-label 분해를 검증하는 핵심 ablation
