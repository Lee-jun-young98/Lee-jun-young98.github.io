---
title: "GPS-VLA: Grounded Perceptual and Symbolic Memory for VLA Models"
date: 2026-12-10
paper_monitor: true
tags: ["paper-review", "VLA", "Robotics"]
venue: "확인 필요"
authors: "Kumar Manas, Sanjay Haresh, Pankhuri Vanjani, Zhuoyue Li, Rudolf Lioutikov, Georgia Chalvatzaki"
paper: "https://arxiv.org/abs/2612.14078"
code: ""
project: "https://kumarmanas.github.io/GPS-VLA/"
thumbnail: "/papers/assets/vla/gps-vla-grounded-perceptual-symbolic-memory/architecture.svg"
---

# 한 줄 요약

GPS-VLA는 episode의 시각 세부를 512 token에 보존하는 perceptual memory와 객체·사건·goal을 추적하는 symbolic memory를 서로 다른 경로로 $\pi_{0.5}$에 주입해 실제 memory task 성공률을 8.3%에서 75.0%로 높인다.

# 논문 정보

- 제목: GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models
- 저자: Kumar Manas, Sanjay Haresh, Pankhuri Vanjani, Zhuoyue Li, Rudolf Lioutikov, Georgia Chalvatzaki
- 발표: 확인 필요 (arXiv v1, 2026-12-08; 2026-12-10 신규 목록에서 확인)
- 링크: [arXiv](https://arxiv.org/abs/2612.14078) · [HTML](https://arxiv.org/html/2612.14078)
- 코드/프로젝트: [Project](https://kumarmanas.github.io/GPS-VLA/) (코드는 논문 공개 시점 기준 미공개)
- 키워드: long-horizon manipulation, perceptual memory, symbolic memory, partial observability, goal grounding

# 핵심 아이디어

긴 조작에는 과거의 모양·경로 같은 **시각적 세부**와, 가려진 물체가 어느 container 안에 있는지·몇 번 행동했는지 같은 **명시적 사실**이 모두 필요하다. GPS-VLA는 이를 하나의 context에 섞지 않는다. perceptual memory는 전체 episode에서 고르게 고른 최대 128 frame을 4 token씩 압축해 action expert 전 층을 직접 조절하고, symbolic memory는 객체 관계·event·goal progress record를 language prefix token으로 넣는다. 학습 전용 goal-cell loss는 action representation이 현재 frontier goal의 위치를 가리키게 해 record가 단순히 입력만 되고 무시되는 것을 막는다.

# VLA 관점에서 중요한 이유

frame memory만으로는 container가 움직인 뒤 그 안의 물체 identity를 추적하기 어렵고, symbol만으로는 demonstration의 곡선 경로나 정밀한 자세를 보존할 수 없다. GPS-VLA는 두 memory의 **정보 형식뿐 아니라 action에 들어가는 위치도 분리**한다. 시각 history는 flow action expert를 layer-wise로 modulation하고, symbolic state는 VLM prefix에서 의미 추론을 담당한다. memory의 역할과 policy interface를 함께 설계했다는 점이 long-horizon VLA에 중요하다.

# Robot / Embodied Setting

simulation은 RoboMME 16개 non-Markovian task(temporal/spatial/object/procedural memory, 최대 1,000 step 이상), RoboMME-Plus zero-shot shift, LIBERO-Mem 10개 task, 일반 LIBERO 4개 suite를 사용한다. 실제 평가는 fixed side camera와 wrist camera를 가진 Franka Droid에서 `Plant`(두 번 흙 퍼기), `Pot Timer`(약 30초 기다리기), `Sponge`(표시 없는 원위치 회상) 세 과제를 각 20회 수행한다. 실제 model은 task당 teleoperation 50개로 학습하고 15 Hz 비동기 control을 유지한다.

# Method

1. **Perceptual compression:** frozen SigLIP frame feature 64개를 reconstruction-pretrained compressor가 4개 token으로 줄인다. episode 전체 archive에서 첫/current frame을 포함해 최대 128개를 균일 표본화한다.
2. **Dual-clock encoding:** 각 frame에 absolute index와 $\log(1+t-i)$ 형태의 recency를 함께 넣어 긴 episode 위치와 최근 변화의 세밀도를 동시에 보존한다.
3. **Action modulation:** 512 memory token을 instruction과 matching한 뒤 grouped-query cross-attention으로 action expert의 18개 layer에서 읽고, FiLM scale/shift로 normalized hidden state를 조절한다.
4. **Symbolic records:** parameter-free writer가 front-view, end-effector pose, gripper opening에서 object relation, event, belief, goal status/location을 갱신한다. log-odds와 persistent ID로 occlusion 뒤에도 관계를 유지하고 learned reader가 record당 한 token을 VLM prefix에 넣는다.
5. **Goal-cell supervision:** 첫 action token에서 16×16 image grid의 frontier goal 위치를 예측하는 auxiliary loss를 flow-matching loss에 더한다. head는 추론 때 제거되지만 symbolic record가 실제 action representation에 spatially grounding되도록 학습한다.

아래 Figure 2를 고른 이유는 두 memory가 같은 관측에서 만들어지면서도 **symbol은 VLM prefix로, frame history는 action expert 전 층으로 들어가는 비대칭 interface**와 학습 전용 goal-cell head를 한 그림에 보여 주기 때문이다.

# 핵심 그림

![Front와 wrist image에서 symbolic record token과 512개 perceptual memory token을 만들고 각각 VLM prefix와 action expert layer에 주입하는 GPS-VLA 구조](/papers/assets/vla/gps-vla-grounded-perceptual-symbolic-memory/architecture.svg)

> 원 논문 Figure 2 원본. 출처: [arXiv HTML Figure 2, §3](https://arxiv.org/html/2612.14078#S3.F2), 라이선스: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 캡션: orange symbolic path는 object/event/goal record를 language prefix token으로 만들고, blue perceptual path는 frame당 4 token과 time/recency code를 fixed 512-token bank로 압축해 action expert를 cross-attention과 FiLM으로 조절한다.
>
> 입력은 front/wrist RGB, robot state, instruction이다. symbolic writer는 coarse task state를 causal하게 갱신하고 reader가 record token을 만든다. perceptual compressor는 episode의 appearance와 motion을 보존한다. $\pi_{0.5}$ action expert는 두 정보를 서로 다른 지점에서 받아 flow-matching action chunk를 생성한다. 학습 때만 goal-cell head가 frontier record의 image cell을 맞히므로, 기존의 단순 record concatenation과 달리 symbolic state가 action의 spatial target에 연결된다.

# Experiments / Results

## 주요 실험 결과

| 동일 평가 설정 / 성공률 (%, ↑)            | GPS-VLA |               비교 기준 |    차이 | 출처      |
| ----------------------------------------- | ------: | ----------------------: | ------: | --------- |
| RoboMME 16-task 평균, benchmark data만    |    77.7 |       PonderPounce 60.8 | +16.9%p | Table 1   |
| RoboMME 16-task 평균, 추가 생성 data 사용 |    86.0 |       PonderPounce 75.5 | +10.5%p | Table 1   |
| LIBERO-Mem 10-task, unseen initial states |    66.8 |               HeLM 58.5 |  +8.3%p | Figure 4a |
| 실제 3-task 전체, 60 rollout              |    75.0 | matched $\pi_{0.5}$ 8.3 | +66.7%p | Figure 3  |
| RoboMME, benchmark data만: dual memory    |    77.7 |      symbolic-only 57.8 | +19.9%p | Table 2   |
| RoboMME, benchmark data만: dual memory    |    77.7 |    perceptual-only 50.1 | +27.6%p | Table 2   |

RoboMME의 benchmark-only 비교는 같은 1,600 demonstration을 사용하며 GPS-VLA는 3.4B, PonderPounce는 12.6B다. 추가-data 설정은 GPS-VLA 2.2× data와 PonderPounce 9× data이므로 동일 data budget 비교는 아니다. 실제 `Plant`는 20/20, `Pot Timer`는 16/20 full-task success이고, `Sponge`는 plate에서 19/20 회수했지만 정확한 원위치 복귀는 9/20이다. policy call은 A100에서 220 ms로 memory-free $\pi_{0.5}$의 77 ms보다 느리지만 buffered asynchronous execution으로 15 Hz control을 유지한다.

# Limitations / Discussion

symbolic writer는 알려진 object color, camera calibration, task template과 rule에 의존해 open-world로 바로 일반화되지 않는다. RoboMME-Plus zero-shot shift에서는 최고이지만 절대 성공률이 4.3%에 불과하고, 추가 object/occluder가 잘못된 record를 쓰게 할 수 있다. 두 memory 사이의 모순을 자동 검증하지 않으며 실패의 58%가 잘못된 object/target/container 선택이다. 균일 frame sampling은 짧은 event를 놓칠 수 있고, precise peg insertion 같은 실행 문제는 올바른 memory만으로 해결되지 않는다. frame compression 때문에 compute가 3.8에서 7.1 TFLOPs/call로 증가한다.

# 내가 이해한 핵심

GPS-VLA의 메시지는 memory를 길게 만드는 것보다 **기억할 대상에 맞는 표현과 읽기 경로를 고르는 것이 중요하다**는 것이다. motion과 appearance는 dense visual token이, event와 relation은 persistent record가 잘 다룬다. 그리고 record가 action으로 이어지는지는 별도의 grounding objective로 보장해야 한다.

# 다음에 연결해서 읽을 논문

- [RoboMME](https://arxiv.org/search/?query=RoboMME&searchtype=all): temporal, spatial, object, procedural memory를 분리한 주 평가 benchmark
- [ECoMEM](https://arxiv.org/search/?query=ECoMEM&searchtype=all): learned reader로 explicit record를 VLA에 넣는 가까운 선행 연구
- [MemoryVLA](https://arxiv.org/abs/2508.19236): perceptual-cognitive memory를 쓰는 VLA
- [StateWAM](https://arxiv.org/abs/2612.11841): 3D current state와 event snapshot을 결합한 persistent WAM
