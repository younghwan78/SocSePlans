# Agent Execution Plan: Android SoC CPU Power Prediction
## Camera Recording Scenarios (FHD30, FHD60, UHD30, UHD60, 8K30)

---

## 0. Project Context

| Item | Value |
|---|---|
| **Goal** | Per-core, 1ms 단위 CPU power (mW) 예측 모델 구축 |
| **Primary Use** | Workload characterization & optimization |
| **Target Scenarios** | Camera KPI recording: FHD30, FHD60, UHD30, UHD60, 8K30 |
| **Hardware Access** | Mobile phone via ADB, per-cluster + per-CPU rail power 측정 가능 |
| **PMU** | ARM Neoverse - 모든 architectural counter 가용 |
| **Available Data Sources** | PMU counters (simpleperf/perf), V/f logs, TMU sensors (sysfs), Perfetto |
| **EAS Energy Model** | DTS에 존재하나 정확도 낮음 → prior로만 사용 |
| **Camera Control** | 사전 준비된 script로 recording start/stop 가능 |

---

## 1. Agent Operating Principles

1. **Determinism**: 각 phase는 입력/출력/완료조건이 명확. 재실행 가능해야 함.
2. **Idempotency**: 측정 데이터는 timestamp 포함 파일명, 재실행 시 덮어쓰지 않음.
3. **Fail-fast**: 단계별 sanity check 실패 시 즉시 중단하고 진단 로그 출력.
4. **Logging**: 모든 ADB 명령, device 상태, 측정 데이터 경로를 `run.log`에 기록.
5. **State persistence**: 각 phase 완료 시 `state.json`에 진행 상태 저장 → resume 가능.
6. **Safety**: thermal critical 도달 시 자동 cool-down, battery < 30% 시 측정 중단.

---

## 2. Directory Layout (Agent Workspace)

```
project_root/
├── plan.md                       # 이 문서
├── state.json                    # 진행 상태 (phase별)
├── run.log                       # 전체 실행 로그
├── config/
│   ├── perfetto_pmu.pbtx         # Perfetto config (PMU + ftrace)
│   ├── pmu_events.yaml           # 6 PMU events 정의
│   └── scenarios.yaml            # camera scenario 파라미터
├── scripts/
│   ├── camera_control.{py|sh}    # 사용자 제공 (외부 의존)
│   ├── adb_helper.py             # ADB 래퍼
│   ├── device_setup.py           # governor, affinity, thermal 제어
│   └── data_collector.py         # Perfetto + Monsoon orchestration
├── data/
│   ├── phase1_eas/               # EAS table dump
│   ├── phase2_leakage/           # idle 측정 raw
│   ├── phase3_microbench/        # microbench raw
│   ├── phase4_camera/            # camera raw
│   └── processed/                # 정규화된 feature DataFrame
├── models/
│   ├── leakage.pkl
│   ├── ceff_regression.pkl
│   └── final_model.pkl
├── reports/
│   ├── phase_completion/         # phase별 완료 리포트
│   ├── validation/               # MAPE, plots
│   └── final_report.md
└── benchmarks/                   # microbench binaries
    ├── dhrystone
    ├── stream
    ├── linpack_neon
    ├── ptrchase
    └── branch_stress
```

---

## 3. Master Phase List

| Phase | Name | Duration | Blocking |
|---|---|---|---|
| **P0** | Environment Setup & Device Health Check | 30분 | yes |
| **P1** | EAS Energy Model Extraction | 15분 | no (parallel OK) |
| **P2** | Idle Leakage Characterization | 2시간 | yes |
| **P3** | Microbenchmark Measurement Campaign | 8시간 | yes |
| **P4** | C_eff Regression Model Training | 1시간 | yes |
| **P5** | Microbench Model Validation | 30분 | **gate to P6** |
| **P6** | Camera Scenario Measurement | 6시간 | yes |
| **P7** | Camera Fine-tuning & Final Model | 2시간 | yes |
| **P8** | Cross-scenario Validation | 1시간 | yes |
| **P9** | Final Deliverable Packaging | 1시간 | yes |

> **Gate at P5**: microbench MAPE > 10% 또는 leakage 모델 오차 > 15%면 **P3로 회귀**.

---

## 4. Phase Details

---

### **Phase P0: Environment Setup & Device Health Check**

#### Objective
측정 환경 검증, device를 deterministic 상태로 고정.

#### Inputs
- 연결된 mobile phone (USB)
- `scripts/camera_control.*` (사용자 제공)

#### Tasks

1. **ADB connectivity check**
   ```
   adb devices  # 정확히 1대 연결 확인
   adb root && adb remount  # root 권한, /system 쓰기 가능
   ```

2. **Device static info dump → `data/device_info.json`**
   - `ro.product.model`, `ro.build.fingerprint`, kernel version
   - `/proc/cpuinfo` (core topology, MIDR)
   - `/sys/devices/system/cpu/cpu*/topology/cluster_id` (cluster mapping)
   - Available OPPs per cluster: `/sys/devices/system/cpu/cpufreq/policy*/scaling_available_frequencies`

3. **Critical paths existence check**
   - `/sys/class/thermal/thermal_zone*/temp` (TMU readable)
   - `/sys/kernel/debug/energy_model/` (EAS table)
   - `/proc/sys/kernel/perf_event_paranoid` → 0으로 set (PMU access)

4. **Tool availability**
   - `simpleperf` binary on device (`adb shell which simpleperf`)
   - `perfetto` binary (`adb shell which perfetto`)
   - Host: `python3 >= 3.8`, `pandas`, `scikit-learn`, `numpy`, `scipy`

5. **Camera control script smoke test**
   - `camera_control start FHD30 --duration 5` → 정상 종료 확인
   - 결과 file (recording) 생성 확인 후 삭제

6. **Power measurement device check**
   - Monsoon/PMIC 측정 가능 여부 확인 (사용자 환경에 맞춰 조정)
   - Trigger sync 검증 (GPIO 또는 timestamp)

7. **Battery & thermal baseline**
   - Battery >= 50% 권장 (USB 충전이 power 측정 오염시키므로 분리 필요 시 미리 안내)
   - TMU all zones < 35°C (cold start 보장)

#### Completion Criteria ✅
- [ ] `state.json`에 `P0.status = "completed"` 기록
- [ ] `data/device_info.json` 생성, 모든 필수 필드 채워짐
- [ ] 모든 critical path 접근 성공 (log에 PASS 기록)
- [ ] Camera control smoke test 성공
- [ ] Power 측정 device 응답 확인
- [ ] Battery >= 50%, max TMU < 35°C

#### Failure Modes
| 증상 | 진단 | 조치 |
|---|---|---|
| `adb devices` 0 devices | USB 케이블/모드 | 사용자 알림, 중단 |
| `perf_event_paranoid` write 실패 | non-root build | userdebug 빌드 필요, 중단 |
| TMU > 45°C | 이전 측정 잔열 | 30분 cool-down 후 재시도 |
| Camera script fail | 외부 의존 | 사용자에게 script path/version 확인 요청 |

---

### **Phase P1: EAS Energy Model Extraction**

#### Objective
Vendor가 제공한 OPP별 power table을 prior로 사용하기 위해 추출.

#### Inputs
- P0 통과한 device

#### Tasks

1. **EAS table dump**
   ```
   adb shell "cat /sys/kernel/debug/energy_model/cpu*/ps:*/power" 
   adb shell "cat /sys/kernel/debug/energy_model/cpu*/ps:*/frequency"
   adb shell "cat /sys/kernel/debug/energy_model/cpu*/ps:*/cost"
   ```
   → `data/phase1_eas/eas_raw.txt`

2. **Parse & normalize → `data/phase1_eas/eas_table.csv`**
   
   | cluster | opp_idx | freq_khz | voltage_uv | power_mW | cost |
   |---|---|---|---|---|---|
   | big | 0 | 500000 | 700000 | 80 | ... |

3. **Cross-reference with DTS** (가능하면)
   - `/proc/device-tree/cpus/cpu@*/operating-points-v2` 파싱

4. **Sanity check**
   - 모든 cluster의 모든 OPP 수집 확인
   - power(OPP) monotonic increasing 확인 (decreasing 시 warning)

#### Completion Criteria ✅
- [ ] `data/phase1_eas/eas_table.csv` 생성, 모든 cluster × 모든 OPP 행 존재
- [ ] OPP별 power 값이 monotonic
- [ ] Sanity check log에 PASS

#### Notes
- EAS 정확도 낮으므로 **검증 없이 신뢰하지 않음**. 이후 microbench로 재calibration.

---

### **Phase P2: Idle Leakage Characterization**

#### Objective
P_leak(V, T) = a·V^n · exp(b·ΔT) 의 cluster별 (a, n, b) 추출.

#### Inputs
- P0 통과

#### Tasks

1. **Device 고정 상태**
   - Airplane mode ON, display OFF (또는 minimum brightness)
   - 모든 backgrounded apps kill
   - Governor = `userspace`

2. **Sweep matrix**
   ```
   per cluster (big/mid/little):
     per OPP (전체 OPP, 각각 V 다름):
       per thermal point (cold ~25°C, warm ~45°C, hot ~60°C):
         force all CPUs in cluster to idle (taskset offline 또는 isolation)
         idle 30s, measure power
   ```

3. **Thermal sweep 자연 활용**
   - **Cold phase**: 측정 시작 직후 (실온 30분 idle 후)
   - **Warm phase**: 직전에 stress (e.g. dhrystone 5분) 후 식는 동안 측정
   - **Hot phase**: 직전에 heavier stress (linpack 10분) 후 측정
   - 각 thermal point의 TMU 실측 값을 record (target 온도 정확도는 ±5°C)

4. **Measurement orchestration**
   ```python
   for cluster, opp, thermal_state in matrix:
       set_opp(cluster, opp)
       wait_thermal_target(thermal_state)  # TMU 폴링
       start_perfetto_trace(duration=30s)
       start_power_meas()
       sleep(30)
       stop_power_meas()
       stop_perfetto_trace()
       save_to(f"data/phase2_leakage/{cluster}_{opp}_{thermal}.{trace,csv}")
   ```

5. **Data extraction → `data/phase2_leakage/idle_data.csv`**
   - Filter: idle_residency > 99% windows만
   - Columns: cluster, V (실측 또는 OPP 매핑), T (TMU avg), P_avg_mW

6. **Model fitting**
   ```python
   # per cluster
   def leak_model(X, a, n, b):
       V, T = X
       return a * V**n * np.exp(b * (T - 25))
   
   popt, _ = curve_fit(leak_model, (V, T), P, p0=[1e-3, 2.0, 0.04])
   ```
   - Save: `models/leakage.pkl` with per-cluster params

#### Completion Criteria ✅
- [ ] 모든 cluster × OPP 데이터 포인트 수집 (목표: cluster당 ≥ 24 points = 8 OPP × 3 thermal)
- [ ] `models/leakage.pkl` 생성
- [ ] Fit R² > 0.85 per cluster
- [ ] Residual MAPE < 15% (idle 측정의 잡음 고려)
- [ ] 리포트: `reports/phase_completion/P2_leakage.md` (plot 포함)

#### Failure Modes
| 증상 | 조치 |
|---|---|
| R² < 0.7 | thermal sweep 범위 확대 또는 OPP 추가 |
| Power 측정 noise 큼 | sample 시간 30s → 60s 증가, average 정밀도 향상 |
| Cluster 강제 idle 실패 | hotplug 미지원 시 affinity로 우회 (다른 cluster에 load 강제) |

---

### **Phase P3: Microbenchmark Measurement Campaign**

#### Objective
C_eff regression 학습을 위한 다양한 workload signature의 PMU + power 데이터 수집.

#### Inputs
- P0, P2 완료
- `benchmarks/` 디렉토리에 5종 microbench binary (host에서 push)

#### Tasks

1. **Binary push & verify**
   ```
   adb push benchmarks/* /data/local/tmp/
   adb shell "chmod +x /data/local/tmp/*"
   각 binary self-test (--selftest 옵션)
   ```

2. **Measurement matrix**
   ```
   5 workloads × N OPP × 3 clusters × 3 thermal points
   ≈ 5 × 8 × 3 × 3 = 360 measurement units
   각 30s → 약 3시간 + cool-down 등 overhead → 8시간 예상
   ```

3. **Per-measurement protocol**
   ```python
   def measure_one(workload, cluster, opp, thermal):
       # 1. Setup
       set_governor("userspace")
       set_opp(cluster, opp)
       set_affinity(workload_pid, cluster_mask)
       wait_thermal_target(thermal)
       
       # 2. Warm-up
       run(workload, duration=5s)  # cache warm
       
       # 3. Measure
       perfetto_start(config="config/perfetto_pmu.pbtx", 
                      output=f"data/phase3_microbench/{tag}.pftrace")
       power_meas_start(output=f"data/phase3_microbench/{tag}.power.csv")
       run(workload, duration=30s)
       power_meas_stop()
       perfetto_stop()
       
       # 4. Cool-down
       idle(10s)
       
       # 5. Sanity
       assert thermal_critical_not_reached()
       assert workload_completed_normally()
   ```

4. **Feature extraction → `data/processed/microbench_features.csv`**
   - 1ms windowed PMU aggregation
   - Features: `IPC`, `MPKI_LL`, `SIMD_density`, `stall_be_mem_ratio`, `mem_access_rate`, `op_ratio`
   - Joined with: cluster, OPP, V, f, T, P_measured (per-CPU rail)

5. **Data quality check**
   - 각 workload × cluster × OPP 조합당 최소 5초 (5000 samples) 안정 구간 확보
   - Outlier 제거: P_measured z-score > 3 → flag, manual review
   - Coverage map: PMU feature space의 분포를 시각화하여 hole 식별

#### Completion Criteria ✅
- [ ] 360개 측정 unit 중 ≥ 95% 성공 (≤ 5% 실패 허용, 사유 기록)
- [ ] `data/processed/microbench_features.csv` 생성, 행 수 ≥ 1.5M (1ms × 30s × 360 × 80% gross factor)
- [ ] Feature distribution coverage: 각 feature의 [min, max] 범위가 camera workload 예상 범위를 포함
- [ ] 리포트: `reports/phase_completion/P3_microbench.md` (coverage plot 포함)

#### Failure Modes
| 증상 | 조치 |
|---|---|
| Thermal critical 도달 | 자동 cool-down 30분, 측정 reschedule |
| Battery < 30% | 충전 중 측정은 power 오염 → 사용자 알림 후 일시 중지 |
| PMU counter overflow | window 짧게 (1ms → 0.5ms) 또는 counter 그룹 분리 |
| 특정 workload OOM | binary 크기 조정 (e.g. STREAM size 감소) |

---

### **Phase P4: C_eff Regression Model Training**

#### Objective
Microbenchmark 데이터로 `C_eff = f(PMU features)` 모델 학습.

#### Inputs
- `data/processed/microbench_features.csv`
- `models/leakage.pkl`

#### Tasks

1. **Target 계산**
   ```python
   df['P_leak_pred'] = leak_model.predict(df[['cluster','V','T']])
   df['P_dyn'] = df['P_measured'] - df['P_leak_pred']
   df['C_eff'] = df['P_dyn'] / (df['V']**2 * df['f_hz'] * df['util'])
   # util ≈ 1.0 in microbench (full load)
   ```

2. **Feature standardization**
   - `StandardScaler` per cluster (Big/Mid/Little은 분리 모델)
   - Save scaler in `models/scaler_{cluster}.pkl`

3. **Model candidates (3종 비교)**
   - **Bayesian Ridge** (uncertainty 포함, 1차)
   - **Lasso** (sparse coefficients, interpretable)
   - **XGBoost** (정확도 ceiling 확인용)

4. **Training (per cluster)**
   ```python
   for cluster in ['big', 'mid', 'little']:
       X = df[df.cluster==cluster][feature_cols]
       y = df[df.cluster==cluster]['C_eff']
       
       # 5-fold CV with workload-grouped split
       cv = GroupKFold(n_splits=5)  # group by workload
       scores = cross_val_score(model, X, y, groups=df.workload, cv=cv)
   ```

5. **Best model 선정 기준**
   - Bayesian Ridge MAPE < 10%이면 채택 (interpretability 우선)
   - 아니면 Lasso 확인 후 XGBoost

6. **Save → `models/ceff_regression.pkl`**

#### Completion Criteria ✅
- [ ] 3개 cluster 모두 학습 완료
- [ ] Group-CV MAPE < 10% (microbench 데이터 in-distribution)
- [ ] Feature importance / coefficient 리포트 생성
- [ ] `models/ceff_regression.pkl` 저장
- [ ] 리포트: `reports/phase_completion/P4_training.md`

---

### **Phase P5: Microbench Model Validation (Gate)**

#### Objective
Camera 측정 전 모델의 기본 건전성 검증. 실패 시 P3로 복귀.

#### Tasks

1. **Leave-one-workload-out (LOWO) CV**
   ```python
   for held_out_workload in workloads:
       train = df[df.workload != held_out_workload]
       test  = df[df.workload == held_out_workload]
       fit on train, predict on test
       compute MAPE per cluster
   ```

2. **End-to-end pipeline test**
   - 원본 trace 1개 → feature extraction → leakage + C_eff → P_predicted
   - vs ground truth P_measured

3. **Diagnostic plots**
   - Predicted vs actual scatter (per cluster)
   - Residual vs each feature (bias 확인)
   - Residual vs T, V (model misspecification 확인)

#### Completion Criteria ✅ (GATE)
- [ ] **LOWO MAPE < 12% per cluster** ← 핵심 게이트
- [ ] End-to-end pipeline 동작 (raw trace → mW prediction)
- [ ] Residual에 systematic bias 없음 (residual mean ≈ 0)
- [ ] 리포트: `reports/phase_completion/P5_validation.md`

#### Decision Logic
```
IF LOWO MAPE < 12% per cluster:
    PROCEED to P6
ELIF MAPE < 20%:
    LOG warning, get user approval to proceed
ELSE:
    BLOCK, return to P3 with diagnosis:
      - missing workload type?
      - PMU counter set 부적절?
      - Leakage model 오차 큰가?
```

---

### **Phase P6: Camera Scenario Measurement**

#### Objective
실제 deliverable target인 camera 5개 시나리오 측정.

#### Inputs
- P5 통과
- 사용자 제공 camera control script

#### Tasks

1. **Scenario matrix**
   ```yaml
   scenarios:
     - FHD30:  {resolution: 1080p, fps: 30, duration: 60s, repeats: 3}
     - FHD60:  {resolution: 1080p, fps: 60, duration: 60s, repeats: 3}
     - UHD30:  {resolution: 2160p, fps: 30, duration: 60s, repeats: 3}
     - UHD60:  {resolution: 2160p, fps: 60, duration: 60s, repeats: 3}
     - 8K30:   {resolution: 4320p, fps: 30, duration: 60s, repeats: 3}
   thermal_states: [cold, warm, hot]   # 자연 sweep
   total: 5 × 3 × 3 = 45 measurements
   ```

2. **Per-scenario protocol**
   ```python
   def measure_camera(scenario, repeat_idx, thermal_state):
       # 1. Preconditions
       ensure_battery_above(40%)
       ensure_thermal_state(thermal_state)
       set_governor("schedutil")  # production governor
       kill_background_apps()
       
       # 2. Camera setup
       launch_camera_app()
       wait_camera_ready()
       set_camera_config(scenario)  # resolution, fps
       
       # 3. Start tracing
       perfetto_start(
           config="config/perfetto_pmu.pbtx",  # PMU + ftrace + atrace camera
           output=f"data/phase4_camera/{scenario}_{repeat_idx}_{thermal}.pftrace",
           duration=90s)
       power_meas_start(output=f"...power.csv")
       
       # 4. Recording (사용자 script 호출)
       sleep(5)  # baseline before recording
       camera_control.start_recording()
       sleep(scenario.duration)  # 60s
       camera_control.stop_recording()
       sleep(5)  # tail
       
       # 5. Stop
       power_meas_stop()
       perfetto_stop()
       close_camera_app()
       
       # 6. Validate
       assert recording_file_size > expected_min(scenario)
       assert no_anomalies_in_trace(...)
   ```

3. **Frame-level alignment**
   - atrace `camera`, `gfx`, `view` 카테고리로 frame boundary 추출
   - Recording phase / pre-recording phase 분리

4. **Feature extraction → `data/processed/camera_features.csv`**
   - Microbench와 동일한 1ms PMU features
   - 추가: `scenario`, `phase` (preview/recording/idle), `frame_idx`
   - util은 실측 sched_switch 기반 계산 (microbench와 달리 < 1.0)

#### Completion Criteria ✅
- [ ] 45 measurements 중 ≥ 90% 성공
- [ ] 각 시나리오마다 최소 2회 성공 measurement 확보
- [ ] Recording 정상 완료 (file 무결성)
- [ ] Trace 무결성 (PMU counter dropout < 1%)
- [ ] 리포트: `reports/phase_completion/P6_camera.md` (per-scenario power distribution plot)

#### Failure Modes
| 증상 | 조치 |
|---|---|
| 8K30에서 thermal throttle | 정상 동작, log에 기록 |
| Camera app crash | 재시도 (최대 3회), 그래도 실패 시 user alert |
| Recording file 0 byte | camera script 문제 → user alert |
| Trace corruption | buffer size 확대 후 재측정 |

---

### **Phase P7: Camera Fine-tuning & Final Model**

#### Objective
Microbench 학습 모델을 camera 데이터로 fine-tune하여 최종 production model 생성.

#### Tasks

1. **Bayesian update approach**
   ```python
   # microbench model을 prior로
   prior_mean = ceff_regression.coef_
   prior_cov  = ceff_regression.sigma_  # Bayesian Ridge
   
   # Camera data로 posterior update
   for cluster in clusters:
       X_cam = camera_features[features].values
       y_cam = camera_features['C_eff_observed'].values
       posterior = bayesian_update(prior, X_cam, y_cam)
   ```

2. **Scenario bias term (optional, small)**
   ```python
   # P_pred + b_scenario 형태로 systematic bias 보정
   for scenario in scenarios:
       residual = y_actual - y_predicted_base
       b_scenario = residual.mean()  # 단순 평균
   ```

3. **Idle/active 분리 처리**
   - `idle_residency` per 1ms window 계산 (sched_switch 기반)
   - Final formula:
     ```
     P_core = P_active · (1 - idle_residency) 
            + P_idle  · idle_residency
     ```

4. **Save → `models/final_model.pkl`**
   - 포함: leakage params, C_eff regression (updated), scenario biases, scalers
   - 메타데이터: training date, data version, validation MAPE

5. **Inference script → `scripts/predict_power.py`**
   ```
   Input:  Perfetto trace file (.pftrace)
   Output: per-core, 1ms time series of predicted mW (CSV)
           + per-scenario summary (avg mW, energy in mJ)
   ```

#### Completion Criteria ✅
- [ ] `models/final_model.pkl` 생성
- [ ] `scripts/predict_power.py`로 sample trace inference 성공
- [ ] In-distribution camera MAPE < 10%

---

### **Phase P8: Cross-scenario Validation**

#### Objective
모델의 generalization 정량 평가.

#### Tasks

1. **In-scenario validation**
   - 각 시나리오의 3 repeats 중 1개를 test로 held-out
   - Per-core, per-1ms MAPE 계산

2. **Leave-one-scenario-out (LOSO)**
   ```
   for held_out_scenario in [FHD30, FHD60, UHD30, UHD60, 8K30]:
       train on 나머지 4개
       test on held_out_scenario
       compute MAPE
   ```
   - 8K30 LOSO는 extrapolation이므로 별도 강조

3. **Cross-thermal validation**
   - cold thermal로만 학습 → warm/hot 예측 MAPE
   - leakage 모델의 T-dependency 검증

4. **Energy integral validation** (deliverable의 핵심)
   ```python
   for scenario in scenarios:
       E_actual = integrate(P_actual, dt=1ms)  # mJ over 60s
       E_pred   = integrate(P_pred,   dt=1ms)
       error_pct = abs(E_actual - E_pred) / E_actual * 100
   ```

5. **Time granularity sweep**
   - 1ms / 10ms / 100ms / 1s window에서 MAPE 비교
   - 어떤 granularity까지 신뢰 가능한지 보고

#### Completion Criteria ✅
- [ ] **In-scenario MAPE (1ms) < 10%** per scenario
- [ ] **LOSO MAPE < 15%** for FHD/UHD scenarios
- [ ] **8K30 LOSO MAPE < 25%** (extrapolation, 정량 보고 with uncertainty)
- [ ] **Energy integral error (60s) < 5%** per scenario
- [ ] Validation 리포트: `reports/validation/full_validation.md`

---

### **Phase P9: Final Deliverable Packaging**

#### Objective
재현 가능한 결과물 패키징 및 사용자 인계.

#### Tasks

1. **Final report → `reports/final_report.md`**
   - Executive summary (scenario별 평균 mW, 신뢰구간)
   - Methodology (요약, 자세한 건 plan.md 링크)
   - Validation results (table + plot)
   - Per-scenario power breakdown (활용 부산물)
   - Known limitations (8K30 extrapolation, voltage 가정 등)
   - Recommendations (optimization hints, 부산물)

2. **Reproducibility package**
   ```
   deliverable/
   ├── final_report.md
   ├── final_report.pdf
   ├── models/                       # pickle files
   ├── inference/
   │   ├── predict_power.py
   │   ├── requirements.txt
   │   └── example_usage.md
   ├── data_summary/                 # aggregated only, raw 제외
   └── reproduction_guide.md         # plan.md 요약
   ```

3. **CLI tool 검증**
   ```
   python predict_power.py --trace example.pftrace --output prediction.csv
   ```
   - 다른 머신에서도 동작하는지 확인 (dependencies, paths)

4. **Per-scenario summary table** (deliverable의 가장 중요한 결과물)

   | Scenario | Avg Power (Big) | Avg Power (Mid) | Avg Power (Little) | Total mW | Energy/60s |
   |---|---|---|---|---|---|
   | FHD30 | ... | ... | ... | ... | ... mJ |
   | ... | | | | | |

#### Completion Criteria ✅
- [ ] `reports/final_report.md` + PDF
- [ ] `deliverable/` 디렉토리 완성
- [ ] Inference CLI tool 다른 환경에서 검증
- [ ] Per-scenario summary table 완성
- [ ] 사용자에게 인계 메시지 전송 (path, 사용법, 다음 단계)

---

## 5. Cross-cutting Concerns

### 5.1 State Management

`state.json` schema:
```json
{
  "current_phase": "P3",
  "phases": {
    "P0": {"status": "completed", "started": "...", "completed": "...", "artifacts": [...]},
    "P1": {"status": "completed", ...},
    "P2": {"status": "completed", ...},
    "P3": {"status": "in_progress", "progress": "240/360", ...}
  },
  "device": {"model": "...", "serial": "..."},
  "config_hash": "..."
}
```

### 5.2 Failure Handling Policy

| Severity | Behavior |
|---|---|
| **Critical** (device disconnect, OOM) | Pause, alert user, await action |
| **Recoverable** (single measurement fail) | Retry × 3, log, continue |
| **Warning** (slight noise) | Log, continue |
| **Validation gate fail** (P5) | Block, diagnose, suggest fixes |

### 5.3 Resource Limits

- Device storage: trace + recording 누적 모니터링, `/data/local/tmp` < 80% 유지
- Host disk: data/ 디렉토리 크기 모니터링
- Time budget: phase별 timeout (P3: 12h, P6: 8h) 초과 시 user 확인

### 5.4 Safety Interlocks

```python
# 모든 측정 루프 내 매 단위 측정 전 체크
def safety_check():
    if read_battery() < 30: return False
    if max_tmu() > 80: return False  # critical thermal
    if not adb_alive(): return False
    return True
```

### 5.5 Logging Convention

```
[timestamp] [phase] [severity] [component] message
2026-05-25T14:23:01 [P3] [INFO] [collector] Starting measurement: big_OPP4_dhrystone_warm
2026-05-25T14:23:31 [P3] [INFO] [collector] Completed, power_avg=523.4mW
2026-05-25T14:23:35 [P3] [WARN] [thermal] TMU big=68.3°C, approaching threshold
```

---

## 6. Master Completion Criteria

전체 프로젝트 완료 조건:

| # | 항목 | 합격 기준 |
|---|---|---|
| 1 | 5개 camera scenario 모두 측정 완료 | 각 시나리오 ≥ 2 valid measurement |
| 2 | Per-core 1ms power prediction model | `models/final_model.pkl` exists, loadable |
| 3 | In-scenario MAPE | < 10% (1ms granularity) |
| 4 | Cross-scenario MAPE (FHD/UHD) | < 15% (LOSO) |
| 5 | 60s energy integral error | < 5% per scenario |
| 6 | Inference tool | CLI 동작, 다른 머신에서 재현 가능 |
| 7 | Final report | scenario별 mW 표, validation 결과, limitations 명시 |
| 8 | Reproduction package | `deliverable/` 완성, raw data 제외 |

---

## 7. Agent Decision Tree (Top-level)

```
START
  ↓
P0 (env check) → fail? → ALERT USER, HALT
  ↓ pass
P1 (EAS extract) → low priority, log only
  ↓
P2 (leakage) → fail R²<0.7? → adjust matrix, retry once → still fail? → HALT
  ↓ pass
P3 (microbench) → < 90% success? → analyze failures, partial retry
  ↓ pass
P4 (training) → MAPE > 15%? → diagnose (feature/model/data), iterate
  ↓ pass
P5 (validation GATE) → fail? → return to P3 with diagnosis
  ↓ pass
P6 (camera) → < 90% success? → retry failed scenarios
  ↓ pass
P7 (fine-tune) → run
  ↓
P8 (validation) → master criteria check
  ↓ pass
P9 (deliverable) → package, hand over
  ↓
END (success)
```

---

## 8. Open Questions / Assumptions

| Item | Current Assumption | Verify When |
|---|---|---|
| Host environment | Linux PC, Python 3.8+ | P0 |
| Power measurement | adb-readable PMIC telemetry 또는 Monsoon CLI | P0 |
| Camera script interface | TBD (사용자 제공) | P0 |
| Agent autonomy level | TBD | 사용자 답변 대기 |
| Voltage source | Nominal V from OPP→V mapping; PMIC telemetry 가능 시 실측 사용 | P2 |
| Counter multiplexing | 6개 fixed counter, no rotation | P3 |
| Recording file 처리 | 측정 후 자동 삭제 (storage 절약) | P6 |

---

## 9. Quick Reference: Agent Commands

```bash
# 전체 실행
agent run --plan plan.md

# 특정 phase부터 resume
agent run --plan plan.md --from P3

# 단일 phase만 실행
agent run --plan plan.md --phase P5 --only

# Dry-run (실행 안하고 plan만 검증)
agent run --plan plan.md --dry-run

# 상태 조회
agent status

# 강제 중단 (safe)
agent abort
```

---

*End of Plan Document v1.0*
