# EXP-06 · 카메라 재배치 (K1–K8) 와 d15(옛 d2) 256편 학습 (+ d16(옛 d4))

| 항목 | 내용 |
|---|---|
| 실험 ID | **EXP-06** (보고서 ID S4-01 ~ S4-08) |
| 날짜 | 재배치 2026-10-22, 수집 10-22 ~ 10-23, d15 학습 10-23 17:39 ~ 10-26 00:50, 실물 10-26 |
| 상태 | d15 `COMPLETED` (10-26 실물 판정 없음; 판정 있는 실물은 EXP-10) · d16 `STOPPED` (10,003 step, `NOT_EVALUATED`) · d1/d3 `PLANNED` (T2 미녹화) |

> redbox 384편 (EXP-03) 과 d15 256편은 **겹치는 판이 없는 별도 데이터셋**이고, d15 는 redbox 체크포인트를 이어받지 않고 **pi05_base 에서 새로** 학습했다.

## 목적
- [사실] front 카메라를 상자 쪽 위로 옮기고 고정 위치를 K1–K8 (3줄 격자) 로 바꿔 본 수집 다시 시작. 옮긴 이유는 기록 없음.
- [사실] d1 (T1+T2) / d15 (T1+T3) / d3 (T1+T2+T3) 비교 계획 중 d15 만 실행.

## 검증 가설
- [가설] 명시된 가설 문장 없음. 새 카메라·K1–K8·큐브 각도 계획으로 같은 레시피를 다시 학습하면 위치 일반화가 나아지는지 보는 비교 실험 (d1/d2/d3) 으로 설계됨 (d1·d3 는 T2 미녹화로 실행 안 됨). d16 의 가설 (T3-K 제외) 은 미기록.

## 데이터셋
| 이름 | 편 / 프레임 | 구성 |
|---|---|---|
| main_k8 계획 | 6 × 64 = 384 | T1/T2/T3 × Known/Random |
| main_k8 실제 | **256** | T1-K, T1-R, T3-K, T3-R 각 유효 64 (제외 7편, release 사본); **T2-K·T2-R 0편** (이유 미기록) |
| d15 (`oxr/so101_k8_d2`) | 256 / 123,342 | T1 128 + T3 128, 과제 문장 1 |
| d16 (`oxr/so101_k8_d4`) | 192 / 95,092 | d15 − T3-K |
- K 좌표 (cm): K1 (−8.5, 26.5) · K2 (−8.5, 11.5) · K3 (−8.5, −3.5) · K4 (−17, 26.5) · K5 (−17, 11.5) · K6 (−17, −3.5) · K7 (−25.5, 26.5) · K8 (−25.5, −3.5) — [`configs/layouts/redbox8_layouts.yaml`](../../configs/layouts/redbox8_layouts.yaml).
- 큐브 각도 계획 0 / ↺30 / ↻30 / 45 (Known·Random 모두).

## 모델·학습
| run_id | 시작 | batch | steps | LR | Vision freeze / Expert-only | loss |
|---|---|---|---|---|---|---|
| `d2_expert_bs32_20k` | pi05_base | 32 | 20,000 (5.19 epoch) | 2.5e-5 → 2.5e-6 | 예 / 예 | 0.176 → 0.020 (최저 0.019) |
| `d4_expert_bs32_20k_stopped10k` | pi05_base | 32 | 계획 20,000 → 10,003 정지 | 같음 | 예 / 예 | 0.182 → 0.022 |
- d16 는 F1·a09(옛 action_bottleneck) GPU 작업으로 두 번 SIGSTOP, 10-27 22:26 sampling ablation 우선으로 정지 (SIGINT 무응답 → SIGTERM, rc 143).

## 추론 설정
RTC h20 EXP s5 q30, max_relative_target 8°, 필터 끔 (try3) / 켬 (try3_filt).

## 평가 결과
| 평가 | 결과 |
|---|---|
| 10-26 실물 5판 | [사실] **성공/실패 판정 기록 없음**; 첫 닫힘 5개 중 3개 손목 화면에 큐브 없음; pan 잔차 모두 로봇 오른쪽 (+0.4…+52°); 5판 중 4판은 학습 큐브에서 0.06–0.74 cm |
| 파지 편향 진단 (오프라인) | [사실] 학습↔추론 불일치 없음; 출발 방향은 front 영상이 정함 (교체 계수 0.59–0.67); 합성 격자에서 새 위치 pan 이 가까운 K 쪽 0.30·중앙 쪽 0.29 끌림; 보정 후 K 끌림은 학습 Random 위치에서도 0.21 → 새 위치 특유 아님; 막판 손목 좌우 이득 G_tt 0.10 |
| 공개 데이터 (aswin) 비교 | [사실] 레퍼런스는 sync n_action_steps 50·RTC 없음; 시연이 마지막 3 s 에도 pan 수렴 (60–63% vs 3–14%), roll 변화 5–8° vs 20–23° |
| 파지 기울기·가시성 | [사실] 레퍼런스 파지가 더 기움; 닫힘 직전 front 큐브 보임 0.40 |

## 실패 사례
[관찰] "Random 위치에서 큐브 오른쪽을 잡는다" (사용자 질문).

## 분석 결과
[가설] 막판 좌우 교정 부족이 vision 표현 탓인지 action expert 탓인지 분리 필요 → EXP-07.

## 한계 및 미확인
카메라 이동·T2 미녹화·d16 가설 이유, 10-26 판정. 연구자 기억 "256편도 결과가 나빠 원인 분석으로" 는 수치 근거 없음.

## 다음 실험으로 이어진 이유
G_tt 0.10 → Vision Probe (EXP-07).

## 카메라·보정 기록
[`configs/camera/README.md`](../../configs/camera/README.md) — 이동 전후 화면, 새 H 행렬, 보정 작업 파일 ([`sources/k8_relayout_scratch_20261022/`](sources/k8_relayout_scratch_20261022/)), 설정 그림 ([`sources/main_k8_setting/`](sources/main_k8_setting/)). 10-26 평가는 시작 사진이 없어 원본 영상에서 첫 프레임을 추출했다 (`sources/d2/eval/rollouts/20261026_*/start_frames_extracted/EXTRACTION.md`).

## 원본 자료
[`sources/`](sources/), 원본 `/home/user/so101_runs/main_k8/`.
