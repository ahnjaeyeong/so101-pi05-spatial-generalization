# CLAUDE.md — 이 저장소를 갱신할 때의 규칙

이 저장소는 SO-101 π₀.₅ 공간 일반화 연구의 **기록** 저장소다. 실험을 실행하는 곳이 아니다.

## 절대 하지 않는 것
- GPU 학습 시작·재개, 학습 프로세스 신호 보내기 (sampling ablation 큐 재개 포함) — 사용자가 명시적으로 지시할 때만, 그리고 이 저장소 밖에서.
- 로봇 연결·토크·rollout·teleop·record 실행. 로봇 명령은 사용자가 직접 실행한다.
- 원본 연구 폴더 (`/home/user/so101_runs`, `/home/user/code/so101_boxpick`) 의 파일 수정·이동·삭제. 이 저장소로 **복사만** 한다.
- 체크포인트 (`*.safetensors`), 데이터셋 (`*.parquet`, 영상), `.npz/.npy`, 대용량 로그를 커밋. 경로·SHA-256 만 기록한다.
- `git push --force`, 이력 재작성, 병합되지 않은 원격 브랜치 삭제. (main 에 모두 들어간 브랜치는 사용자가 지시하면 지운다 — 지우기 전에 `git rev-list --count origin/main..origin/<branch>` 가 0 인지 확인하고 끝 커밋을 CHANGELOG 에 적는다. 2026-11-13 사용자 지시.)
- 존재하지 않는 결과를 채워 넣기. 확인 안 된 값은 `미확인`.
- 원본에 없는 이미지 생성. 영상에서 프레임을 뽑을 때는 원본 영상 경로·프레임 시각·해시를 기록하고 '추출' 이라고 표시한다.
- 다른 세션이 작업 중인 폴더 (예: 11-02 의 `projects/04_r12_recovery/e02_r12_grasp_diag`) 복사 — 작업이 끝난 뒤 매핑한다.

## 기록 규칙
1. 모든 진술에 표기: [사실] (파일 측정값) · [관찰] (연구자 실물 관찰, 메모 원문) · [가설] (분석 해석) · [계획] (설계만).
2. 실물 결과와 오프라인 결과를 섞지 않는다. 오프라인 probe·재추론·합성 격자 결과를 성공률로 쓰지 않는다.
3. 데이터 종류 표기: [in-sample] · [held-out fold] · [합성] · [반사실] · [재구성]. 진짜 held-out 사람 시연 (H) 이 생기기 전까지 "held-out 평가" 라고 쓰지 않는다.
4. 성공률에는 n 과 판정 방식 (사람 UI / 자동 / 분석) 을 붙인다.
5. 조건이 다른 실험 비교는 `evaluations/comparisons/README.md` 형식으로 통제 안 된 차이를 같이 적는다. 단순 비교로 "개선" 이라 쓰지 않는다.
6. 상태 코드: `PLANNED` · `IN_PROGRESS` · `COMPLETED` · `NOT_EVALUATED` · `PAUSED` · `PARTIAL` · `STOPPED`. 학습 완료와 평가 완료는 따로 적는다.
7. 구분 유지:
   - d10(옛 redbox_all) (384편, K1–K4) 과 d15(옛 d2) (256편, K1–K8) 는 별개 데이터·별개 학습.
   - redbox 20k→30k resume (EXP-05) 와 d15 신규 20k (EXP-06) 는 다른 실험.
   - R1/R2 수동 복구 시연 (EXP-11) 과 HIL = 정책 실행 중 인간 교정 (EXP-12) 은 다른 방식. HIL 은 구현·검증 전까지 `PLANNED`.
   - 파일럿 "U1–U8" (임의 자리) ≠ Held-out H "U1–U8" (지정 좌표).

## 프로젝트 페이지 (`README.md`, 2026-11-13 부터)
- 첫 화면 `README.md` 는 바깥 독자용 프로젝트 페이지다 (읽기 쉬운 이름, 논문 순서). 예전 첫 화면은 `docs/00_연구_기록_안내.md`.
- 페이지의 모든 수치는 실험 기록 (`experiments/*/README.md`) 에 있는 값만 쓴다. 성공은 "n 판 중 k" 와 퍼센트를 같이 쓰고 (2026-11-13 사용자 요청으로 퍼센트 추가), 조건이 다른 비교에는 통제 안 된 차이를 같이 적는다. 해석은 '가설' 이라고 밝힌다.
- 내부 이름 (d19(옛 sg_pin), m15(옛 sgp01) …) 은 페이지 본문에 쓰지 않고 8 절 이름 대응표에만 둔다. 새 데이터셋 · 모델이 생기면 대응표에 추가한다.
- 그림 · 영상 클립은 `docs/figures/project_page/` 에 두고 `EXTRACTED.csv` 에 원본 영상 · 시각 · 해시를 적는다.

## 새 실험 기록 절차
1. `templates/experiment_template.md` 를 `experiments/NN_<이름>/README.md` 로 복사, 다음 번호로 ID `EXP-NN` 부여.
2. 실험 전에 목적·가설·판정 기준을 적고 상태 `PLANNED` 로 커밋.
3. 데이터셋·모델 설정: `tools/collect_run_metadata.py` 의 `TRAIN_RUNS` / `DATASETS` 에 추가 후 실행 (읽기 전용). 체크포인트 해시는
   `find <run>/checkpoints -name model.safetensors | grep -v /last/ | xargs sha256sum >> configs/checkpoints/model_sha256.txt` (사용자 승인 후, 학습이 끝난 뒤).
4. 결과 파일 연결 (모두 원본 읽기 전용):
   - `tools/sync_sources.py` 의 `MAPPINGS` 에 원본 폴더 추가 → `python3 tools/sync_sources.py --dry-run` 로 크기 확인 → 실행.
   - `~/so101-env/bin/python tools/derive_condensed.py` — 큰 로그 축약, gz 해제, rollout 명령·실제값 CSV, 영상 프레임 추출 (추출은 원본 영상 경로·시각을 반드시 기록; 원본에 없는 이미지는 만들지 않는다).
   - `python3 tools/prune_stale.py` — 매니페스트에 없는 저장소 사본 정리 (저장소 안만).
   - `python3 tools/compare_sources.py` → `python3 tools/focus_report.py main` — 로컬 ↔ 저장소 파일 단위 비교, `ARCHIVE_MANIFEST.csv` 해시 갱신, `inventory/` 표 갱신. '매핑 없음' 이 0 이 아니면 이유를 적거나 매핑을 추가한다.
5. 정량·정성 결과, 실패 사례 (메모 원문), 분석·후속 가설을 README 에 적고 상태 갱신.
6. `EXPERIMENT_INDEX.md`, `CHANGELOG.md`, 필요하면 `evaluations/*/README.md` 와 `docs/00_연구_기록_안내.md` 9절 (현재 상태) 갱신. 결과가 프로젝트 페이지 (`README.md`) 의 표 · 단계 상태를 바꾸면 그것도 갱신.
7. `python3 tools/check_repo.py` — 필수 항목, 상대 링크, 파일 크기, 비밀정보 패턴 검사. 실패하면 커밋하지 않는다.
8. `git status` 로 추적 파일 확인 후 의미 있는 메시지로 커밋.
9. 작업 브랜치에서 커밋하고 PR 로 main 에 합친다 (저장소는 **Public** — 추가 전 민감정보 검사 필수). Push (ahnjaeyeong 계정, gh 활성 계정은 바꾸지 않음):
   ```bash
   GH_TOKEN=$(gh auth token --user ahnjaeyeong) git -c credential.helper= \
     -c 'credential.helper=!f(){ echo username=ahnjaeyeong; echo "password=$GH_TOKEN"; }; f' push origin <branch>
   GH_TOKEN=$(gh auth token --user ahnjaeyeong) gh pr create --repo ahnjaeyeong/so101-pi05-spatial-generalization --base main --head <branch>
   ```

## 원본 위치
- 연구 폴더: `/home/user/so101_runs` — 2026-12-01 부터 `projects/<NN_단계>/<ID>_<이름>/` (장부 `REGISTRY.md`, 옛 이름 ↔ 새 ID: `docs/ID_MAP.md`). 옛 경로 (practice, main, main_k8, reference, e0_j0, redbox_all …) 는 호환 링크.
- 코드·배치 설정: `/home/user/code/so101_boxpick` (별도 git 저장소 `ahnjaeyeong/so101_boxpick` — 이 저장소에서 건드리지 않음)
- 가상환경: `/home/user/so101-env` (LeRobot 0.6.2)
