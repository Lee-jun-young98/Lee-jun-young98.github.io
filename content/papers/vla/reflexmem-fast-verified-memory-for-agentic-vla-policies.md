---
title: "ReflexMem: Fast, Verified Memory for Agentic VLA Policies"
date: 2026-12-01
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Jike Zhong, Yuxiang Lai, Ke Wang, Ming Li, Qianzhong Chen, Xi Xiao, Ethan Y. Don, Arpita Chowdhury, Shao-Yuan Lo, Konstantinos Psounis, Zheda Mai"
paper: "https://arxiv.org/abs/2611.38435"
code: ""
project: ""
thumbnail: "/papers/assets/vla/reflexmem-fast-verified-memory-for-agentic-vla-policies/architecture.png"
---

# 한 줄 요약

ReflexMem은 VLA의 과거를 거대한 latent memory에 넣는 대신, 가벼운 프로그램이 카메라 속도를 따라 사건을 감지하고 실행 결과가 검증된 사실만 명시적 task state에 기록한 뒤 상태가 바뀔 때만 다음 subgoal을 읽어낸다.

# 논문 정보

- 제목: ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies
- 저자: Jike Zhong, Yuxiang Lai, Ke Wang, Ming Li, Qianzhong Chen, Xi Xiao, Ethan Y. Don, Arpita Chowdhury, Shao-Yuan Lo, Konstantinos Psounis, Zheda Mai
- 발표: 확인 필요 (arXiv v1, 2026-11-28)
- 링크: [arXiv](https://arxiv.org/abs/2611.38435) · [HTML](https://arxiv.org/html/2611.38435)
- 코드/프로젝트: 공개 확인 필요
- 키워드: agentic VLA, symbolic memory, verified execution, perception program, task state, long-horizon manipulation

# 핵심 아이디어

기존 symbolic memory는 VLM이 action chunk마다 과거를 쓰고 읽어 0.3초 같은 짧은 사건을 놓치며, 명령한 행동을 실제로 성공한 행동처럼 기록할 수 있다. ReflexMem은 이를 두 개의 clock으로 분리한다. write path는 CPU perception program을 카메라 프레임 또는 높은 주기로 실행하고, robot-caused event는 pixel verifier나 joint state가 결과를 확인해야 commit한다. read path는 task state가 바뀔 때만 template 또는 Qwen3-VL-4B writer를 호출해 짧은 language subgoal을 만든다. 이 subgoal과 필요 시 좌표·outline cue를 기존 $\pi_{0.5}$의 원래 text/image 입력에 넣으므로 executor 구조는 바꾸지 않는다.

# VLA 관점에서 중요한 이유

이 논문은 memory의 크기보다 **쓰기의 시간 해상도와 사실성**이 먼저라는 점을 보여준다. RMBench에서 task state를 제거하면 88.0%가 26.0%로 떨어지고, RoboMME에서 검증 대신 시간만 기다린 commit은 80.9%에서 47.0%로 내려간다. 또한 state-triggered writer는 chunk마다 읽는 방식보다 성공률이 높으면서 episode당 VLM 호출을 29.2회에서 4.6회로 줄인다. 즉 장기 VLA를 만드는 한 경로는 backbone 안에 모든 역사를 압축하는 것이 아니라, 빠른 외부 state machine이 **관측된 결과**를 executor의 native interface로 공급하는 것이다.

# Robot / Embodied Setting

RoboMME는 front/wrist camera를 쓰는 Franka의 16개 tabletop memory task를 task당 50 episode로 평가한다. RMBench M(1)은 하나의 과거 사실이 필요한 5개 bimanual task를 고정 10 seed 및 추가 100 seed/task에서 본다. 실제 로봇은 top camera와 두 wrist camera를 단 dual-arm YAM이며, hidden-object two-bin recall과 1–3회 lamp blink 수만큼 bean을 떠 옮기는 task를 각각 30회 수행한다. 실제 로봇 policy는 70개와 89개 GELLO demonstration으로 fine-tune된다.

# Method

1. **Perception programs:** color excess, wrist roll, object centroid·container membership 같은 task-relevant signal을 짧은 image/kinematic routine으로 매 프레임 또는 높은 주기로 계산한다.
2. **Candidate event와 explicit task state:** threshold crossing이나 tracked relation 변화가 candidate event를 만들며, count·object binding·completed step을 사람이 읽을 수 있는 state로 유지한다.
3. **Verified commit:** 환경 사건은 즉시 쓰되, robot-caused event는 target-conditioned pixel verifier 또는 measured joint state가 명령 결과를 확인한 뒤에만 쓴다.
4. **State-triggered read:** state가 바뀌거나 subgoal action budget이 끝날 때만 template/VLM이 다음 language subgoal을 생성한다.
5. **Unchanged executor:** subgoal을 instruction prompt에 붙이고, 언어로 모호한 spatial fact는 box/outline으로 현재 image에 렌더링해 $\pi_{0.5}$에 전달한다.

아래 Figure 2를 고른 이유는 fast write, verified commit, explicit task state, event-triggered read가 서로 다른 clock으로 동작하는 전체 구조와 실제 blink-count timeline을 함께 보여주기 때문이다.

# 핵심 그림

![카메라 프레임을 빠르게 처리해 검증된 사건만 task state에 기록하고 상태 변화 때 VLA subgoal을 갱신하는 ReflexMem 구조](/papers/assets/vla/reflexmem-fast-verified-memory-for-agentic-vla-policies/architecture.png)

> 원 논문 Figure 2 원본(CC BY 4.0). 출처: [arXiv HTML Figure 2](https://arxiv.org/html/2611.38435#S2.F2). 캡션: write path는 모든 observation frame의 perception signal에서 사건을 검출하고 robot-caused event를 검증한 뒤 task state에 commit하며, read path는 commit 시점에만 다음 subgoal을 만든다.
>
> 입력은 카메라·proprioception stream과 instruction이다. perception program이 빠른 candidate event를 만들고 verifier가 실제 실행 결과를 gate한다. 갱신된 explicit state는 template/VLM writer를 거쳐 language subgoal과 rendered visual cue가 되며, 기존 $\pi_{0.5}$가 action chunk를 출력한다. 학습 시 새 task에는 program/configuration과 경우에 따라 verifier·executor fine-tuning이 필요하지만, 추론 시 큰 VLM을 write loop에 두지 않는 점이 기존 symbolic-memory VLA와 다르다.

# Experiments / Results

## 주요 실험 결과

| 동일 benchmark protocol / 성공률 (%, ↑)              |                          비교 기준 |           ReflexMem |    차이 | 출처            |
| ---------------------------------------------------- | ---------------------------------: | ------------------: | ------: | --------------- |
| RoboMME 16 tasks 평균, 800 episodes                  |                  SimpleMemVLA 88.3 |                92.9 |  +4.6%p | Table 1         |
| RMBench M(1), 동일 10 fixed seeds/task               |                         Mem-0 53.0 |                88.0 | +35.0%p | Table 2         |
| 실제 bean scooping, 동일 robot/session, 30 trials    | $\pi_{0.5}$ + subtask history 50.0 |               100.0 | +50.0%p | Figure 6 / §4.3 |
| RoboMME, policy가 전 action을 실행하는 검증 ablation |                  timed commit 47.0 | pixel verifier 80.9 | +33.9%p | §4.4            |

RoboMME 92.9%에는 9개 task에서 agent-written motion routine이 쓰이고, 5개 task에서는 routine 비중이 77–100%라 memory와 순수 VLA control 성능을 완전히 분리해 읽어야 한다. 논문은 policy가 실행하는 11개 task만 따로 비교해 ReflexMem 93.3%, SimpleMemVLA 90.2%를 보고한다. 실제 hidden-object recall은 ReflexMem과 MemER가 모두 30/30이라 차이가 없고, 짧은 blink와 반복 scoop가 결합된 task에서만 100% 대 40–50%로 분리된다. write cost는 실제 robot RTX 4090에서 frame당 0.16 ms이며, RoboMME의 unchanged-state decision은 policy 단독 75 ms 대비 82 ms다(Table 3).

# Limitations / Discussion

저자가 명시하듯 task configuration은 아직 runtime에 자동 생성되지 않고 task별로 작성된다. RoboMME의 높은 전체 수치는 일부 task에서 policy 바깥 motion routine이 실행을 크게 담당하므로 end-to-end VLA 향상으로 해석하면 안 된다. perception program과 verifier는 알려진 signal·region·event schema에 의존하고, 조명·camera shift 실험은 작고 통제된 perturbation이다. open-world에서 새 사건 종류가 등장하거나 detector가 조용히 실패할 때 state가 틀리는 문제, 여러 사실을 조합하는 RMBench 상위 tier, 장기간 state drift는 남아 있다.

# 내가 이해한 핵심

기억은 “무엇을 얼마나 오래 저장할까” 이전에 “세계가 바뀐 순간을 놓치지 않았는가”와 “명령이 아니라 결과를 썼는가”의 문제다. ReflexMem은 VLA memory를 고속 event sourcing과 검증된 state transition 문제로 다시 정의한다.

# 다음에 연결해서 읽을 논문

- [RoboMME](https://arxiv.org/abs/2603.04639): memory 유형별 VLA 실패를 분해한 주 평가 benchmark
- [RMBench](https://arxiv.org/abs/2603.01229): 단일·다중 과거 사실 의존 manipulation benchmark
- [SimpleMemVLA](https://arxiv.org/abs/2609.05533): video context를 policy 내부에 넣는 강한 perceptual-memory 기준
- [EventVLA](https://arxiv.org/abs/2606.20092): 상태 변화 anchor를 쓰는 event-driven VLA memory
