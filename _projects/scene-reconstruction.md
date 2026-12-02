---
title: "Physics-Grounded World Model — 주행 영상을 에이전트의 훈련장으로"
lede: "영상 생성 world model은 사실적이지만 부딪힐 수 없다. 공개 주행 데이터(Alpamayo)를 물리가 깔린 명시적 3D 월드로 재구성하고, 그 위에서 주행 에이전트를 폐루프로 돌렸다. 그리고 장면마다 몇 시간씩 걸리던 재구성을 feed-forward(STORM)로 수 초까지 끌어내렸다."
category: robotics
order: 2
tags: ["3DGS", "STORM", "Feed-forward", "Alpamayo", "Genesis Nyx", "Real2Sim"]
repo: "https://github.com/i1uvmango/Genesis_AI_Sim2real_Real2sim"
demo: "https://i1uvmango.github.io/Genesis_AI_Sim2real_Real2sim/"
demo_label: "라이브 기록 ↗"
thumb: /assets/scene_recon/weather_sheet.jpg
hero: /assets/scene_recon/weather_sheet.jpg
hero_alt: "같은 Alpamayo 재구성 월드를 맑음·흐림·비·안개·노을로 렌더한 날씨 변화 시트"
hero_caption: "같은 Gaussian 월드 하나를 재학습 없이 날씨 5종으로 렌더한 것. 월드가 명시적이면 조건은 렌더 단계에서 바꿀 수 있다 — 에이전트에게는 같은 도로의 다른 날씨 훈련 데이터가 된다."
summary: "NVIDIA 공개 주행 데이터 Alpamayo를 물리 충돌이 깔린 명시적 3D 월드로 재구성해 Genesis에서 폐루프 주행. 장면별 최적화(1.76시간/장면)를 STORM feed-forward로 fine-tune해 nuScenes zero-shot 깊이 오차 0.51→0.25로 개선. Tesla의 암시적(영상 생성) 노선과 대비되는 명시적 world model 연구."
---

<div class="callout" markdown="1">
🚗 **라이브 연구 기록** — 이 글은 요약본이다. 날짜별 진행 기록과 더 많은 주행·재구성 영상은 인터랙티브 사이트 <b><a href="https://i1uvmango.github.io/Genesis_AI_Sim2real_Real2sim/">Real Drive to Closed-Loop Scene ↗</a></b> 에서 직접 볼 수 있다.
</div>

## World model에는 두 갈래가 있다

주행 에이전트를 학습·평가하려면 세계가 필요하다. 지금 업계의 답은 둘로 갈린다.

| | 암시적 — 영상 생성 | 명시적 — 3D 재구성 + 물리 |
|---|---|---|
| 대표 | Tesla Neural World Simulator · Reality View | 우리, NVIDIA NuRec·STORM 계열 |
| 장점 | 사실적, 데이터만 있으면 무한 생성 | **충돌·접촉이 있다** — 에이전트가 부딪히고 배운다 |
| 약점 | 물리 collider가 없음 | 장면별 재구성 비용, 경로 밖 시점 품질 |

영상 생성은 화면을 만들 뿐 바퀴가 닿을 노면이 없다. 우리는 **에이전트가 들어가 달릴 수 있는 명시적 월드**를 택했다. 이 연구의 두 축은 분명하다 — ① 주행 영상 한 번으로 그 월드를 만들고, ② 생성 모델은 월드의 본체가 아니라 보조로만 쓴다. 이 분업이 경쟁 포인트다.

## 주행 영상 → 명시적 3D 월드

재료는 NVIDIA가 공개한 자율주행 데이터셋 **Alpamayo**(PhysicalAI-AV)의 한 clip — 카메라 여러 대와 LiDAR로 도심을 주행한 20초 구간. 이것을 세 층의 분업으로 월드로 만든다.

> **큰 틀은 지도가, 세부는 LiDAR가, 색은 사진이 맡는다.**

| 층 | 출처 | 맡는 것 |
|---|---|---|
| 큰 틀 | HD map · 건물 외곽 | 절대 좌표, 차도·차선, 못 본 건물 뒷면 |
| 세부 형상 | LiDAR | 노면 요철, 연석, 나무, 건물 앞면 |
| 색·질감 | 주행 영상 | 바닥은 mesh 위 2DGS, 나무·건물은 자유 3DGS |

<video autoplay loop muted playsinline preload="metadata" width="100%" poster="/assets/scene_recon/alpamayo_photo_vs_render.jpg">
  <source src="/assets/scene_recon/alpamayo_drive.mp4" type="video/mp4">
</video>

*Alpamayo 전체 clip을 재구성한 월드 주행. 장면별 최적화(v4) 기준 학습 제외 시점 PSNR 22.55, SSIM 0.821.*

실제 사진과 재구성 결과를 같은 시점에서 비교하면 — 도로·차선·건물 구조가 재현되고, 움직이는 차량은 마스크로 빠진다:

<img src="/assets/scene_recon/alpamayo_photo_vs_render.jpg" alt="Alpamayo 실제 사진과 재구성 렌더 비교" loading="lazy">

## Physics-grounded — 에이전트가 들어가 달린다

3DGS는 visual layer다. 예쁘게 보여도 차는 뚫고 떨어진다. 그래서 화면(Gaussian)과 **충돌 mesh(collider)를 같은 좌표에 정합**해 한 몸으로 움직이게 하는 것이 이 월드의 핵심이다. 화면은 Genesis의 Gaussian 렌더러 **Nyx**가, 물리는 collider가 맡는다.

그 위에서 **Alpamayo 주행 모델을 폐루프로** 돌렸다. 고리는 이렇다 — ① 맵을 차의 카메라 포즈에서 렌더하고 → ② 주행 모델이 그 화면을 보고 주행 궤적과 추론(CoT)을 내고 → ③ 그 궤적대로 차가 움직여 다음 프레임을 만든다. 모델의 조작이 다음 입력 화면을 바꾸는, 영상 생성 월드로는 할 수 없는 명시적 월드만의 증명이다.

<video controls muted playsinline preload="none" width="100%" poster="/assets/scene_recon/realityview_equiv.jpg">
  <source src="/assets/scene_recon/cot_closedloop.mp4" type="video/mp4">
</video>

*우리 월드 안에서 Alpamayo 모델이 직접 주행하는 폐루프. 화면에 모델의 계획 궤적·신호 판단·CoT 추론 문장이 함께 뜬다. 마주 오는 차량 구간을 통과한다.*

여기서 한계도 분명해진다. 학습 카메라가 지나간 경로 위에서는 선명하지만, **차로를 바꿔 경로를 벗어나면 화질이 무너진다**. 에이전트 훈련에는 바로 그 "벗어난 시점"이 필요하다. 이 문제가 뒤의 두 절을 끌고 간다.

## 생성 모델의 자리 — 본체가 아니라 보조

생성 모델을 안 쓰는 게 아니다. **기하는 언제나 명시적으로 두고**, 생성은 그 위를 덮는 자리에만 쓴다.

- **Difix 증류 (학습 중)** — 경로 밖 시점의 깨진 렌더를 diffusion 모델로 고쳐 학습 데이터에 되돌려 넣어, 맵 자체의 경로 밖 품질을 올린다.
- **실시간 Difix3D+ (렌더 뒤, 선택)** — Tesla Reality View에 대응하는 구성. 매 프레임 맵 렌더를 Difix에 한 번 통과시켜 노면 글자·창문·하늘 경계를 사진에 가깝게 다듬는다(렌더 약 21ms + 보정 약 76ms/프레임). 다만 PSNR은 17.72→17.42로 떨어진다 — 실제와 다른 세부를 그려 넣는 대가다. 그래서 화면 품질용 선택지일 뿐, **그 아래 기하와 물리는 항상 명시적 맵이 쥐고 있다.**
- **날씨 합성 (렌더 뒤)** — 맑은 날 한 번 찍은 월드를 재학습 없이 맑음·흐림·비·안개·노을로 바꾼다(위 히어로 이미지). 절차적 하늘·깊이 안개·젖은 노면 반사를 렌더 출력에 합성할 뿐 Gaussian은 그대로. 같은 도로의 다른 날씨 — 에이전트에게는 공짜로 늘어난 훈련 조건이다.

## STORM — 장면별 최적화에서 feed-forward로

가장 큰 병목은 속도다. 장면 하나를 재구성하는 데 **1.76시간**이 든다(RTX 4090). 월드를 데이터셋 규모로 찍어내려면 이대로는 안 된다. 그래서 feed-forward 모델 **STORM**(ICLR 2025, 100M 파라미터 — 사진 12장을 한 번 통과시켜 2초 구간의 Gaussian을 바로 출력)으로 방향을 틀었다.

공개 STORM 가중치(Waymo 앞 3대로 학습)를 Alpamayo에 그대로 쓰면 2초 구간을 **160ms**에 만들지만 PSNR 17.8, 깊이가 LiDAR보다 1.4배 멀게 나온다 — Waymo 카메라 배치에 맞춰 거리 감각을 배웠기 때문이다. 그래서 **우리 카메라 배치(사방 5대)로 fine-tune**했다.

<video autoplay loop muted playsinline preload="metadata" width="100%" poster="/assets/scene_recon/nuscenes_storm.jpg">
  <source src="/assets/scene_recon/storm_finetune_compare.mp4" type="video/mp4">
</video>

*STORM fine-tune 전(위)과 후(아래). Alpamayo 50개 clip·사방 5대·20,000 step·약 20시간·RTX 4090 1대.*

| fine-tune 효과 | 전 | 후 |
|---|---:|---:|
| 검증 clip PSNR | 17.16 | **22.27** (정면 24.89 — 논문의 nuScenes 24.90과 동급) |
| 학습에 안 쓴 clip | 16.46 | 21.85 |
| **한 번도 안 본 nuScenes mini** | 20.55 | 22.04 |
| nuScenes 정면 깊이 오차 (AbsRel) | 0.51 | **0.25** |

한 번도 본 적 없는 nuScenes에서 깊이 오차가 절반으로 준 것 — prior가 실제로 일반화한다는 신호다.

핵심 질문은 경로 밖 시점이다. 정면 카메라를 옆으로 0·1·2·3m 옮겨 LiDAR 깊이 오차(AbsRel)를 쟀다:

| 정면 좌측 이동 | 0m | 1m | 2m | 3m |
|---|---:|---:|---:|---:|
| fine-tune 전 STORM | 0.887 | 0.893 | 0.957 | 1.073 |
| **fine-tune 후 STORM** | 0.197 | 0.206 | 0.242 | 0.303 |
| 장면별 맵 (1.76h/장면) | 0.130 | 0.129 | 0.137 | 0.157 |

fine-tune이 경로 밖 오차를 4배 이상 줄여 장면별 맵에 바짝 붙였다 — **장면당 1.76시간이 2초 구간당 160ms로**. 아직 2m 넘게 벗어나면 장면별 맵보다 빨리 무너지고, 입력 해상도(240×160)·자기 차 본넷 잔상이 남는다. 다음 연구 지점은 **경로 밖 시점을 학습 신호로 직접 넣고, 렌더 보정기를 feed-forward 고리에 묶는 것** — 시뮬레이터에서 사진 없이 포즈만으로 월드를 생성하기 위한 조건이다.

<video controls muted playsinline preload="none" width="100%" poster="/assets/scene_recon/storm_vs_perscene_frames.jpg">
  <source src="/assets/scene_recon/storm_vs_perscene.mp4" type="video/mp4">
</video>

*feed-forward STORM(좌)과 장면별 최적화(우). 속도 수천 배 차이를, 품질 격차를 좁히며 메워 가는 중.*

## Tesla와 같은 지점에서, 다른 길

2026년 11월 Tesla가 배포한 FSD v15 **Reality View**는 운전자 화면을, 차 위 가상 카메라에서 본 사실적인 실시간 생성 영상으로 바꿔 화제가 됐다. 손가락으로 화면을 돌리면 시점이 바뀐다 — 3D 장면 없이 영상 생성 모델이 그린다. 우리 월드에서 같은 동작을 재현해봤다: 맵에서 카메라를 추종 시점 → 위 → 옆 100° → 탑뷰로 돌리며 렌더하고, 필요하면 Difix3D+로 다듬는다.

<video controls muted playsinline preload="none" width="100%">
  <source src="/assets/scene_recon/viewswitch.mp4" type="video/mp4">
</video>

*주행 중 시점 전환. 추종 시점까지는 맵이 유지되고, 본 적 없는 각도로 크게 돌리면 번진다(명시적 맵의 정직한 한계). 자차는 Genesis 차량 mesh로 함께 렌더된다.*

공개 자료를 분해해 우리 위치를 표로 정리했다.

| | Tesla Reality View | 우리 — 맵 + Difix3D+ | 다음 — STORM |
|---|---|---|---|
| 3D 방식 | 영상 생성 (명시적 맵 없음, 추정) | 명시적 3DGS 맵 | feed-forward 맵 |
| **물리 collider** | **없음 (영상만)** | **있음 — 폐루프 주행** | **있음** |
| 장면 준비 | 없음 | 1.76시간/장면 | **160ms/2초 구간** |
| 프레임당 | ~28ms (36fps) | ~21ms (+보정 76ms) | ~21ms |
| 폐루프 | World Simulator (별도) | 됨 (Alpamayo CoT) | fine-tune 후 |

방향의 수렴이 흥미롭다. Tesla는 "차량 움직임은 거의 직선이라 장면별 3DGS는 새 시점에서 깨진다"며 feed-forward(GGS)로 갔고(ICCV 2025), 우리도 같은 진단 끝에 STORM feed-forward로 갔다. 결정적 차이는 하나다 — **Tesla는 사실적 화면을 위해 3D와 물리를 포기(영상 생성)했고, 우리는 물리 collider를 끝까지 유지한다.** 그들의 화면에는 부딪힐 것이 없고, 우리 화면에는 있다. Tesla 공식 자료는 [FSD v15 소개](https://x.com/Tesla/status/2124222447855743019)와 [ICCV 2025 발표](https://www.youtube.com/watch?v=IRu-cPkpiFk)에서 볼 수 있다.

---

광운대학교 Deep Imaging & Graphics Lab (2026.09–). 날짜별 전체 기록은 [라이브 사이트](https://i1uvmango.github.io/Genesis_AI_Sim2real_Real2sim/)에, 제어 정책 쪽 이야기는 [Genesis Real2Sim]({{ '/projects/genesis-real2sim/' | relative_url }}) 글에서 이어진다.
