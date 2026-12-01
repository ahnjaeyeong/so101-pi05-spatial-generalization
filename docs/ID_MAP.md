# ID 대응표 (2026-12-01)

로컬 실험 폴더(`~/so101_runs`)를 단계별로 다시 정리하면서 실험·모델·세션 이름을 새 ID 로 바꿨다. 이 저장소의 문서도 새 ID 로 바꿨고, 문서마다 처음 나오는 곳에 `m15(옛 sgp01)` 처럼 옛 이름을 남겼다. 결과 JSON·CSV·manifest 와 `experiments/` 폴더 이름은 그대로다.

- 형식: `<종류><번호>_<단계토큰>_<내용>` — `d` 데이터셋 · `t` 시험녹화 · `m` 모델 · `e` 실물평가 · `a` 분석. 체크포인트는 `m06@20k`.
- 옛 `d2` 처럼 데이터와 모델을 함께 가리키던 이름은 실험 묶음(d15) 으로, 바로 뒤가 020000 · 20k · 체크포인트 · 모델 · 정책이면 모델(m06) 로 바꿨다.

## 데이터셋

| 새 ID | 새 폴더 | 옛 이름 | 단계 | 부모 · 데이터 |
|---|---|---|---|---|
| **d01** | `d01_cm_p10` | practice_10 | 01_cm_cubemark |  |
| **d02** | `d02_cm_p50` | practice_50 | 01_cm_cubemark |  |
| **d03** | `d03_cm_v1` | cubemark_v1 | 01_cm_cubemark |  |
| **d04** | `d04_rb_t1_known` | redbox_t1_known (main) | 02_rb_redbox |  |
| **d05** | `d05_rb_t1_random` | redbox_t1_random (main) | 02_rb_redbox |  |
| **d06** | `d06_rb_t2_known` | redbox_t2_known (main) | 02_rb_redbox |  |
| **d07** | `d07_rb_t2_random` | redbox_t2_random (main) | 02_rb_redbox |  |
| **d08** | `d08_rb_t3_known` | redbox_t3_known (main) | 02_rb_redbox |  |
| **d09** | `d09_rb_t3_random` | redbox_t3_random (main) | 02_rb_redbox |  |
| **d10** | `d10_rb_all` | redbox_all | 02_rb_redbox |  |
| **d11** | `d11_k8_t1_known` | redbox_t1_known (main_k8) | 03_k8_relayout |  |
| **d12** | `d12_k8_t1_random` | redbox_t1_random (main_k8) | 03_k8_relayout |  |
| **d13** | `d13_k8_t3_known` | redbox_t3_known (main_k8) | 03_k8_relayout |  |
| **d14** | `d14_k8_t3_random` | redbox_t3_random (main_k8) | 03_k8_relayout |  |
| **d15** | `d15_k8_t1t3` | d2 | 03_k8_relayout |  |
| **d16** | `d16_k8_t1t3r` | d4 | 03_k8_relayout |  |
| **d17** | `m11_r12_rc16_ft_1k/dataset` | recovery_ft/dataset (d2+RC16) | 04_r12_recovery |  |
| **d18** | `d18_sg_p3` | sg50_pilot3 | 05_sg_spatial |  |
| **d19** | `d19_sg_pin` | sg_pin | 05_sg_spatial |  |

## 모델

| 새 ID | 새 폴더 | 옛 이름 | 단계 | 부모 · 데이터 |
|---|---|---|---|---|
| **m01** | `m01_cm_p10_full_2k` | practice_10 pi05_2k | 01_cm_cubemark | pi05_base · d01 |
| **m02** | `m02_cm_p50_full_15k` | practice_50 pi05_15k | 01_cm_cubemark | pi05_base · d02 |
| **m03** | `m03_cm_v1_full_15k` | cubemark pi05_15k | 01_cm_cubemark | pi05_base · d03 |
| **m04** | `m04_cm_v1_exp_3k` | cubemark pi05_expert_bs8_3k | 01_cm_cubemark | pi05_base · d03 |
| **m05** | `m05_rb_all_exp_30k` | redbox_all pi05_expert_bs32_20k (+resume30k) | 02_rb_redbox | pi05_base · d10 |
| **m06** | `m06_k8_t1t3_exp_20k` | d2 (pi05_expert_bs32_20k) | 03_k8_relayout | pi05_base · d15 |
| **m07** | `m07_k8_t1t3r_exp_10k` | d4 (pi05_expert_bs32_20k, 10k 에서 중단) | 03_k8_relayout | pi05_base · d16 |
| **m08** | `m08_k8_samp_a0_4k` | A0_s2001 | 03_k8_relayout | m06@20k · d15 |
| **m09** | `m09_k8_samp_a1_4k` | A1_s2001 | 03_k8_relayout | m06@20k · d15 |
| **m10** | `m10_k8_samp_a2_4k` | A2_s2001 | 03_k8_relayout | m06@20k · d15 |
| **m11** | `m11_r12_rc16_ft_1k` | rft01 (rft01_d2rc16_W5_1k_s2001) | 04_r12_recovery | m06@20k · d17 |
| **m12** | `m12_sg_p3_ft_10k` | sgft01 (sgft01_p3_10k_s2001) | 05_sg_spatial | m06@20k · d18 |
| **m13** | `m13_sg_p3_exp_10k` | sgb01 (sgb01_p3_10k_s2001) | 05_sg_spatial | pi05_base · d18 |
| **m14** | `m14_sg_p3_exp_10k_hg` | sgb01h (sgb01h_p3_10k_s2001) | 05_sg_spatial | pi05_base · d18 |
| **m15** | `m15_sg_pin96_exp_20k` | sgp01 (sgp01_pin96_20k_s2001) | 05_sg_spatial | pi05_base · d19 |
| **m16** | `m16_sg_pin96_lora16_20k` | sgl01 (sgl01_pin96_lora16_20k_s2001) | 05_sg_spatial | pi05_base · d19 |

## 실물 평가

| 새 ID | 새 폴더 | 옛 이름 | 단계 | 부모 · 데이터 |
|---|---|---|---|---|
| **e01** | `e01_pl_e0j0_hybrid` | e0_j0 (E0_J_0) | 06_pl_place | m02 · m15 |
| **e02** | `e02_r12_grasp_diag` | r2_grasp_diagnostic | 04_r12_recovery | m06 |
| **e03** | `e03_r12_m11_pilot` | rft01_real_pilot | 04_r12_recovery | m11 |
| **e04** | `e04_sg_m12` | sgft01_real_eval | 05_sg_spatial | m12 |
| **e05** | `e05_sg_m13` | sgb01_real_eval | 05_sg_spatial | m13 |
| **e06** | `e06_sg_m15` | sgp01_real_eval | 05_sg_spatial | m15 · m16 |
| **e07** | `e07_sg_flux3` | flux3_real_eval | 05_sg_spatial | FLUX.3 (삭제됨) |

## 분석

| 새 ID | 새 폴더 | 옛 이름 | 단계 | 부모 · 데이터 |
|---|---|---|---|---|
| **a01** | `a01_rb_range_check` | range_check | 02_rb_redbox |  |
| **a02** | `a02_rb_vibration` | redbox_all/eval (최상위) | 02_rb_redbox | m05 |
| **a03** | `a03_rb_ref_sponge` | reference/analysis_20261019 | 02_rb_redbox | m05 |
| **a04** | `a04_rb_range_compare` | reference/range_compare_20261021 | 02_rb_redbox |  |
| **a05** | `a05_k8_grasp_bias` | d2/diag_grasp_bias | 03_k8_relayout | m06 |
| **a06** | `a06_k8_grasp_pose` | d2/grasp_pose | 03_k8_relayout | m06 |
| **a07** | `a07_k8_aswin_compare` | reference/aswin_task2_compare | 03_k8_relayout |  |
| **a08** | `a08_k8_vision_probe` | d2/vision_probe | 03_k8_relayout | m06 |
| **a09** | `a09_k8_action_bottleneck` | d2/action_bottleneck | 03_k8_relayout | m06 |
| **a10** | `a10_k8_sampling_ablation` | d2/sampling_ablation | 03_k8_relayout | m06 |
| **a11** | `a11_k8_pan_inference` | d2/pan_inference_diagnostic | 03_k8_relayout | m06 · m08 |
| **a12** | `a12_k8_coverage_audit` | d2/data_coverage_audit | 03_k8_relayout | d15 |
| **a13** | `a13_r12_visual_dependency` | d2/visual_dependency | 04_r12_recovery | m06 |
| **a14** | `a14_sg_flux3_probe` | flux3_probe | 05_sg_spatial | FLUX.3 |
| **a15** | `a15_pl_marker_relabel` | marker_relabel | 06_pl_place |  |
| **a16** | `a16_all_research_survey` | 연구 기록 전수 조사 (research_survey_20261102) |  |  |

## 시험·파일럿 녹화

| 새 ID | 새 폴더 | 옛 이름 | 단계 | 부모 · 데이터 |
|---|---|---|---|---|
| **t01** | `t01_rb_t1k` | redbox_t1k_pilot | 02_rb_redbox |  |
| **t02** | `t02_rb_t2k` | redbox_t2k_pilot | 02_rb_redbox |  |
| **t03** | `t03_rb_t3r` | redbox_t3r_pilot | 02_rb_redbox |  |
| **t04** | `t04_k8_t3k` | redbox_k8_t3k_pilot | 03_k8_relayout |  |
| **t05** | `t05_r12_r1_old` | r1_trial_old_20261102 | 04_r12_recovery |  |
| **t06** | `t06_r12_r1_trial` | r1_trial | 04_r12_recovery |  |
| **t07** | `t07_r12_r1_try1` | r1_try | 04_r12_recovery |  |
| **t08** | `t08_r12_r1_try2` | r1_try2 | 04_r12_recovery |  |
| **t09** | `t09_r12_p12_r1` | r12_pilot12_r1 | 04_r12_recovery |  |
| **t10** | `t10_r12_p12_r2p` | r12_pilot12_r2p | 04_r12_recovery |  |
| **t11** | `t11_r12_p12_rc` | r12_pilot12_rc | 04_r12_recovery |  |
| **t12** | `t12_sg_sg50_p1` | sg50_pilot | 05_sg_spatial |  |
| **t13** | `t13_sg_sg50_p2` | sg50_pilot2 | 05_sg_spatial |  |
| **t14** | `t14_sg_rot_01` | sg50_rot_pilot | 05_sg_spatial |  |
| **t15** | `t15_sg_rot_02` | sg50_rot_pilot2 | 05_sg_spatial |  |
| **t16** | `t16_sg_rot_03` | sg50_rot_pilot3 | 05_sg_spatial |  |
| **t17** | `t17_sg_rot_04` | sg50_rot_pilot4 | 05_sg_spatial |  |
| **t18** | `t18_sg_rot_05` | sg50_rot_pilot5 | 05_sg_spatial |  |
| **t19** | `t19_sg_rot_06` | sg50_rot_pilot6 | 05_sg_spatial |  |
| **t20** | `t20_sg_rot_07` | sg50_rot_pilot7 | 05_sg_spatial |  |
| **t21** | `t21_sg_rot_08` | sg50_rot_pilot8 | 05_sg_spatial |  |
| **t22** | `t22_sg_rot_09` | sg50_rot_pilot9 | 05_sg_spatial |  |
| **t23** | `t23_sg_rot_10` | sg50_rot_pilot10 | 05_sg_spatial |  |
| **t24** | `t24_sg_rot_11` | sg50_rot_pilot11 | 05_sg_spatial |  |
| **t25** | `t25_sg_pin_p1` | sg_pin_pilot | 05_sg_spatial |  |
| **t26** | `t26_sg_pin_p2` | sg_pin_pilot2 | 05_sg_spatial |  |
| **t27** | `t27_sg_pin_p3` | sg_pin_pilot3 | 05_sg_spatial |  |
| **t28** | `t28_sg_pindis_p1` | sg_pin_dis_pilot | 05_sg_spatial |  |
| **t29** | `t29_sg_opt_p1` | sg_opt_pilot | 05_sg_spatial |  |
| **t30** | `t30_pl_mk_p1` | mk_practice | 06_pl_place |  |
| **t31** | `t31_pl_mkzone_p1` | mk_zone_practice | 06_pl_place |  |
| **t32** | `t32_pl_mkkzone_p1` | mk_kzone_practice | 06_pl_place |  |
| **t33** | `t33_pl_mkkzone_p2` | mk_kzone_practice2 | 06_pl_place |  |
