---
title: "MEO-WM: Efficient Multi-View World Model for Zero-Shot Robotic Planning"
date: 2026-12-20
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Yiwei Lyu, Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Honglak Lee, Todd C. Hollon, Chiao Liu, Barbara De Salvo, Jieyu Lin"
paper: "https://arxiv.org/abs/2612.29441"
code: ""
project: ""
thumbnail: "/papers/assets/vla/meo-wm-efficient-multiview-zero-shot-planning/architecture.svg"
---

# 한 줄 요약

MEO-WM은 세 카메라의 768 visual token을 64 query로 압축해 22개 predictor layer의 계산을 우회시키고, view별 goal error를 동적으로 가중해 single-view보다 적은 FLOPs로 정밀·비탐욕 zero-shot manipulation을 수행한다.

# 논문 정보

- 제목: MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning
- 저자: Yiwei Lyu, Stefano Ambrogio, Ziyun Li, Anxhelo Diko, Honglak Lee, Todd C. Hollon, Chiao Liu, Barbara De Salvo, Jieyu Lin
- 발표: 확인 필요 (arXiv v1, 2026-12-17)
- 링크: [arXiv](https://arxiv.org/abs/2612.29441) · [HTML](https://arxiv.org/html/2612.29441v1)
- 코드/프로젝트: 공식 공개 링크 확인 필요
- 키워드: latent world model, multi-view planning, V-JEPA, token compression, CEM, dynamic view weighting

# 핵심 아이디어

Multi-view가 depth ambiguity와 occlusion을 줄이지만 모든 view token을 깊은 transformer에 넣으면 planning 때 수백 개 candidate를 반복 평가하는 비용이 커진다. MEO-WM은 첫 layer에서 세 view 정보를 64 query token에 모으고, 중간 22개 ViT-L layer에는 query·state·action만 통과시킨다. 원래 visual token은 skip path로 보존했다가 마지막 decompressor가 processed query를 이용해 모든 view의 미래 latent를 갱신한다. 추가로 DVW는 U-shaped trajectory 초반에 wrist-view goal error를 5배 가중하고 이후 균등 가중으로 돌아가, 단일-step CEM의 greedy failure를 완화한다.

# VLA 관점에서 중요한 이유

MEO-WM은 언어 조건 action policy는 아니지만, 미래 표현을 action-conditioned하게 예측하고 goal observation에 맞는 행동을 zero-shot으로 선택하는 embodied foundation-model 계열이다. 특히 “더 많은 camera = 더 많은 계산”이라는 전제를 token routing으로 뒤집고, view별 prediction error 자체를 planning control knob로 쓴다. VLA에서도 multi-camera visual token을 언제 압축하고 어떤 view를 task phase에 따라 강조할지에 직접 연결되는 설계다.

# Robot / Embodied Setting

학습에는 DROID trajectory의 left/right/wrist RGB 세 view와 7D end-effector state/action을 사용한다. 시뮬레이션은 IsaacSim에서 고정 3개 grasp task 각 10회와 무작위 200 scene을 평가한다. 실제 환경은 DROID와 같은 세 카메라를 단 Franka FR3 + Robotiq gripper이며, pineapple grasp와 수 mm 여유의 hexagonal peg insertion을 수행한다. U-shaped 평가는 simulation 두 task와 실제 grasp-and-move 한 task에 final goal view만 제공하고 subgoal은 주지 않는다.

# Method

1. **Frozen multi-view encoding:** 각 256×256 view를 frozen V-JEPA encoder로 16×16, 즉 256 latent token으로 변환한다.
2. **Compressor:** 세 view의 visual token, 64 trainable query, 7D state/action embedding을 한 block-causal layer에서 섞어 query에 task-relevant 정보를 모은다.
3. **Token-efficient processor:** 22개 ViT-L layer는 visual token 전체가 아니라 64 query와 state/action token만 처리한다. Visual token은 이 구간을 skip한다.
4. **Decompressor:** 마지막 layer가 processed query로 bypass visual token을 업데이트해 각 view의 미래 latent를 예측한다. 학습은 target encoder의 다음 latent와 prediction 사이 smooth L1 loss다.
5. **Zero-shot CEM:** 여러 candidate action을 predictor로 rollout하고 predicted future latent와 target-view latent의 view별 L1 energy가 작은 행동을 실행한다.
6. **Dynamic View Weighting:** decision-tree classifier가 wrist upweight 필요 여부를 선택한다. `w=(1,1,5)`와 `(1,1,1)` 사이를 전환하고 새 weight를 5 step 유지해 U-shaped 초반 grasp를 우선한 뒤 goal 이동으로 복귀한다.

아래 그림은 원 논문 Figure 2와 §3, Algorithm 1을 결합해 재구성했다. 계산 절감의 원인이 “multi-view 사용” 자체가 아니라 visual-token bypass와 query bottleneck이고, DVW가 같은 predictor를 비탐욕 planning으로 확장하므로 두 요소를 한 흐름으로 배치했다.

# 핵심 그림

![세 카메라 영상을 frozen V-JEPA로 인코딩하고 compressor가 64 query로 모은 뒤 visual token은 22개 processor layer를 우회하고 decompressor가 미래 latent를 예측하며 CEM과 dynamic view weighting이 행동을 고르는 MEO-WM 구조](/papers/assets/vla/meo-wm-efficient-multiview-zero-shot-planning/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 2, §3.1–3.3, Algorithm 1](https://arxiv.org/html/2612.29441v1#S3). 캡션: 3-view latent를 query bottleneck으로 압축하는 efficient predictor와 view-weighted CEM planning.
>
> 입력 left/right/wrist RGB는 frozen V-JEPA latent가 되고 state/action token과 함께 compressor에 들어간다. 64 query만 22개 middle layer를 통과하며, 원 visual token은 skip path로 마지막 decompressor에 도달한다. 출력은 세 view의 future latent다. 추론 시 CEM이 candidate action별 target latent error를 비교하고, DVW는 grasp 전에는 wrist error를 5배 강조했다가 이후 균등 가중으로 바꾼다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 지표 (단위, ↑/↓)                        | MEO-WM |            비교 기준 |         차이 | 출처               |
| -------------------------------------------------------- | -----: | -------------------: | -----------: | ------------------ |
| DROID one-step predictor compute (GFLOPs, ↓)             |   87.8 | 1-view V-JEPA-AC 163 | -75.2 GFLOPs | Table 4 / App. D.1 |
| 200 random IsaacSim scene success (%, ↑)                 |   61.5 |       V-JEPA-AC 13.0 |      +48.5%p | Table 1 / §4.3     |
| 실제 long-range pineapple grasp success (%, ↑)           |   70.0 |       V-JEPA-AC 10.0 |      +60.0%p | Table 2 / §4.4     |
| 실제 tight hexagonal peg insertion success (%, ↑)        |   80.0 |        V-JEPA-AC 0.0 |      +80.0%p | Table 2 / §4.4     |
| Sim grasp-and-move banana, MEO-WM+DVW success (%, ↑)     |   80.0 |           MEO-WM 0.0 |      +80.0%p | Table 3 / §5.3     |
| 실제 grasp-and-move pineapple, MEO-WM+DVW success (%, ↑) |   70.0 |           MEO-WM 0.0 |      +70.0%p | Table 3 / §5.3     |

Compute 수치는 A100 한 장에서 300 prediction을 batch한 one-step action-prediction 설정이다. MEO-WM은 single-view baseline보다 predictor FLOPs를 46.1% 줄이면서 position/rotation/gripper L1 error도 모두 낮췄다. 성공률 표는 task별 동일 trial 설정 안에서만 비교했다. DVW 결과는 predictor를 바꾸지 않고 view energy weight만 전환해 0%였던 banana와 실제 pineapple U-shaped task를 각각 80%, 70%로 만든다.

# Limitations / Discussion

언어 지시를 받는 end-to-end VLA가 아니라 target observation이 필요한 goal-conditioned planner다. 각 real task의 trial 수가 10회 수준이고 platform도 FR3 하나라 통계적 범위가 작다. DVW에는 DROID에서 학습한 별도 decision-tree classifier와 자동 grasp/release logic이 필요하며, wrist 5× 가중과 5-step hysteresis는 hand-designed choice다. 저자도 multi-step predictive planning 대신 one-step CEM을 사용하므로 장기 dynamics를 직접 검증한 것은 아니다. Target goal view를 수동으로 구성하는 비용도 실제 범용 배포에서는 남는다.

# 내가 이해한 핵심

MEO-WM의 핵심은 visual token을 일찍 버리는 것이 아니라 **원본 token을 skip path로 보존하면서 깊은 dynamics computation만 작은 query set에 집중**하는 것이다. 여기에 camera별 goal error가 서로 다른 행동 유인을 준다는 점을 이용해, 같은 world model의 energy landscape를 task phase별로 바꾼다.

# 다음에 연결해서 읽을 논문

- [V-JEPA 2 / V-JEPA-AC](https://arxiv.org/abs/2506.09985): frozen predictive representation과 zero-shot action planning의 기반
- [DUET-DINO](https://arxiv.org/abs/2609.07451): static/wrist dual-view latent planning 비교
- [Hierarchical World Model](https://arxiv.org/abs/2608.12815): U-shaped task를 explicit subgoal hierarchy로 푸는 대안
