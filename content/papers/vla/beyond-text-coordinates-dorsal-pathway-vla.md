---
title: "Beyond Text Coordinates: A Dorsal Pathway for VLA Models"
date: 2026-12-03
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Xiwen Chen, Zelin Li, Zhiruo Zhou, Chenwei Wang, Huiming Chen, Xiaojun Zhu, Houde Liu"
paper: "https://arxiv.org/abs/2612.03325"
code: ""
project: ""
thumbnail: "/papers/assets/vla/beyond-text-coordinates-dorsal-pathway-vla/architecture.svg"
---

# 한 줄 요약

이 논문은 frozen embodied VLM에서 point·functional heatmap·visual trace를 typed spatial token으로 직접 읽고 text-free flow action expert에 전달해, 실제 PiPER pick-place에서 동일 데이터로 학습한 $\pi_{0.5}$의 52.7%를 80.7%로 높인다.

# 논문 정보

- 제목: Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models
- 저자: Xiwen Chen, Zelin Li, Zhiruo Zhou, Chenwei Wang, Huiming Chen, Xiaojun Zhu, Houde Liu
- 발표: 확인 필요 (arXiv v1, 2026-12-02)
- 링크: [arXiv](https://arxiv.org/abs/2612.03325) · [HTML](https://arxiv.org/html/2612.03325)
- 코드/프로젝트: 공개 확인 필요
- 키워드: typed spatial interface, dorsal pathway, embodied VLM, flow matching, affordance grounding

# 핵심 아이디어

좌표를 숫자 문자열로 출력하면 느리고 parsing failure가 생기며, 곧바로 action token만 내면 공간적 근거가 보이지 않는다. 저자들은 frozen Embodied-R1 hidden state 위에 접촉/배치 **point**, 물체 기능 부위 **OFG heatmap**, 짧은 움직임 경로 **VTG waypoints** 전용 readout을 붙인다. action expert는 원문 text를 받지 않고 이 typed geometry와 dense visual token, 작은 pixel path만 받아 8-step action chunk를 flow matching으로 생성한다.

# VLA 관점에서 중요한 이유

공간 grounding을 auxiliary loss가 아니라 language와 control 사이의 **필수 interface**로 만든다. instruction은 VLM hidden state에서 typed geometry가 된 뒤에만 action expert에 도달하므로 어떤 공간 결정이 제어를 만들었는지 관찰할 수 있다. image-space interface가 robot action space와 분리되어 있어 저수준 expert 교체와 교차 embodiment 전이 가능성도 있다.

# Robot / Embodied Setting

simulation은 SimplerEnv WidowX 네 task, Google Robot 두 task family, LIBERO 네 suite를 공식 protocol로 평가한다. WidowX·Google expert는 privileged simulator state를 쓰는 contract teacher rollout으로 학습하지만 student는 RGB와 instruction만 본다. LIBERO는 공식 human demonstration을 쓴다. 실제 실험은 AgileX PiPER의 지정 부품 grasp–lift–upright tray placement이며, distractor 없음/노랑/빨강 cylinder의 세 context에서 시스템별 50회씩 총 150회 수행한다.

# Method

1. **Frozen ventral backbone:** RGB와 instruction을 Embodied-R1에 넣어 multimodal hidden state $h_t$를 얻고 backbone은 동결한다.
2. **Typed dorsal heads:** expert별 LoRA·learned query·decoder가 normalized point, OFG heatmap, VTG waypoint sequence를 읽는다.
3. **Spatial interface:** 세 출력은 typed token $\mathbf{s}_t=g_\phi(h_t)$가 된다. dense vision token, pixel path, 가능한 wrist image·proprioception은 instruction-free context $\mathbf{c}_t$다.
4. **Text-free flow expert:** $p_\theta(a_{t:t+7}\mid\mathbf{s}_t,\mathbf{c}_t)$가 10 Euler step으로 noise에서 8-step action chunk를 적분한다. text token은 직접 들어가지 않는다.
5. **분리 학습:** geometry warm-up→LoRA specialization→task continuation으로 typed module을 학습·동결한 뒤 expert를 teacher/human demonstration으로 학습한다.

아래 그림은 원 논문 Figure 1과 §3의 factorization을 바탕으로 직접 재구성했다. 기여가 action decoder보다 language가 geometry를 반드시 통과하도록 한 interface 구조이므로 architecture overview를 선택했다.

# 핵심 그림

![Frozen embodied VLM에서 세 typed spatial token을 읽어 text-free flow expert로 전달하는 dorsal pathway 구조](/papers/assets/vla/beyond-text-coordinates-dorsal-pathway-vla/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 1 및 §3](https://arxiv.org/html/2612.03325#S3). 캡션: frozen VLM의 hidden state를 Pointing·OFG·VTG head가 읽고, inspectable geometry와 instruction-free context만 flow expert에 전달한다.
>
> 입력은 RGB·instruction이고 frozen VLM이 의미와 관측을 융합한다. heads는 point/heatmap/trace로 분해하며 flow expert는 typed token·dense visual token·pixel path에서 action chunk를 만든다. 학습은 typed module과 expert를 순차적으로 분리하고, 추론에서는 instruction이 raw text로 controller를 우회하지 못한다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (성공률 %, ↑)     |      제안 방법 |                                    비교 기준 |       차이 | 출처            |
| --------------------------------------- | -------------: | -------------------------------------------: | ---------: | --------------- |
| 실제 PiPER, 3 contexts·150 trials       | 80.7 (121/150) | 동일 데이터·방법의 $\pi_{0.5}$ 52.7 (79/150) |    +28.0%p | Figure 6 / §4.5 |
| SimplerEnv WidowX 공식 aggregate        |           78.1 |                           Embodied-R1.5 74.0 |     +4.1%p | Table 1         |
| LIBERO-Goal, typed token 포함/제거 학습 |           80.8 |                          typed 없이 학습 9.0 |    +71.8%p | §4.3            |
| OFG interface latency (sample당, ↓)     |        0.434 s |                         text decoder 2.993 s | 6.90× 빠름 | Table 6         |

실제 로봇 비교는 같은 demonstration·training method·stack을 사용하며 95% 성공률 차이 구간은 [17.5, 37.7]%p다. WidowX에서는 인용된 공개 aggregate 중 최고다. 단, Google Robot은 제안법이 2-task inventory, 기존 수치가 주로 3-task visual-matching average이고 LIBERO baseline도 주로 suite별 fine-tuning이어서 단순 %p 비교를 피해야 한다.

# Limitations / Discussion

WidowX contract teacher는 97.9%지만 student는 78.1%로 distillation gap이 남고 실패는 placement와 pre-grasp에 집중된다. Google `move near`는 ground-truth state teacher도 open-loop pushing physics 때문에 낮아 interface만으로 해결되지 않는다. 실제 평가는 하나의 PiPER pick-place와 세 visual context에 한정된다. 고정된 세 spatial type이 긴 task decomposition이나 force·3D geometry를 충분히 표현하는지, image-space readout이 다른 robot으로 전이되는지는 미검증이다. Google task family마다 별도 expert를 둔 점도 완전한 단일 generalist policy와는 다르다.

# 내가 이해한 핵심

좋은 질문은 “VLM이 action을 잘 예측하는가?”보다 “VLM의 공간 결정을 controller가 어떤 계약으로 받는가?”다. hidden state의 geometry를 text로 직렬화하지 않고 typed readout으로 꺼내면 속도, 감사 가능성, 제어 conditioning을 함께 얻는다. 다만 좋은 interface가 폐루프 dynamics model을 대신하지는 않는다.

# 다음에 연결해서 읽을 논문

- [Embodied-R1 검색](https://arxiv.org/search/?query=Embodied-R1&searchtype=all): frozen backbone과 text-coordinate baseline
- [MolmoAct 검색](https://arxiv.org/search/?query=MolmoAct&searchtype=all): visual trace와 action token 비교법
- [HAMSTER](https://arxiv.org/abs/2410.01288): VLM의 2D path로 저수준 정책을 안내하는 계층형 접근
- [$\pi_0$](https://arxiv.org/abs/2410.24164): flow-matching action expert 대표 구조
