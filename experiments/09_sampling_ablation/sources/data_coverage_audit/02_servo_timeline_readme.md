# 02 시간별 서보 타임라인 (02_servo_timeline.parquet 설명)

작성 2026-10-29. 생성: `scripts/a02_timeline.py`.

## 측정 사실 (스크립트 생성: `scripts/a02_timeline.py`, `a08_facts_0102.py`)

### 2.1 파일

- `02_servo_timeline.parquet`: 740,052 행 = 123,342 프레임 × 서보 6. 열: episode_id, task_type, frame_index, timestamp, relative_time, servo_name, unit, measured_position (state), commanded_position (action), action_value (= commanded_position, 녹화 때 자르기 없음), position_delta (측정 위치 직전 프레임 차), estimated_velocity (측정 위치 중앙 차분 × 30, **추정값**), velocity_is_estimate, tracking_error_cmd_minus_meas, phase, front_video / front_video_ts, wrist_video / wrist_video_ts (해당 프레임을 꺼낼 mp4 경로 (dataset 기준) 와 그 파일 안 시각 s).
- `tables/a02_frames.parquet`: 프레임별 넓은 표 (관절 state/action/속도, TCP x/y/z, 큐브 대비 e_t/e_r, action 기반 TCP, 구간).
- `tables/a05_frames_rel.parquet`: 위 + 최종 파지 TCP 기준 r_t/r_r/r_z, 관절별 TCP 기여.
- `tables/a02_events.csv`: 판별 이벤트 프레임 (onset, pan_reach/settle ±1/2/3°, reach ±1/2/3 cm, close_start, grasp, lift, release) · 파지 순간 · −5/−3/−2/−1 s 상태.

### 2.2 명령 (action) → 측정 (state) 지연 · 추종 오차 (판별 값의 중앙값)

lag = 속도 상호상관 최대 지연 (프레임, 0–15). err = action − state (°). moving = |속도| > 10°/s (그리퍼 20).

| joint | lag_frames_med | lag_frames_p90 | lag_corr_med | err_mean | err_abs_mean_moving | err_abs_p95 | err_mean_static |
|---|---|---|---|---|---|---|---|
| shoulder_pan | 3.00 | 3.00 | 0.99 | -0.05 | 4.14 | 5.07 | -0.07 |
| shoulder_lift | 4.00 | 4.00 | 0.99 | -1.02 | 5.92 | 10.50 | -0.79 |
| elbow_flex | 3.00 | 3.00 | 0.99 | -1.14 | 6.29 | 9.49 | -0.90 |
| wrist_flex | 3.00 | 3.00 | 0.98 | -0.12 | 3.74 | 4.80 | -0.08 |
| wrist_roll | 3.00 | 3.00 | 0.98 | 0.10 | 2.91 | 3.25 | 0.10 |
| gripper | 3.00 | 4.00 | 0.97 | -0.86 | 7.40 | 6.63 | -0.94 |


### 2.3 이벤트 검출

- 첫 파지 (check_dataset.first_grasp) 256/256, 기존 grasp_train.csv 와 같은 프레임 256/256.
- 들어올림 (TCP z ≥ z(c) + 3 cm) 256/256; 놓기 (그리퍼 + 5) 254/256.
- 첫 닫힘 뒤 들어올리기 전 닫힘 수 = 1 인 판 256/256 (사람 재파지 없음). 첫 닫힘 뒤 그리퍼 state 중앙값 11.3–14.5 (빈 닫힘이면 ≈ 1), state − action 0.2–10.4 → 256편 모두 첫 닫힘에서 큐브를 쥠.
- 판 길이 10.6–25.9 s (중앙값 15.6); onset 1.17 s; 첫 파지 9.65 s (중앙값).


## 읽는 법 (예)

```python
import pandas as pd
L = pd.read_parquet("~/so101_runs/projects/03_k8_relayout/a12_k8_coverage_audit/02_servo_timeline.parquet")
pan = L[(L.episode_id == 5) & (L.servo_name == "shoulder_pan")]          # 한 판의 pan
# 그 프레임 영상: dataset/<front_video> 를 front_video_ts 초에서 해독
```

- 영상 파일 안 시각 = 그 판의 `from_timestamp` + frame_index/30 (v3 이어붙인 mp4).
- `phase` 정의는 05 문서 / a02 머리말 (idle · approach · fine_align · closing · lift · transport · retreat).

## [해석] (자체 실험)

- 명령 → 측정 지연은 관절 · 판에 거의 상관없이 3 프레임 (lift 4) 이다. 정지 상태 차이 (err_mean_static) 는 lift −0.8°, elbow −0.9°, gripper −0.9° 로 중력 · 쥠 하중 방향의 정상 추종 오차로 보인다.
- 사람 256편 모두 첫 닫힘에서 큐브를 쥐었다 (재파지 0). 사람 시연에는 '실패한 첫 파지 → 다시 시도' 구간이 없다.
