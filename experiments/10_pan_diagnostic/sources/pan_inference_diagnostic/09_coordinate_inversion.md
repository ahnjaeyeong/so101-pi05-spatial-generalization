# 09 큐브 좌표 역산 · 기준 Pan (pe) — 기존 구현 조사 · 검증 · 파일럿 적용

작성 2026-10-29. 생성: `scripts/p10_coord_validation.py` → `tables/p10_frames.csv`, `p10_perK.csv`, `p10_eval_frames.csv`, `p10_validation_summary.json`. 파일럿 적용: `scripts/cube_coords.py` (기존 함수 묶음), `p07_new_eval_analysis.py`, `p09_pilot_summary.py`, `p00b_verify_run.py` (F11).
로봇 · 카메라 연결 없음. 정책 행동 · 파지 위치는 정답 계산에 쓰지 않았다.

## 1. 기존 구현 (새로 만들지 않고 재사용)

| 기능 | 위치 | 내용 |
|---|---|---|
| 좌표계 정의 | `~/code/so101_boxpick/config/redbox8_layouts.yaml` 머리말 | C frame, cm. 원점 = 상자 로봇쪽 벽 바깥면의 로봇 기준 오른쪽 끝. x = 로봇 → 상자 (+), y = 로봇 왼쪽 (+). front 화면: 로봇이 위, 상자가 아래, 화면 오른쪽 = 로봇 왼쪽 |
| K1–K8 명목 좌표 | 같은 파일 `known_positions` | 사용자 실측 격자 (열 간격 15 cm, 줄 간격 8.5 cm). y 원점만 화면 추정 (±0.5 cm) |
| 카메라 보정 (Homography) | 같은 파일 `camera.front_640x480.H_cm_to_px` | 탁자 cm → 640×480 px. 2026-10-22 K1–K8 자리에 놓은 2.5 cm 큐브 8 개의 검출 중심으로 맞춤 (재투영 평균 2 px ≈ 0.2 cm). **큐브 중심 높이 면** 기준. 상자 근처 (x > −5) 는 렌즈 왜곡 · 높이 차로 덜 정확하다고 적혀 있음 |
| 픽셀 → 좌표 | `d2/diag_grasp_bias/common.py` `px_to_cm` (= H 역행렬), `cm_to_px` | |
| 빨강 큐브 검출 | `common.red_mask` (= `so101_boxpick/scripts/pregrasp_angles.red_mask_rgb`, HSV) + `common.blobs` | 가장 큰 덩어리 중심 |
| 같은 일을 하는 QA 검출 | `so101_boxpick/scripts/check_dataset.py` `find_blobs` · `fit_plan_homography` → 세션 `qa/positions.csv` → `data_coverage_audit/tables/a01_cube_table.csv` | 학습 256 편 큐브 위치의 출처 |
| 큐브 한 개 넓이 모델 | config `detection.cube_area_px` | a = c0 + c1·v + c2·u + c3·v² |
| 상자 사각형 | `check_dataset.find_box` | 카메라 이동 점검에 사용 |
| 기준 pan (pe) | `d2/data_coverage_audit/scripts/ac.py` | pe = pan_sign · bearing + offset, bearing = atan2(y − by, x − bx). 베이스 (−30.55, 11.18) · offset −0.75° (사람 256 편 첫 파지 pan 으로 맞춤, 실측 아님. config 값 (−31, 11) · −1.4° 은 잔차 평균 +1.0°, bearing 상관 −0.44) |
| 기존 평가 위치 추정 | `data_coverage_audit/tables/a04_eval_positions.csv` | 10-26 실물 5 판 (같은 방법) |

`scripts/cube_coords.py` 는 위 함수를 그대로 부르고, 상태 (valid_near_K · valid_off_K · invalid_detection · invalid_calibration, 5 절) · 불확실성만 덧붙인다.

## 2. 정확도 검증 (학습 K 판, 실물 로봇 평가 전)

d15(옛 d2) 학습 K 판 128 편 (T1-K · T3-K, K 마다 16 편, 2026-10-22–23 녹화) front frame 0 (팔 움직이기 전, AV1 디코드) 에 파일럿과 같은 역산을 적용했다. 검출 좌표 − K 명목 좌표를 비교했다.

| 항목 | 값 |
|---|---|
| 2D 오차 RMS · 중앙 · p90 · 최대 | 0.65 · 0.48 · 0.98 · 2.30 cm |
| 평균 편향 dx · dy (SD) | +0.32 (0.42) · +0.18 (0.34) cm |
| 그 오차가 pe 에 준 차 SD · \|p90\| · \|최대\| | 1.25° · 1.99° · 3.94° |
| 기존 QA 검출 (a01) 과의 차 중앙 · 최대 | 0.04 · 0.11 cm |
| 넓이 비 (검출 / 한 개 기대) 범위 (256 편) | 0.71 – 1.13 (p01 0.77, p99 1.11). 빨강 없음 0 편, 둘째 덩어리 0 편 |

K 별 (`tables/p10_perK.csv`):

| K | 반지름 (cm) | dx 평균 (SD) | dy 평균 (SD) | 2D 중앙 · 최대 (cm) | pe 차 평균 (SD) · \|최대\| (°) |
|---|---|---|---|---|---|
| K1 | 26.9 | +0.20 (0.22) | −0.24 (0.21) | 0.40 · 0.73 | +0.67 (0.44) · 1.53 |
| K2 | 22.1 | +0.36 (0.27) | +0.23 (0.31) | 0.43 · 1.00 | −0.57 (0.78) · 1.73 |
| K3 | 26.5 | −0.06 (0.26) | +0.47 (0.22) | 0.52 · 0.91 | −0.78 (0.46) · 1.75 |
| K4 | 20.5 | +0.69 (0.27) | −0.03 (0.33) | 0.71 · 1.42 | +1.48 (0.95) · 3.94 |
| K5 | 13.6 | +0.82 (0.48) | +0.27 (0.30) | 0.93 · 2.30 | −0.99 (1.17) · 2.93 |
| K6 | 20.0 | −0.04 (0.20) | +0.13 (0.31) | 0.28 · 0.86 | −0.18 (0.69) · 1.95 |
| K7 | 16.1 | +0.48 (0.34) | +0.25 (0.24) | 0.54 · 1.22 | +1.31 (1.07) · 3.43 |
| K8 | 15.5 | +0.14 (0.26) | +0.36 (0.19) | 0.46 · 0.75 | −0.92 (0.82) · 2.26 |

- 이 오차는 사람이 표시된 자리에 놓은 배치 오차 + 검출 + 보정을 모두 포함한다.
- H 는 같은 K 명목 좌표로 맞췄다 (10-22 큐브 8 개). 그래서 K 자리 검증은 보정 점과 같은 곳에서의 검증이다. K 사이 · 바깥 자리의 보정 오차를 따로 재는 정답은 없다 (학습 R 판은 계획 좌표가 없음).
- pe 의 좌표 민감도는 접선 1 cm 당 57.3/r °다. 반지름 13.6 cm (K5) 에서 4.2 °/cm, 26.9 cm (K1) 에서 2.1 °/cm.

카메라 이동 점검 (`check_dataset.find_box`, 상자 사각형 좌우 변 px):

| 자료 | x0 | x1 |
|---|---|---|
| 학습 256 편 중앙 (SD) | 142 (1.3) | 495 (0.3) |
| 10-26 실물 평가 5 판 | 139–140 | 495–496 |

10-26 까지 좌우 변 이동은 3 px 이하다 (상자 근처 1 cm ≈ 12 px). 파일럿 당일 카메라 상태는 U3 시작 사진으로 확인한다 (`p00b` F11, 6 px 넘으면 FAIL).

## 3. 큐브 XY 만으로 파지 Pan 이 하나로 정해지는가 (사람 시연 256 편)

사람 첫 파지 (state gripper 닫힘) 순간 pan − pe(사진 좌표) (`p10_validation_summary.json` human_grasp):

| 항목 | 값 |
|---|---|
| 잔차 SD (in-sample) · 5-fold CV SD (ac) | 2.12° · 2.15° |
| 잔차 \|p90\| | 3.45° |
| 같은 K 자리 16 편 안 파지 pan SD 중앙 · 최대 | 1.92° (K1 1.17 … K7 3.18) |
| 잔차와 파지 순간 wrist_roll 상관 · 기울기 | +0.66 · 0.052° pan / ° roll |
| 잔차와 반지름 · 큐브 각도 상관 | +0.11 · +0.07 |
| 이웃 10 편 (자기 제외) 잔차 평균을 빼면 SD | 1.87° |

- 같은 명목 자리에서도 사람 파지 pan 은 SD 1.2–3.2° 로 흩어진다. 잔차는 파지 순간 손목 회전과 상관이 크다 (+0.66). roll 30° 차이는 pan 약 1.6° 차이다.
- 따라서 XY 만으로 정하는 pe 는 '사람이 잡는 pan 분포의 중심' 이다. 하나의 정답각이 아니다. 이 분포의 폭 (CV SD 2.15°) 을 pe_sigma_grasp_deg 로 함께 낸다.
- 손목 roll 로 pe 를 보정하려면 정책의 roll (정책 행동) 이 필요하다. 그러면 순환이 생기므로 보정하지 않는다.

## 4. off-K 자리의 간접 점검 (검증 아님)

off-K 자리에는 좌표 정답이 없다. 학습 R 판 (임의 배치) 의 사람 첫 파지 pan − pe(사진 좌표) 를 '가장 가까운 K 까지 거리' 구간별로 봤다 (`scripts/p10b_offk_indirect.py` → `tables/p10b_offk_indirect.csv`).

| 묶음 | K 까지 거리 | 편 수 | 잔차 평균 | 잔차 SD | \|잔차\| p90 |
|---|---|---|---|---|---|
| K 판 | 0–1.5 cm | 127 | −0.14° | 2.19° | 3.52° |
| R 판 | 1.5–3 cm | 15 | +0.55° | 1.53° | 3.07° |
| R 판 | 3–6 cm | 62 | +0.13° | 1.60° | 2.38° |
| R 판 | ≥ 6 cm | 50 | −0.03° | 2.63° | 4.39° |

- R 판 \|잔차\| 와 K 거리의 상관: +0.45 (거리 범위 1.4–12.7 cm).
- K 에서 6 cm 넘게 떨어진 R 판은 잔차 SD 가 2.63° 로 더 크다. 이 자리들은 작업 범위 가장자리 (큰 bearing) 라 사람 파지 자세 (손목 회전) 도 다르다. 좌표 오차가 커진 것인지, 사람 파지 pan 의 산포가 커진 것인지는 이 자료로 **구분할 수 없다**.
- 잔차에는 사람 파지 산포 (≈ 2°) 가 섞여 있다. 그래서 1 cm 이하의 좌표 오차 (pan 2–4°/cm) 는 이 방법으로 가려내지 못한다.
- 2 절 정확도 (RMS 0.65 cm, pe SD 1.25°) 는 **K 자리에서만 검증된 값**이다. off-K 자리에 같은 값을 쓰면 '미검증 참고치' 로 표시한다.

## 5. 파일럿 적용 규칙 (`cube_coords.estimate`, 2026-10-29 사용자 지시로 상태를 나눔)

입력: 판 시작 front 사진 `start_images/epNNN_front.png`. eval_ui 가 → 를 누른 순간, 팔이 움직이기 전에 찍은 무손실 PNG 다. wrist 영상은 좌표에 쓰지 않는다 (손목 카메라는 팔 자세에 따라 움직이고 보정이 없다).

| coord_status | 조건 | pe | 좌표 정확도 |
|---|---|---|---|
| valid_near_K | 검출 정상 · H 적용 범위 안 · 가장 가까운 K 명목 자리에서 3 cm 이내 | 저장 · 분석 | K 판 128 편으로 검증된 범위 |
| valid_off_K | 검출 정상 · H 적용 범위 안 · K 에서 3 cm 넘게 떨어짐 | 저장 · **별도 그룹**으로 분석 | **검증되지 않음** (pe_sigma_coord 는 K 검증값을 쓴 참고치) |
| invalid_detection | 빨강 없음 · 넓이 비 0.5–1.6 밖 (학습 256 편 0.71–1.13) · 둘째 빨강 ≥ 0.3 배 · 시작 사진 없음 | 없음 (None) | — |
| invalid_calibration | 카메라 이동 (상자 사각형 좌우 변이 학습 때보다 > 6 px) · H 적용 범위 밖 | 없음 (None) | — |

- H 적용 범위: 학습 · 보정 때 탁자 위 큐브가 실제로 관측된 범위에 1 cm 여유를 둔 x −35 … −5, y −15 … +37 cm 다. x > −5 (상자 앞 벽 근처) 는 config 에 '덜 정확' 이라 적힌 곳이라 범위 밖으로 둔다.
- 이전 규칙 중 '학습 큐브 위치에서 3 cm 넘게 떨어지면 unknown' 과 'pe_sigma_coord > 3° 면 unknown' 은 없앴다. 학습 위치 · K 까지 거리는 열 (dist_nearest_train_cm, dist_K_cm) 로만 남긴다.

판마다 내는 열:

| 열 | 내용 |
|---|---|
| cube_x, cube_y | C frame cm (invalid_detection 이면 없음, invalid_calibration 이면 값은 있으나 pe 없음) |
| pe | 기준 pan (°). valid_* 일 때만 |
| pe_sigma_coord_deg | **좌표 추정 오차 → pan.** K 검증 RMS 0.65 cm 의 접선 성분 / 반지름. pe_sigma_coord_note 에 'K 판 검증값' 또는 '미검증 참고치' |
| pe_sigma_grasp_deg | **사람 파지 pan 의 pe 둘레 산포** 2.15° (CV SD). 좌표 오차와 따로 표시한다 |
| pan_err_at_close_over_sigma_coord, …_over_sigma_grasp | 첫 닫힘 때 pan 오차를 두 불확실성 각각으로 나눈 값 (섞지 않음) |
| coord_accuracy_validated | valid_near_K 만 True |
| dist_K_cm, nearest_K, dist_nearest_train_cm, n_train_within_3cm | 사진 좌표 기준 거리 |

invalid_* 판에서 비는 열과 남는 열:
- 비는 열: pe 가 필요한 지표 (need · gain · 방향 맞음 · 목표 오차 · seam/back 의 need 부호 값).
- 남는 열: raw chunk 이동량 (°) · 방향 부호, RTC 전후 차, 실행 구간 이동량, 서보 추종.

p09 요약은 coord_status 별 (valid_near_K / valid_off_K / invalid_*) 과 이름 묶음 (K / K_off / free) 별로 따로 낸다.

## 6. 한계

- 보정 정답점이 K 8 곳뿐이다. K 사이 · 바깥의 보정 오차는 따로 검증하지 못했다. 2 절 오차는 K 자리 기준이고, off-K 는 4 절의 간접 점검뿐이다.
- H 는 큐브 중심 높이 면 기준이다. 덩어리 중심은 윗면 + 옆면이 섞인 위치라, 카메라에서 먼 곳일수록 옆면 비율이 바뀐다. K 검증의 x 편향 (+0.3 cm) 이 그 영향을 포함할 수 있다.
- 기준 pan 의 베이스 · 오프셋은 사람 파지로 맞춘 값이다 (로봇 베이스 실측 없음). pe 는 '사람 파지 pan 의 위치 모델' 이다.
- 파일럿 시작 사진은 무손실 PNG 이고, 검증은 AV1 디코드 프레임으로 했다. 두 경로의 검출 차는 따로 재지 않았다.
- 10-26 이후 카메라 이동은 파일럿 사진으로만 확인할 수 있다.
