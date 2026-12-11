---
title: "WM4VLA: Real-Time VLAs with World Model Foresight"
date: 2026-12-11
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "AAAI 2027"
authors: "Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, Liuyang Song, Chenglei Wu, Hongbo Zhang, Yuan Meng, Zhi Wang"
paper: "https://arxiv.org/abs/2612.17132"
code: "https://github.com/ky-ji/WM4VLA"
project: "https://wm4vla.github.io"
thumbnail: "/papers/assets/vla/wm4vla-real-time-world-model-foresight/architecture.svg"
---

# 한 줄 요약

WM4VLA는 비동기 VLA가 낡은 관측으로 다음 chunk를 계획하는 문제를 31.3 ms world-model foresight로 보정해 실제 conveyor picking 성공률을 RTC의 52%에서 62%로 높이고 완료 시간도 19.72초에서 18.04초로 줄인다.

# 논문 정보

- 제목: Real-Time VLAs with World Model Foresight
- 저자: Kangye Ji, Lei Bai, Huanan Liu, Ye Li, Hanyun Cui, Liuyang Song, Chenglei Wu, Hongbo Zhang, Yuan Meng, Zhi Wang
- 발표: AAAI 2027 ([저자 연구 그룹 publication page](https://mmlab-sigs.github.io/groups/efficient-deep-learning-and-embodiment-group/publications/)에서 확인; arXiv v1, 2026-12-10)
- 링크: [arXiv](https://arxiv.org/abs/2612.17132) · [HTML](https://arxiv.org/html/2612.17132)
- 코드/프로젝트: [GitHub](https://github.com/ky-ji/WM4VLA) · [Project](https://wm4vla.github.io)
- 키워드: real-time VLA, asynchronous action chunking, visual foresight, horizon-conditioned world model, execution alignment

# 핵심 아이디어

비동기 action chunking은 추론 중에도 robot을 움직여 stall을 없애지만, 관측을 찍은 시점과 새 chunk가 실행될 시점 사이에 world가 변한다. WM4VLA는 이 gap을 action-space 보간으로만 메우지 않고, 이미 commit된 action prefix와 계산 지연으로 정해지는 horizon을 조건으로 **새 chunk 시작 시점의 RGB**를 먼저 예측한다. VLA는 이 미래 관측과 causally propagated robot state에서 다음 chunk를 계획한다.

# VLA 관점에서 중요한 이유

실시간 VLA의 병목을 단순 latency가 아니라 **observation–execution alignment**로 재정의한다. world model이 느리면 그 시간만큼 더 먼 미래를 예측해야 해 오류가 커지므로, perception quality와 systems latency가 하나의 scheduling equation으로 결합된다. 또한 frozen VLA 앞에 붙이는 WM4VLA와 forecast image로 policy까지 적응하는 WM4VLA+를 분리해, inference wrapper와 post-training의 기여를 비교한다.

# Robot / Embodied Setting

12개 dynamic Kinetix environment에서 setting당 2,048 episode, Meta-World MT50에서 난이도 4개 그룹·task당 10회·3 seed를 평가한다. 실제 환경은 두 RGB view를 가진 Franka Research 3가 움직이는 conveyor의 물체를 집는 task다. $\pi_{0.5}$와 world model이 RTX 4090 하나를 공유하며 controller는 20 Hz, VLA는 50-action chunk를 예측하고 16 action 실행 뒤 replan한다. 방법당 50회 평가한다.

# Method

1. **Execution-aligned scheduler:** world model latency $\delta_{WM}$와 VLA latency $\delta_{VLA}$를 더해 최소 forecast horizon $h_{min}=\lceil(\delta_{WM}+\delta_{VLA})/\Delta t\rceil$를 정한다.
2. **Skip-dynamics forecast:** source image, instruction, 이미 commit된 action prefix, normalized horizon에서 chunk 시작 시점의 단일 RGB를 직접 예측한다. 중간 frame을 rollout하지 않아 error accumulation과 decoding cost를 줄인다.
3. **Conditioning:** horizon은 DiT block의 AdaLN에 넣고, fixed-length masked action prefix는 token으로 encoding해 cross-attention한다.
4. **Acceleration:** classifier-free guidance 제거, DMD2 1-step distillation, robot image용 LightVAE, full-graph compilation, source-only encoding, 첫 forecast만 selective decoding해 4.18 s를 31.3 ms로 줄인다.
5. **Policy path:** 예측 RGB와 execution-time robot state를 VLA에 넣어 다음 action chunk를 생성한다. WM4VLA는 policy를 freeze하고, WM4VLA+는 forecast image에 맞게 VLA를 offline adaptation한다.

아래 재구성 그림을 고른 이유는 stale observation이 생기는 시간축, serial WM→VLA 계산, horizon/action conditioning, 그리고 다음 chunk가 실행되는 시점을 하나의 pipeline으로 보여 주기 때문이다.

# 핵심 그림

![현재 관측과 commit action으로 다음 chunk 시작 시점의 영상을 예측한 뒤 VLA가 새 action chunk를 만드는 WM4VLA 실행 정렬 구조](/papers/assets/vla/wm4vla-real-time-world-model-foresight/architecture.svg)

> 논문 내용을 바탕으로 재구성. 출처: [원 논문 Figure 1, Figure 2, Figure 3 및 §4](https://arxiv.org/html/2612.17132#S4). 캡션: robot이 기존 action prefix를 실행하는 동안 horizon-conditioned world model이 실행 시점 RGB를 예측하고, 이어 VLA가 그 forecast에서 다음 chunk를 계획한다.
>
> 입력은 source RGB $o_{t-h}$, instruction, commit action $M_{t,h}$, forecast horizon $h$다. DiT world model은 intermediate video가 아니라 목표 시점 $\hat o_t$만 만들고, VLA는 propagated state와 이를 결합해 $U_t$를 출력한다. 기존 asynchronous 방식은 $o_{t-h}$를 그대로 쓰지만 WM4VLA는 perception을 action 실행 시점에 맞춘다. 학습 때 multi-horizon world model을 만들고, 선택적으로 forecast image로 VLA를 적응한다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 성공률 (%, ↑)         |   WM4VLA 계열 |           비교 기준 |       차이 | 출처     |
| -------------------------------------- | ------------: | ------------------: | ---------: | -------- |
| 실제 conveyor picking, 50회            |   WM4VLA 62.0 |            RTC 52.0 |    +10.0%p | Table 3  |
| 실제 conveyor picking 완료 시간 (s, ↓) |  WM4VLA 18.04 |           RTC 19.72 |    -1.68 s | Table 3  |
| Meta-World MT50, delay 1–4 macro 평균  | WM4VLA+ 63.17 | frozen WM4VLA 55.91 |    +7.26%p | §5.3     |
| Meta-World MT50, delay 1 macro         | WM4VLA+ 67.06 |         REMAC 59.55 |    +7.51%p | Table 1  |
| Meta-World MT50, delay 4 macro         | WM4VLA+ 58.95 |         REMAC 50.78 |    +8.17%p | Table 1  |
| Kinetix, $d_\pi=8$, $d_{WM}=1$         |   WM4VLA 68.3 |   Naive Async 약 36 | 약 +32.3%p | Figure 4 |

forecast만 분리한 ablation에서 Meta-World 평균은 stale image 47.56%, forecast 55.91%, oracle future 60.53%로, oracle gain의 64.4%를 회복한다. 실제 성공 횟수는 Sync 23/50, Naive Async 20/50, RTC 26/50, WM4VLA 31/50이다. 31.3 ms student는 4.18 s teacher의 Meta-World 63.40%에 가까운 63.17%를 내며 133.5× 빠르다. 서로 다른 delay/hardware 조건의 숫자는 같은 행에서 직접 비교하지 않았다.

# Limitations / Discussion

world model과 VLA를 동시에 올리므로 GPU memory가 증가해 edge 배포가 어렵다. world model이 single frame만 보아 독립적으로 움직이는 물체의 velocity를 명시적으로 추정하기 어렵고, horizon이 길어질수록 prediction error가 누적된다. 실측 latency가 바뀌면 scheduler의 horizon calibration도 다시 맞춰야 한다. 실제 평가는 하나의 conveyor task와 RTX 4090에 집중하며, forecast artifact에 policy를 적응하면 다른 image distribution에서 퇴화할 가능성도 남는다.

# 내가 이해한 핵심

WM4VLA는 "비동기로 돌리면 실시간"이라는 생각을 한 단계 더 밀어붙인다. robot을 멈추지 않는 것만으로는 충분하지 않고, **새 action이 시작될 때 세계가 어디에 있을지**가 입력이어야 한다. 그래서 world-model quality보다도 latency와 horizon의 곱이 실제 control 성능을 결정한다는 systems-level 통찰이 핵심이다.

# 다음에 연결해서 읽을 논문

- [RTC](https://arxiv.org/search/?query=Real-Time+Execution+of+Action+Chunking+Flow+Policies&searchtype=all): asynchronous chunking의 대표 기준
- [VLASH](https://arxiv.org/abs/2512.01031): future-state-aware asynchronous inference와 robot-state propagation
- [REMAC](https://arxiv.org/abs/2601.20130): masked action chunking으로 observation–action mismatch를 줄이는 방법
- [F2F-AP](https://arxiv.org/abs/2604.02408): flow-to-future visual foresight 기반 비동기 policy
