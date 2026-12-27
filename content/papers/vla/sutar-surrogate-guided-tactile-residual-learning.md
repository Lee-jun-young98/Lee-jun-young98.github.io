---
title: "SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models"
date: 2026-12-27
paper_monitor: true
tags:
  - "paper-review"
  - "VLA"
  - "Robotics"
venue: "확인 필요"
authors: "Bo Yin, Jingyun Chang, Yifan Chen, Kaiyou Song"
paper: "https://arxiv.org/abs/2612.40558v1"
code: "https://github.com/FCCYIN/SuTaR"
project: "https://fccyin.github.io/sutar-project/"
thumbnail: "/papers/assets/vla/sutar-surrogate-guided-tactile-residual-learning/overview.svg"
---

# 한 줄 요약

촉각 보정 후보를 현재 VLA의 행동 예측으로 검증해 어댑터의 학습 표적으로 삼고, 배포 시에는 학습된 어댑터만으로 행동을 생성한다.

# 논문 정보

- 제목 — SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models
- 저자 — Bo Yin, Jingyun Chang, Yifan Chen, Kaiyou Song
- 발표 — 2026년 12월 24일 arXiv v1 제출, 학회 게재 여부 확인 필요
- 링크 — [arXiv](https://arxiv.org/abs/2612.40558v1) · [원문 HTML](https://arxiv.org/html/2612.40558v1)
- 코드/프로젝트 — [저자 저장소](https://github.com/FCCYIN/SuTaR) · [로봇 시연](https://fccyin.github.io/sutar-project/)
- 키워드 — 시촉각, 접촉 조작, 잔차 어댑터, 플로 매칭

# 핵심 아이디어

시연 행동에 대한 최종 오차만으로 학습하면 어느 층의 촉각 보정이 실제로 예측을 개선했는지 직접 알기 어렵다. SuTaR는 서러게이트로 각 층의 잔차를 함께 바꿔 볼 후보를 고르고, 현재 정책을 한 번 더 실행해 그 후보가 시연 행동에 대응하는 속도 예측 오차를 줄였는지 확인한다. 통과한 후보의 전체 잔차를 어댑터가 재현하도록 학습한다.

# VLA 관점에서 중요한 이유

영상에서 비슷해 보이는 삽입 상황도 그리퍼가 느끼는 접촉에 따라 전진, 재정렬, 놓기 중 필요한 행동이 달라진다. 동일한 촉각 어댑터를 쓰는 TRA와 비교하므로, 센서를 추가하는 효과에 더해 검증으로 만든 중간 학습 표적의 효과를 살펴볼 수 있다.

# Robot / Embodied Setting

- 입력은 영상, 언어 지시, 고유감각 상태와 그리퍼의 촉각 이미지다. 행동 전문 모듈이 연속 행동 청크를 생성한다.
- 시뮬레이션은 UniVTAC 6개 접촉 태스크에서 태스크당 시연 50개로 학습하고, 방법별로 태스크당 100회 평가한다.
- 실로봇은 Xense 시촉각 그리퍼를 장착한 UR 단일 팔과 Tianji 양팔 플랫폼을 사용한다. 병 세우기, 페그 삽입, 이더넷 커넥터 결합을 방법별로 각 25회 평가한다. 병 위치는 무작위화하고 나머지 두 태스크의 초기 배치는 고정한다.

# Method

행동 전문 모듈의 네 블록에 촉각 교차 어텐션 어댑터를 삽입한다. 고정된 촉각 인코더가 센서 뷰별 토큰을 만들고, 각 어댑터가 은닉 상태를 쿼리로 사용해 촉각 잔차를 계산한다. 그림 2를 재구성한 아래 도식에서 학습 시 후보 검증과 배포 시 행동 생성 경로를 구분했다.

# 핵심 그림

![SuTaR 학습에서 기본 정책 실행, 촉각 잔차 후보 탐색, 정책 재검증 및 어댑터 감독이 이어지고 배포 시 센서 입력에서 행동 청크를 바로 생성하는 흐름](/papers/assets/vla/sutar-surrogate-guided-tactile-residual-learning/overview.svg)

> 원문 Figure 2·3과 Algorithm 1을 바탕으로 재구성한 도식. 한 장에서 두 번의 정책 실행과 배포에 남는 경로를 확인할 수 있어 실험 사진 대신 구조도를 골랐다. [원문 §3](https://arxiv.org/html/2612.40558v1#S3)

- **센서 입력 → 촉각 잔차 → 행동 전문 모듈.** 어댑터는 촉각 토큰에 대한 교차 어텐션 출력을 스칼라 게이트로 조절한 $R_\ell$을 은닉 상태에 더한다. 식 (1)의 $H'_\ell=H_\ell+R_\ell$이 이 결합을 나타낸다.
- **학습.** 후보 증분을 더하지 않은 실행에서 속도 $V(0)$과 블록별 특징을 얻는다. 서러게이트는 이 특징을 바탕으로 낮은 차원의 후보 $q$가 속도를 얼마나 바꿀지 예측한다. 선택된 후보를 실제 정책에 주입해 속도를 다시 구한다. 두 속도의 차이는 서러게이트의 표적이 되고, 식 (9)의 상대 오차 감소 조건을 통과한 후보만 식 (11)의 어댑터 표적이 된다. 정책은 기존 플로 매칭 손실에 잔차 표적 손실의 0.1배를 더해 학습한다.
- **배포.** 시각·언어·고유감각과 촉각 토큰을 입력받아 학습된 잔차가 네 블록에 더해진다. 행동 전문 모듈은 이 상태에서 행동 청크를 생성한다. 서러게이트와 후보 탐색은 학습 단계에서만 쓰인다.

# Experiments / Results

## 주요 실험 결과

TRA-G·TRA-S는 각각 GR00T·SmolVLA에 SuTaR와 같은 촉각 아키텍처를 붙이되 플로 매칭 손실만으로 학습한 대조군이다. 모든 비교는 같은 행의 평가 설정을 공유한다.

| 평가 조건 및 지표                             |       SuTaR |                비교 기준 |      차이 | 출처 |
| --------------------------------------------- | ----------: | -----------------------: | --------: | ---- |
| UniVTAC 6개 평균 성공률 (%, ↑), GR00T 기반    |       72.0% |              TRA-G 60.2% |   +11.8%p | 표 1 |
| UniVTAC 6개 평균 성공률 (%, ↑), SmolVLA 기반  |       69.0% |              TRA-S 40.0% |   +29.0%p | 표 1 |
| 실로봇 3개 평균 성공률 (%, ↑), GR00T 기반     |       62.7% |              TRA-G 49.3% |   +13.4%p | 표 2 |
| 실로봇 3개 평균 성공률 (%, ↑), GR00T 기반     |       62.7% |              GR00T 26.7% |   +36.0%p | 표 2 |
| UR 페그 삽입 성공률 (%, ↑), 방법당 25회       | 84% (21/25) |        TRA-G 64% (16/25) |     +20%p | 표 2 |
| 실로봇 3개 접촉 오류 동반 실패 합계 (회, ↓)   |           9 |                 TRA-G 20 | 11회 감소 | 표 2 |
| 실로봇 3개 평균 성공률 (%, ↑), 후보 탐색 비교 |       62.7% | 제한된 무작위 후보 52.0% |   +10.7%p | 표 3 |

평균 성공률 차이는 논문 표의 표시값 기준이다. 동일한 촉각 구조를 쓴 TRA-G 대비 실로봇에서 가장 큰 태스크별 개선은 페그 삽입에서 나타났다. 접촉 오류는 저자가 실패 시행에 수동으로 표시했으며, 전체 실패의 일부다. [원문 §4, 표 1–3](https://arxiv.org/html/2612.40558v1#S4)

# Limitations / Discussion

후보 채택 기준은 시연에 대한 속도 오차라서 실제 조작 성공까지 보장하지 않는다. 양팔 커넥터 결합 성공률은 36%로, 접촉 신호를 관측해도 두 팔의 상대 자세를 조정하기 어려운 사례가 남았다. 페그와 커넥터의 초기 배치가 고정돼 있어, 이 실험으로 배치 변화에 대한 일반화 범위를 판단하기는 어렵다.

# 내가 이해한 핵심

동일한 촉각 신호를 처리하더라도 학습할 때 어떤 잔차가 행동을 개선하는지 직접 보여주는 것이 성능에 영향을 준다. 중요한 대조군은 센서가 없는 GR00T와 함께, 배포 아키텍처가 같은 TRA다.

# 다음에 연결해서 읽을 논문

- [ForeTac-VLA](/papers/vla/foretac-vla-forecasting-based-tactile-vision-language-action-model) — 촉각 예측을 사용하는 정책과 검증된 촉각 잔차를 학습하는 정책을 비교할 수 있다.
- [TacDyn-WAM](/papers/vla/tacdyn-wam-implicit-tactile-dynamics-for-visuo-tactile-world-action-models) — 촉각 역학을 월드 모델의 표현으로 다루는 접근이다.
