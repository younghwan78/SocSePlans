# Agent Execution Plan v2.0: Android SoC CPU Power Prediction
## Camera Recording Scenarios — Windows Host, Manual Power Measurement

---

## 0. Project Context (v2 보정)

| Item | Value |
|---|---|
| **Goal** | Per-core, 1ms 단위 CPU power (mW) 예측 모델 (deliverable: scenario별 mW) |
| **Target Scenarios** | FHD30, FHD60, UHD30, UHD60, 8K30 (camera recording) |
| **Host OS** | **Windows** (PowerShell + adb.exe + Python) |
| **ADB** | `adb.exe`, device root + remount 가능 (userdebug build 가정) |
| **Camera Control** | 사전 준비된 **shell script** (`start_recording.sh` 등) — Git Bash 또는 WSL 경유 호출 |
| **Power Measurement** | **수동**: agent가 측정 protocol script 생성 → 사용자 수동 측정 → 결과 CSV agent에 제출 |
| **PMU** | ARM Neoverse, 모든 architectural counter 가용 |
| **Cluster/Rail Access** | Per-cluster + per-CPU rail 측정 가능 (단, 보드 한정) |
| **Autonomy Level** | **Hybrid**: agent가 생성·분석 자동 수행, 각 phase 종료 시 **human review checkpoint** |

---

## 1. Operational Model (Windows + Manual 측정)

### 1.1 Agent의 역할 분담

| Agent가 하는 것 | 사람이 하는 것 |
|---|---|
| 모든 script 생성 (`.ps1`, `.py`, `.sh`) | Monsoon/power 측정 장비 trigger & 기록 |
| ADB 명령 실행 (`adb.exe shell ...`) | 측정 결과 CSV를 지정 경로에 저장 |
| Perfetto trace 수집 자동 실행 | 각 phase 완료 후 review 및 GO/NO-GO 결정 |
| Feature extraction, ML 학습 | Camera app 보정 필요 시 개입 (예: HAL crash) |
| Validation, 리포트 생성 | Final report 검토 |

### 1.2 Host 환경 가정

- **Shell**: PowerShell 7+ (script 실행), Git Bash 또는 WSL2 (`sh` 호출용)
- **Python**: 3.10+ (host에 venv 설치)
- **ADB**: Android Platform Tools, PATH에 등록
- **Perfetto host tool**: `traceconv`, `trace_processor_shell.exe` for analysis
- **Shell script bridge**: 
  - 1순위: WSL2 (`wsl bash -c "./scripts/start_recording.sh ..."`)
  - 2순위: Git Bash (`& "C:\Program Files\Git\bin\bash.exe" -c "..."`)
  - 3순위: 사용자가 수동으로 실행 (script만 agent가 띄움)

### 1.3 Synchronization Strategy (수동 측정 대응)

전기적 GPIO sync 없이도 정합 가능한 **timestamp-based dual-trigger**:

```
T=0     사용자: "준비됨" 입력 (PowerShell prompt)
T=+2s   Agent: device에 sync marker 기록 (sysfs write + ftrace event)
T=+3s   Agent: "지금 측정 시작하세요" 출력 → 사용자: Monsoon START
T=+5s   Agent: Perfetto trace 시작 + workload 트리거
T=+W+5s Workload 완료, Perfetto 정지
T=+W+7s Agent: "측정 종료하세요" → 사용자: Monsoon STOP
T=+W+10s 사용자: CSV 저장 후 경로 입력
Agent: cross-correlation으로 timestamp 정합 (power transient ↔ workload start)
```

**정합 정확도 목표**: ±20ms (1ms granularity 모델이지만 60s 평균/total energy 관점에서는 충분)

> **Note**: 1ms-level instantaneous power 정확도는 다소 손실. 대신 **window-averaged (10ms 이상)** 정확도에 더 중점. P8 validation에서 granularity별 MAPE 보고.

---

## 2. Directory Layout (Windows Paths)

```
C:\work\cpu_power_prediction\
├── plan.md                              # 이 문서
├── state.json                           # phase 진행 상태
├── run.log                              # 전체 실행 로그
├── config\
│   ├── perfetto_pmu.pbtx
│   ├── pmu_events.yaml
│   └── scenarios.yaml
├── scripts\
│   ├── camera_control\                  # 사용자 제공 shell scripts
│   │   ├── start_recording.sh
│   │   ├── stop_recording.sh
│   │   └── set_resolution.sh
│   ├── agent\                           # agent 생성 자동화
│   │   ├── adb_helper.py
│   │   ├── device_setup.py
│   │   ├── perfetto_runner.py
│   │   ├── feature_extractor.py
│   │   ├── orchestrator.ps1            # PowerShell 진입점
│   │   └── shell_bridge.ps1            # bash 호출 wrapper
│   └── manual\                          # 사용자가 수동 측정 시 사용
│       ├── P2_leakage_protocol.md       # 단계별 안내 + 측정 시퀀스
│       ├── P3_microbench_protocol.md
│       └── P6_camera_protocol.md
├── data\
│   ├── phase1_eas\
│   ├── phase2_leakage\
│   │   ├── traces\                      # Perfetto .pftrace
│   │   └── power\                       # 사용자가 저장한 측정 CSV
│   ├── phase3_microbench\
│   ├── phase4_camera\
│   └── processed\
├── models\
├── reports\
│   ├── phase_completion\                # phase별 review 문서 (HITL)
│   └── validation\
├── deliverable\
└── benchmarks\
    └── (microbench binaries, agent가 build 또는 push)
```

---

## 3. Human-in-the-Loop (HITL) Checkpoints

각 phase 완료 시 agent는:

1. `reports/phase_completion/P{N}_review.md` 생성
2. PowerShell prompt에 요약 출력 + review URL/path 표시
3. **사용자 입력 대기**:
   ```
   [Agent] Phase P2 완료. 리뷰 문서: reports\phase_completion\P2_review.md
   [Agent] 진행 옵션:
     [G] GO       → P3 진행
     [R] RERUN    → P2 일부/전체 재실행
     [A] ABORT    → 일시 중지
     [I] INSPECT  → 추가 진단 정보 출력
   선택: _
   ```
4. 선택에 따라 분기

**Review 문서 구조 (공통)**:
- Phase summary (목표, 완료 조건)
- Quantitative results (수치, plot 링크)
- Anomaly log (warning, retry 이력)
- Recommendation (다음 phase로 진행 권장 여부)
- Reviewer 결정 기록란

---

## 4. Master Phase List (v2)

| Phase | Name | Agent Time | Manual Time | HITL Gate |
|---|---|---|---|---|
| P0 | Environment Setup & Health Check | 20분 | 10분 (장비 연결) | yes |
| P1 | EAS Energy Model Extraction | 5분 | 0 | optional |
| P2 | Idle Leakage Characterization | 1시간 | **3시간 (수동 측정)** | yes |
| P3 | Microbenchmark Campaign | 2시간 | **8시간 (배치 측정)** | yes |
| P4 | C_eff Regression Training | 30분 | 0 | yes |
| P5 | **Validation Gate** | 20분 | 0 | **HARD GATE** |
| P6 | Camera Scenario Measurement | 1시간 | **6시간 (수동 측정)** | yes |
| P7 | Camera Fine-tuning | 1시간 | 0 | yes |
| P8 | Cross-validation | 30분 | 0 | yes |
| P9 | Final Deliverable | 1시간 | 30분 (review) | yes |

> **Manual time이 dominant**. Agent는 측정 protocol을 최대한 **batch화**하여 사용자 개입 횟수 최소화.

---

## 5. Phase Details

---

### **Phase P0: Environment Setup & Device Health Check**

#### Agent Auto Tasks

```powershell
# orchestrator.ps1 발췌 (예시)
adb.exe devices
adb.exe root; Start-Sleep -s 2; adb.exe wait-for-device
adb.exe remount
adb.exe shell "echo 0 > /proc/sys/kernel/perf_event_paranoid"
```

1. **Connectivity & permissions**
   - `adb.exe devices` → 1 device
   - `adb root && adb remount` 성공
   - `perf_event_paranoid = 0` 적용

2. **Device info collection → `data/device_info.json`**
   - Model, fingerprint, kernel
   - CPU topology (`/proc/cpuinfo`, cluster mapping)
   - All OPPs per cluster
   - PMU event support (`/sys/bus/event_source/devices/armv8_*/events/`)

3. **Critical path 검증**
   ```
   /sys/class/thermal/thermal_zone*/temp
   /sys/kernel/debug/energy_model/
   /sys/devices/system/cpu/cpufreq/policy*/scaling_*
   /data/local/tmp/ writable
   ```

4. **Shell bridge 검증**
   - WSL 존재 여부 (`wsl --status`)
   - Git Bash 경로 (`Test-Path "C:\Program Files\Git\bin\bash.exe"`)
   - 둘 중 하나로 `start_recording.sh --help` 호출 성공 확인

5. **Camera script smoke test**
   - `start_recording.sh FHD30 5` → 5초 녹화 → file 생성 → 삭제
   - 정상 종료 코드 확인

6. **Manual power 측정 환경 확인**
   - 사용자에게 prompt:
     - Monsoon HVPM 등 장비 모델 입력 → 메타데이터 저장
     - 측정 채널 매핑 (어떤 rail = Big/Mid/Little) 입력
     - 측정 sampling rate 확인 (≥1kHz 권장)
     - Sync 방법 확인 (수동 timestamp / GPIO 가능 여부)
   - `data/measurement_setup.json` 저장

#### HITL Review (P0)
- 사용자: 장비 연결 완료 확인
- Agent 생성: `reports/phase_completion/P0_review.md`
- **GO 조건**: 모든 health check PASS + 측정 환경 설정 완료

#### Completion Criteria ✅
- [ ] `data/device_info.json` 생성, 모든 필수 필드
- [ ] Shell bridge (WSL 또는 Git Bash) 동작 확인
- [ ] Camera shell script smoke test 성공
- [ ] Power 측정 setup 메타데이터 저장
- [ ] HITL approval

---

### **Phase P1: EAS Energy Model Extraction**

순수 agent 작업, 5분.

#### Agent Tasks
1. `adb.exe shell "cat /sys/kernel/debug/energy_model/..."` 전체 dump
2. Parse → `data/phase1_eas/eas_table.csv`
3. Sanity check (monotonic, all OPPs)

#### HITL Review
- Optional, 단순 확인만

#### Completion Criteria ✅
- [ ] `eas_table.csv` 행 = (clusters × OPPs)
- [ ] Monotonic check PASS

---

### **Phase P2: Idle Leakage Characterization**

#### Agent Generated Artifacts (사람이 실행 전 산출물)

1. **`scripts/manual/P2_leakage_protocol.md`** (사람용 instruction)
   ```
   # P2 Idle Leakage 측정 Protocol
   
   ## 준비
   1. 폰 USB 분리, 측정 케이블만 연결
   2. Airplane mode ON, 화면 OFF
   3. Monsoon 4.2V (또는 device nominal Vbat)
   
   ## 측정 단위 (총 72 회, 약 3시간)
   각 단위마다:
   - Agent가 "준비됨? [Y/n]" 출력 → Y 입력
   - Agent: device를 (cluster=X, OPP=Y, idle=enforced) 상태로 set
   - Agent: "5초 후 측정 시작" countdown
   - Agent: device에 sync marker 기록 (sysfs write)
   - 사용자: Monsoon START 버튼
   - Agent: 30초 idle 유지, Perfetto trace
   - 사용자: Monsoon STOP, CSV save as 'P2_{tag}.csv' to data/phase2_leakage/power/
   - Agent: file 검증 + ingest
   ```

2. **`scripts/agent/P2_runner.ps1`** (agent 실행 자동화)
   - 각 단위마다 사용자 prompt, device control, trace 수집
   - 사용자가 CSV 저장하면 즉시 ingest & sanity check

#### Measurement Matrix
```
Clusters: [big, mid, little]
OPPs: 각 cluster의 전체 (예: 8개)
Thermal states: [cold, warm, hot] (자연 sweep, TMU 실측)
Total: 3 × 8 × 3 = 72 units
```

#### Per-unit Protocol (Agent driven, Human triggered)

```
Loop unit (cluster, opp, thermal):
  1. Agent: thermal 준비 안내 (cold = 30분 idle, warm = 직전 stress 후, hot = heavy stress 후)
  2. Agent: TMU 폴링하여 target 도달 확인
  3. Agent: device 설정
     - Governor = userspace
     - Set OPP
     - Force cluster idle (다른 cluster에 light load, 측정 cluster는 hotplug-off 또는 affinity 격리)
  4. Agent: "측정 준비 OK. Monsoon START 후 Enter:" 출력
  5. 사용자: Monsoon 트리거 → Enter
  6. Agent: sync marker (sysfs 또는 ftrace event) 기록
  7. Agent: Perfetto trace 30s
  8. Agent: trace 정지
  9. Agent: "Monsoon STOP 하고 CSV 저장 후 경로 입력:" 출력
  10. 사용자: 파일 저장 → 경로 입력 (또는 default name)
  11. Agent: CSV 파싱, sync marker와 정합, sanity check
      - 30s 윈도우 추출
      - Average power, std 계산
      - std/avg < 5% → PASS, > 10% → retry 권장
  12. Agent: 다음 unit으로
```

#### Sync Marker 방법
- `adb.exe shell "echo SYNC > /sys/kernel/tracing/trace_marker"` → ftrace timeline에 기록
- 동시에 시스템 시각(POSIX timestamp) host log에 기록
- Power CSV는 측정 장비의 시각 기준 → cross-correlation으로 ±20ms 정합

#### Data Processing (Agent Auto)
```python
# 모든 unit 측정 후
for csv in glob("data/phase2_leakage/power/*.csv"):
    sync_time = find_sync_marker(corresponding_trace)
    power_window = extract_window(csv, sync_time, sync_time+30s)
    P_avg = power_window.mean()
    df.append({cluster, opp, V, T_avg, P_avg})

# Leakage model fitting
for cluster in clusters:
    fit(P = a * V^n * exp(b * (T-25)))
    save to models/leakage.pkl
```

#### HITL Review (P2)
- Agent 생성: `reports/phase_completion/P2_review.md`
  - Per-cluster fit R², residual plot
  - Anomaly log (재측정 권장 unit 표시)
- 사용자: GO / RERUN(특정 unit) / ABORT

#### Completion Criteria ✅
- [ ] 72 unit 중 ≥ 65 unit 정상 데이터
- [ ] Per-cluster fit R² > 0.85
- [ ] HITL GO 승인

---

### **Phase P3: Microbenchmark Measurement Campaign**

#### Agent Generated Artifacts

1. **Microbenchmark binaries**
   - 5종 (Dhrystone, STREAM, Linpack-NEON, ptr-chase, branch-stress)
   - Source code agent가 생성, NDK로 크로스 컴파일 또는 사전 빌드된 binary push
   - `adb.exe push benchmarks/* /data/local/tmp/`
   - 각 binary `--selftest` 검증

2. **`scripts/manual/P3_microbench_protocol.md`** (사람용)
   - 측정 360 unit 안내
   - **Batch mode 권장**: 같은 thermal 조건에서 OPP/workload만 바꿔가며 연속 측정 → 사람 개입 최소화

3. **`scripts/agent/P3_runner.ps1`**
   - Agent가 device 제어 + workload 실행 + perfetto 수집
   - 사용자는 측정 시작/정지/CSV 저장만 반복

#### Batch 측정 전략 (사람 부담 최소화)

기존: 360 × 사람 개입 = 무리

개선: **Thermal 그룹 × OPP 그룹 × workload 그룹** 단위 묶음

```
Batch 1 (cold thermal):
  Cluster=big:
    For OPP in [lowest...highest]:
      For workload in [dhry, stream, linpack, ptrchase, branch]:
         agent: setup + perfetto + run + ingest
         user: Monsoon 1회 START → 5 workloads 연속 측정 → STOP, CSV 1개 (5개 윈도우 포함)
         agent: 5개 윈도우를 sync marker 기준으로 분리

→ 360 unit이 (3 cluster × 8 OPP × 3 thermal) = 72 batches로 축소
→ 사람 개입 72회 (각 ~2.5분 측정) = 약 3시간 active time
```

#### Per-batch Protocol

```
Batch (cluster, opp, thermal):
  1. Agent: thermal 안내, TMU 도달 확인
  2. Agent: cluster, OPP 설정
  3. Agent: "Monsoon START 후 Enter (5개 workload 연속, 약 2.5분):" 
  4. 사용자: START → Enter
  5. For workload in [dhry, stream, linpack, ptrchase, branch]:
     - Agent: sync marker (workload 이름 포함)
     - Agent: 5초 warm-up
     - Agent: 30초 perfetto trace + workload run
     - Agent: 10초 idle (간격 분리용)
  6. Agent: "STOP 후 CSV 저장 (P3_{batch_tag}.csv):"
  7. 사용자: CSV save → Enter
  8. Agent: 5개 윈도우 자동 분리, 검증
```

#### Feature Extraction (Agent Auto)

```python
# 1ms windowed
for trace in glob("data/phase3_microbench/traces/*.pftrace"):
    df = perfetto_to_features(trace, window_ms=1)
    # columns: timestamp, cpu, IPC, MPKI_LL, SIMD_density, 
    #          stall_be_mem_ratio, mem_access_rate, op_ratio
    df_power = ingest_power_csv(corresponding_csv)
    df_joined = sync_join(df, df_power, tolerance_ms=20)
    save to data/processed/microbench_features.csv
```

#### HITL Review (P3)
- Agent: `P3_review.md`
  - Total measurements 72 batches × 5 workloads = 360 windows
  - Success rate, missing combinations
  - Feature coverage map (PMU feature space hole 시각화)
  - Power std/avg per workload (잡음 진단)
- 사용자 결정

#### Completion Criteria ✅
- [ ] 360 windows 중 ≥ 340 valid (≥ 94%)
- [ ] Feature coverage가 camera workload 예상 범위 포괄
- [ ] HITL GO

---

### **Phase P4: C_eff Regression Model Training**

순수 agent, 사람 review만.

#### Agent Tasks

1. **Target 계산**
   ```python
   df['P_leak_pred'] = leakage_model.predict(df)
   df['P_dyn'] = df['P_measured'] - df['P_leak_pred']
   df['C_eff'] = df['P_dyn'] / (df['V']**2 * df['f_hz'])  
   # microbench util≈1
   ```

2. **3 모델 후보 학습 비교**
   - Bayesian Ridge (1차 선택)
   - Lasso
   - XGBoost (ceiling 확인)

3. **Per-cluster training, GroupKFold(by workload) CV**

4. **Best model 선정 & save**
   - `models/ceff_regression.pkl`
   - Coefficient / feature importance 리포트

#### HITL Review (P4)
- Agent: `P4_review.md`
  - 모델별 CV MAPE 비교 표
  - 선정 모델의 coefficients (Bayesian Ridge의 경우 mean + std)
  - Feature importance plot
- 사용자: 모델 선정 동의 / 다른 모델로 변경 요청

#### Completion Criteria ✅
- [ ] 3 cluster 모두 학습
- [ ] Group-CV MAPE < 10% (in-distribution)
- [ ] HITL 모델 선정 승인

---

### **Phase P5: Validation Gate (HARD GATE)**

#### Agent Tasks

1. **Leave-One-Workload-Out CV**
2. **End-to-end pipeline test** (1 trace → mW prediction)
3. **Residual diagnostics**
4. **Granularity sweep**: 1ms / 10ms / 100ms / 1s MAPE

#### HITL Review (P5) — Critical Decision Point

**`P5_review.md` 구조**:
```
## Decision Required: P6 진행 가능 여부

### Criteria
- LOWO MAPE per cluster: 
  - big:   X.X%  [목표 <12%, 결과 PASS/FAIL]
  - mid:   X.X%
  - little: X.X%
- Granularity table: 1ms / 10ms / 100ms / 1s 별 MAPE
- Residual bias: ≈0 / systematic

### Recommendation
[Agent의 판단: PROCEED / CONDITIONAL_PROCEED / RETURN_TO_P3]

### Diagnosis (if FAIL)
- Hypothesis: PMU counter set / feature missing / data coverage
- Suggested action

### Reviewer Decision
[ ] GO to P6
[ ] RERUN P4 with different model
[ ] RETURN to P3 for additional data
[ ] ABORT
```

#### Completion Criteria ✅ (Hard Gate)
- [ ] LOWO MAPE < 12% per cluster **OR** 사용자가 risk 수용
- [ ] Granularity 100ms 이상에서 MAPE < 8% (deliverable 관점에서 중요)
- [ ] HITL 명시적 GO

---

### **Phase P6: Camera Scenario Measurement**

#### Agent Generated Artifacts

1. **`scripts/manual/P6_camera_protocol.md`**
2. **`scripts/agent/P6_runner.ps1`** — camera shell script 호출 통합

#### Scenario Matrix
```yaml
scenarios: [FHD30, FHD60, UHD30, UHD60, 8K30]
thermal: [cold, warm, hot]
repeats: 3
total: 5 × 3 × 3 = 45 units
```

#### Camera Shell Script Integration

Agent의 shell bridge (`shell_bridge.ps1`):
```powershell
function Invoke-CameraScript {
    param([string]$ScriptName, [string[]]$Args)
    
    if (Get-Command wsl -ErrorAction SilentlyContinue) {
        $wslPath = wsl wslpath -a $PSScriptRoot
        wsl bash -c "cd $wslPath/../camera_control && ./$ScriptName $($Args -join ' ')"
    } elseif (Test-Path "C:\Program Files\Git\bin\bash.exe") {
        & "C:\Program Files\Git\bin\bash.exe" -c "cd '$PSScriptRoot/../camera_control' && ./$ScriptName $($Args -join ' ')"
    } else {
        throw "No shell bridge available (WSL nor Git Bash)"
    }
}
```

#### Per-unit Protocol

```
Unit (scenario, thermal, repeat):
  1. Agent: 사전 체크 (battery ≥ 40%, thermal target, no background apps)
  2. Agent: governor = schedutil (production setting)
  3. Agent: camera_control/set_resolution.sh {scenario}
  4. Agent: camera launch (camera_control/launch.sh)
  5. Agent: "Monsoon START 후 Enter:" → 사용자
  6. Agent: 5초 baseline (preview only)
  7. Agent: sync marker "RECORDING_START"
  8. Agent: camera_control/start_recording.sh
  9. Agent: 60초 perfetto trace
  10. Agent: camera_control/stop_recording.sh
  11. Agent: sync marker "RECORDING_END"
  12. Agent: 5초 tail (preview)
  13. Agent: "STOP, CSV save (P6_{scenario}_{thermal}_{rep}.csv):" → 사용자
  14. Agent: camera close, recording file 삭제 (storage)
  15. Agent: 데이터 검증
```

#### Frame-level Phase Separation

Perfetto trace에서 atrace `camera`, `gfx` 카테고리로 frame boundary 추출:
- `Camera::onCaptureCompleted` → frame done events
- `BufferQueue` → frame produce/consume
- Recording phase 60s 내 phase 분리: capture-dominant / encode-dominant 등

#### HITL Review (P6)
- Per-scenario power distribution plot
- Frame rate 안정성 (실제 FPS vs target)
- Thermal throttling 발생 여부 (특히 8K30)
- 측정 실패 unit 목록
- 사용자: GO / 특정 scenario rerun

#### Completion Criteria ✅
- [ ] 45 unit 중 ≥ 40 valid
- [ ] 각 scenario 최소 2 valid repeats
- [ ] Recording 정상 (atrace에 frame drop 비율 보고)
- [ ] HITL GO

---

### **Phase P7: Camera Fine-tuning & Final Model**

#### Agent Tasks

1. **Bayesian posterior update** with camera data
2. **Scenario bias term** (per-scenario small correction)
3. **Idle/active 분리** (idle_residency from sched_switch)
4. **Final model save** → `models/final_model.pkl`
5. **Inference CLI 생성** → `scripts/agent/predict_power.py`

#### HITL Review (P7)
- Updated coefficient (prior vs posterior)
- In-distribution MAPE (camera data 자체에 대해)
- Inference CLI sample run 결과

#### Completion Criteria ✅
- [ ] `final_model.pkl` 생성
- [ ] CLI 정상 동작
- [ ] In-distribution MAPE < 10%
- [ ] HITL approval

---

### **Phase P8: Cross-validation**

#### Agent Tasks

1. **In-scenario** (held-out repeat)
2. **LOSO** (8K30 별도 강조)
3. **Cross-thermal** (cold 학습 → warm/hot 예측)
4. **Energy integral** (60s 누적, deliverable의 핵심)
5. **Granularity sweep** (1ms / 10ms / 100ms / 1s)

#### Master Completion Criteria

| 지표 | 목표 |
|---|---|
| In-scenario MAPE @ 1ms | < 10% |
| In-scenario MAPE @ 100ms | < 7% |
| LOSO MAPE (FHD/UHD) | < 15% |
| 8K30 LOSO | < 25% (uncertainty 명시) |
| 60s energy error | < 5% |

#### HITL Review (P8) — Final Quality Check
- 위 모든 지표 표
- Per-scenario plot (predicted vs actual)
- 8K30 extrapolation 한계 명시
- 사용자: 최종 deliverable 진행 / 추가 보정 필요

#### Completion Criteria ✅
- [ ] 모든 master criteria 통과 (또는 사용자 risk 수용)
- [ ] Validation 리포트
- [ ] HITL GO to P9

---

### **Phase P9: Final Deliverable**

#### Agent Tasks

1. **Final report** (`reports/final_report.md` + PDF 변환)
2. **Deliverable package** 구성
3. **Reproduction guide** (Windows 환경 기준)
4. **Inference CLI 테스트** (다른 위치/Python venv에서)

#### Per-scenario Summary Table (Deliverable 핵심)

| Scenario | Big avg | Mid avg | Little avg | Total avg | Energy/60s | Confidence |
|---|---|---|---|---|---|---|
| FHD30 | XX mW | XX | XX | XX mW | XX mJ | high |
| FHD60 | | | | | | high |
| UHD30 | | | | | | high |
| UHD60 | | | | | | medium |
| 8K30 | | | | | | low (extrap.) |

#### HITL Review (P9)
- 사용자: final report 검토, deliverable 인수

#### Completion Criteria ✅
- [ ] `deliverable/` 완성
- [ ] CLI 재현 가능
- [ ] 사용자 인수 완료

---

## 6. Cross-cutting (v2 보정)

### 6.1 Windows-specific Considerations

| 항목 | 처리 |
|---|---|
| Path separator | Python `pathlib.Path` 일관 사용 |
| Line ending | Shell script 호출 시 CRLF → LF 변환 (`dos2unix` 또는 git autocrlf) |
| ADB hang | `adb.exe kill-server` after each phase + retry logic |
| Long path | `\\?\` prefix 사용 (Windows 260 char limit) |
| Console encoding | UTF-8 force (`chcp 65001`, Python `-X utf8`) |

### 6.2 HITL Communication Channel

**1차**: PowerShell stdout/stdin (prompt-based)
**2차** (선택): web UI on `localhost:8080`
- `python -m http.server`로 review 문서 호스팅
- 사용자가 브라우저에서 plot 확인 + GO 버튼

### 6.3 Manual Measurement Bookkeeping

Agent가 모든 측정 단위에 대해 `data/measurement_log.csv` 유지:
```
unit_id, phase, scenario, cluster, opp, thermal, requested_at, started_at, 
power_csv_path, trace_path, sync_offset_ms, validated, notes
```

각 unit이 완료되면 즉시 update → 중간 crash 시 resume 용이.

### 6.4 Sync Validation

수동 측정에서 sync 오차가 모델 정확도에 미치는 영향이 크므로, 매 측정 단위에서:

```python
def validate_sync(trace, power_csv, sync_marker_time):
    # Power CSV에서 power transient 시점 탐지
    power_edge_time = detect_power_jump(power_csv, threshold=50mW)
    # Trace에서 sync marker 시점 + workload start
    workload_start = sync_marker_time + 5  # 5초 후 workload
    
    offset = power_edge_time - workload_start
    if abs(offset) > 100ms:
        return WARN  # 사용자에게 재측정 권유
    return offset  # ±20ms 이내면 OK, 후처리에 사용
```

---

## 7. Updated Phase Decision Tree

```
START
  ↓
P0 (env+device+manual setup) → HITL review → GO?
  ↓ yes
P1 (EAS, auto) → log
  ↓
P2 (leakage, 72 manual units) → HITL review → R²>0.85?
  ↓ yes
P3 (microbench, 72 batches × 5 workloads) → HITL review → coverage OK?
  ↓ yes
P4 (training, auto) → HITL model selection
  ↓
P5 (validation HARD GATE) → HITL critical decision
  ↓ GO
P6 (camera, 45 manual units) → HITL review
  ↓ yes
P7 (fine-tune, auto) → HITL
  ↓
P8 (validation, auto) → HITL final quality
  ↓ yes
P9 (deliverable) → HITL acceptance
  ↓
END
```

---

## 8. Manual Effort Estimate

| Phase | 사용자 active 시간 | 비고 |
|---|---|---|
| P0 | 30분 | 장비 setup, smoke test review |
| P1 | 5분 | review only |
| P2 | **3시간** | 72 unit, each ~2.5분 |
| P3 | **3시간** | 72 batch, each ~2.5분 (5 workloads back-to-back) |
| P4 | 15분 | review only |
| P5 | 30분 | critical review |
| P6 | **3시간** | 45 unit, each ~3분 |
| P7 | 15분 | review |
| P8 | 30분 | final quality review |
| P9 | 30분 | acceptance |
| **Total** | **~12 시간** | 분산하여 진행 가능 (1주 페이스) |

Wall-clock total (agent 작업 시간 포함, cool-down 등): **약 2-3주**

---

## 9. Open Items

| Item | Default Assumption | Verify When |
|---|---|---|
| Shell bridge choice | WSL2 first, fallback Git Bash | P0 |
| Camera shell script args | `start_recording.sh {scenario} [duration]` 추정 | P0 smoke test |
| Power CSV format | timestamp, current, voltage, power 컬럼 가정 (Monsoon default) | P2 첫 측정 |
| Sync precision 실제 달성 | ±20ms 가정, P2에서 실측 검증 | P2 |
| Voltage 실측 가능? | OPP→V mapping에 의존 가정 | P0 |

---

## 10. Quick Reference: Operating Commands (Windows)

```powershell
# 진입점
cd C:\work\cpu_power_prediction
.\scripts\agent\orchestrator.ps1

# 특정 phase부터 resume
.\scripts\agent\orchestrator.ps1 -FromPhase P3

# Phase 하나만 실행
.\scripts\agent\orchestrator.ps1 -Phase P5 -OnlyThis

# 상태 조회
.\scripts\agent\orchestrator.ps1 -Status

# Dry run (plan validation, no device interaction)
.\scripts\agent\orchestrator.ps1 -DryRun

# Resume after manual measurement (대화형 진행 중)
# → 사용자가 CSV 저장 후 prompt에 path 입력
```

---

*Plan v2.0 — Windows host, manual power measurement, HITL workflow*
