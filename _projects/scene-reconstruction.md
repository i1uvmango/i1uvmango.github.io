---
title: "Physics-Grounded World Model — 주행 영상을 에이전트의 훈련장으로"
lede: "영상 생성 world model은 사실적이지만 부딪힐 수 없다. 주행 한 번을 명시적인 3D 월드(보이는 것 + 충돌 형상)로 재구성해, 그 위에서 주행 에이전트를 폐루프로 돌렸다. 생성 모델은 월드의 본체가 아니라 보조로 쓴다."
category: robotics
order: 2
tags: ["3DGS", "2DGS", "Real2Sim", "Genesis Nyx", "Difix", "STORM"]
repo: "https://github.com/i1uvmango/Genesis_AI_Sim2real_Real2sim"
thumb: /assets/scene_recon/weather_sheet.jpg
hero: /assets/scene_recon/weather_sheet.jpg
hero_alt: "같은 재구성 씬을 맑음·흐림·비·안개·노을로 렌더한 날씨 변화 시트"
hero_caption: "같은 Gaussian 월드 하나를 재학습 없이 날씨 5종으로 렌더한 것. 월드가 명시적이면 조건은 렌더 단계에서 바꿀 수 있다."
summary: "주행 1회 영상·LiDAR로 372m 도로를 물리 충돌이 깔린 명시적 3D 월드로 재구성. Genesis 폐루프 주행, 재학습 없는 날씨 변환까지. Tesla의 암시적(영상 생성) 노선과 대비되는 명시적 world model 연구."
---

## World model에는 두 갈래가 있다

주행 에이전트를 학습·평가하려면 세계가 필요하다. 지금 업계의 답은 둘로 갈린다.

| | 암시적 — 영상 생성 | 명시적 — 3D 재구성 + 물리 |
|---|---|---|
| 대표 | Tesla Neural World Simulator, Reality View | 우리, NVIDIA NuRec 계열 |
| 장점 | 사실적, 데이터만 있으면 무한 생성 | **충돌·접촉이 있다** — 에이전트가 부딪히고 배운다 |
| 약점 | 물리 collider가 없음 | 장면별 재구성 비용, novel view 품질 |

영상 생성은 화면을 만들 뿐 바퀴가 닿을 노면이 없다. 우리는 **에이전트가 들어가 달릴 수 있는 명시적 월드**를 택했고, 생성 모델은 그 월드를 보조하는 자리에만 뒀다. 이 분업이 이 프로젝트의 경쟁 포인트다.

## 주행 영상 한 번 → 3D 재구성

재료는 소박하다. 360도 카메라 1대와 VLP-16 LiDAR로 도심 372m를 **한 번** 주행한 데이터. 이것을 세 층의 분업으로 월드로 만든다.

> **큰 틀은 지도가, 세부는 LiDAR가, 색은 사진이 맡는다.**

| 층 | 출처 | 맡는 것 |
|---|---|---|
| 큰 틀 | 정밀도로지도 · V-World 건물 | 절대 좌표, 차도·차선, 못 본 건물 뒷면 |
| 세부 형상 | LiDAR | 노면 요철, 연석, 나무, 건물 앞면 |
| 색·질감 | 360 영상 (4방향 가상 카메라) | 바닥은 mesh 위 2DGS, 나무·건물은 자유 3DGS |

<img src="https://raw.githubusercontent.com/i1uvmango/Genesis_AI_Sim2real_Real2sim/main/car_test/res_wjdaksry/1018/adi_3dgs_4views.gif" alt="360 영상 하나를 4방향 가상 카메라로 잘라 학습한 3DGS 씬 탐색" loading="lazy">

*360 영상 한 대를 4방향으로 잘라 학습한 3DGS 씬. 학습 제외 프레임 기준 PSNR 23.63dB.*

지도를 기준 좌표로 쓰는 이유는 단순하다 — LiDAR 궤적은 스캔을 이어 붙여 거리가 길수록 오차가 쌓이지만, 지도는 측량된 절대 좌표라 372m 끝에서도 틀어지지 않는다.

## Physics-grounded — 보이는 것과 부딪히는 것을 한 월드에

3DGS는 visual layer다. 예쁘게 보여도 차는 뚫고 떨어진다. 그래서 화면과 별개로 **충돌 mesh(collider)를 같은 월드에 정합**하는 것이 이 연구의 절반이다.

LiDAR 노면을 그대로 쓰면 요철 때문에 출발 직후 전복한다(진행률 4.8%). OSM·정밀도로지도의 도로 방향을 따라 1m 단면마다 2차 곡선으로 노면을 평탄화하자:

<img src="https://raw.githubusercontent.com/i1uvmango/Genesis_AI_Sim2real_Real2sim/main/car_test/res_wjdaksry/1104/before_after.gif" alt="OSM 기반 노면 평탄화 전후" loading="lazy">

| 지표 (74.2m 경로) | 원본 LiDAR 노면 | 지도 평탄화 후 |
|---|---:|---:|
| 완주 | 실패 (출발 직후 전복) | **완주 (진행률 99.4%)** |
| 경로 이탈 RMSE | — | **0.4cm** |
| 네 바퀴 접촉률 | 0% | **100%** |
| 차체 상하 가속 (95%) | — | 0.14 m/s² |

화면은 Genesis의 Gaussian 렌더러 **Nyx**가 그린다. 물리는 collider, 화면은 Gaussian — 두 표현이 같은 좌표에서 한 몸으로 움직인다.

<img src="https://raw.githubusercontent.com/i1uvmango/Genesis_AI_Sim2real_Real2sim/main/car_test/res_wjdaksry/1113/seq60_b80_genesis_nyx_collider.gif" alt="Genesis Nyx 화면과 collider 비교 주행" loading="lazy">

*왼쪽이 바퀴가 실제로 닿는 collider, 오른쪽이 같은 순간의 Nyx 화면. 폐루프 주행 40.4m, 경로 오차 최대 1.8cm.*

이 구조는 우리 데이터에만 묶이지 않는다. NVIDIA 공개 주행 데이터 **Alpamayo**의 clip에도 같은 파이프라인을 적용해 전체 구간을 재구성했고, 그 위에서 주행을 돌렸다 — 명시적 월드는 **에이전트가 실제로 들어가 달릴 수 있다**는 존재 증명이다.

<img src="https://raw.githubusercontent.com/i1uvmango/Genesis_AI_Sim2real_Real2sim/main/car_test/res_wjdaksry/1119/alpamayo_full_clip_drive.gif" alt="Alpamayo 전체 구간 재구성 씬 주행" loading="lazy">

## 생성 모델의 자리 — 본체가 아니라 보조

생성 모델을 안 쓰는 것이 아니다. **월드의 기하를 건드리지 않는 자리**에만 쓴다.

- **Difix 증류 (학습 중에만)** — 학습 카메라가 지나가지 않은 시점의 렌더를 diffusion 모델로 고쳐 학습 데이터에 되돌려 넣는다. 최종 렌더에 생성 모델을 덧씌우지는 않는다 — 화면에 보이는 것은 끝까지 학습된 3D 월드 자체다.
- **날씨 합성 (렌더 뒤에만)** — 맑은 날 한 번 찍은 월드를 재학습 없이 맑음·흐림·비·안개·노을로 바꾼다. 절차적 하늘, 깊이 안개, 젖은 노면 반사를 렌더 출력에 합성할 뿐 Gaussian은 그대로다. 비 렌더 기준 프레임당 약 39ms(RTX 4090).

경로 전체를 실제 사진 / 기존 구성(k0) / 바닥 2DGS+자유 3DGS(k4) / 거리뷰 보강(k5) 4행으로 비교한 영상:

<video controls preload="none" width="100%" src="https://github.com/user-attachments/assets/37457825-71d8-4185-8d00-161d36722ad3"></video>

*위에서부터 실제 사진, k0, k4, k5 — 372m 전경로 300프레임.*

## Tesla와 같은 지점에서, 다른 길

2026년 11월 Tesla가 배포한 FSD v15 **Reality View**는 운전자 화면을 실시간 생성 영상으로 바꿔 화제가 됐다. 공개 자료를 분해해 우리 위치를 확인했다.

| | Tesla | 우리 |
|---|---|---|
| 사실적 화면 | Reality View — **2D 영상 생성** (diffusion, 18Hz) | 3D Gaussian 렌더 그대로 |
| 3D 재구성 | GGS — feed-forward, 약 220ms | 장면별 최적화 + LiDAR·지도 초기화 |
| **물리** | **없음 (영상만 생성)** | **Genesis collider — 폐루프 주행 가능** |
| 데이터 | 차량 함대, 하루 500년 분량 | 주행 1회, 카메라 1대 |

흥미로운 건 진단의 수렴이다. Tesla는 "차량 움직임은 거의 직선이라 장면별 3DGS는 새 시점에서 깨진다"고 발표했는데(ICCV 2025), 우리도 같은 결론을 수치로 찍었다 — 한 번의 직선 주행에서 나무를 본 시선 각도 중앙값은 **8.7°**. 이 각도로는 어떤 최적화도 novel view를 살리지 못한다.

<img src="/assets/scene_recon/k5_buildings.jpg" alt="실제 사진과 k5 렌더의 건물 비교 — 학습 제외 시점" loading="lazy">

*위가 실제 사진, 아래가 렌더(학습 제외 시점). 정면 건물은 창문 격자까지 나오지만, 시선 각도가 좁은 길 건너편은 무너진다 — 한계를 수치로 측정한 지점.*

Tesla의 해법은 함대 데이터로 미리 학습한 prior였고, 사실적 화면은 아예 3D를 포기한 영상 생성이었다. 우리는 반대로 **물리를 포기하지 않는다**. Tesla 공식 영상은 [FSD v15 소개](https://x.com/Tesla/status/2124222447855743019)와 [ICCV 2025 발표](https://www.youtube.com/watch?v=IRu-cPkpiFk)에서 볼 수 있다 — 나란히 놓고 보면, 그들의 화면에는 부딪힐 것이 없고 우리 화면에는 있다.

## 다음 수 — 명시적 월드를 feed-forward로 찍어내기

장면별 최적화는 블록 하나에 수십 분이 든다. 이 병목을 Tesla GGS와 같은 방향 — **미리 학습한 feed-forward 재구성** — 으로 푸는 실험을 진행 중이다. 공개 모델 STORM(100M, feed-forward 3DGS)을 Alpamayo 주행 clip 50개·5카메라로 fine-tune한 결과:

| 지표 | fine-tune 전 | 후 |
|---|---:|---:|
| 검증 PSNR | 17.16 | **22.27** (정면 24.89 — 논문의 nuScenes 24.90과 동급) |
| 한 번도 안 본 nuScenes mini | 20.55 | **22.04** (정면 깊이 AbsRel 0.51 → 0.25) |
| 재구성 시간 | 장면별 맵 1.76시간 | **2초 구간당 160ms** |

궤적을 옆으로 벗어난 시점에서는 아직 장면별 맵이 우위다(3m 이탈 시 AbsRel 0.303 vs 0.157). **빠른 feed-forward로 월드의 뼈대를 만들고, 물리와 세부는 명시적으로 유지하는 것** — 그것이 이 연구가 가는 방향이다.

---

광운대학교 Deep Imaging & Graphics Lab (2026.09–). 제어 정책 쪽 이야기는 [Genesis Real2Sim]({{ '/projects/genesis-real2sim/' | relative_url }}) 글에서 이어진다.
