---
layout: blog
title: (ubuntu) Wayland 절전모드 오류해결
tags:
- ubuntu
- nvidia
---

Nvidia 를 활용하는 Ubuntu 24 Desktop(X11 → Wayland 전환) 환경에서, 디스플레이·절전·GPU 전환 점검 및 수정 내역을 단계별 프롬프트 흐름에 따라 하나의 문서로 정리했습니다. 

<br/>

---

# Ubuntu 24 Desktop (X11 → Wayland) 듀얼 모니터 및 절전 복귀 트러블슈팅 가이드

## 1. 개요 및 환경 요약
- **OS / 세션:** Ubuntu 24 Desktop (X11에서 Wayland로 전환 후 운용)
- **호스트 하드웨어:** Acer Predator Helios 16 AI (Intel Core Ultra 9 275HX, NVIDIA GeForce RTX 5070 / 5070 Ti Mobile 12GB VRAM, 32GB RAM, 하이브리드 iGPU + dGPU)
- **디스플레이 구성:** 내장 4K 모니터 + 외부 USB-C PD 케이블 연결 Full HD 포터블 모니터 (확장/단일 모드)
- **주요 활용 스택:** Python, React+TypeScript, Kotlin 개발 / Kdenlive·FFmpeg 영상 편집 / 로컬 Ollama 모델 / Brave Browser, VS Code

---

## 2. Shell Script 를 할용하는 방법

디스플레이를 연결하는 케이블과 수신의 문제 때문에 디스플레이가 불안정 하면 문제가 자주 발생한다. 케이블 문제가 있는지 확인을 우선 한 뒤, 케이블에 문제가 없을 때에는 다음의 스크립트로 디스플레이를 재정의하는 방법이 있습니다.

```bash
cat << 'EOF' > ~/fix-display.sh
#!/usr/bin/env bash
set -u

echo "[1/3] Mutter DisplayConfig PowerSaveMode 토글..."
busctl --user set-property org.gnome.Mutter.DisplayConfig /org/gnome/Mutter/DisplayConfig org.gnome.Mutter.DisplayConfig PowerSaveMode i 1 2>/dev/null || true
sleep 1
busctl --user set-property org.gnome.Mutter.DisplayConfig /org/gnome/Mutter/DisplayConfig org.gnome.Mutter.DisplayConfig PowerSaveMode i 0 2>/dev/null || true

echo "[2/3] GNOME Settings Daemon xsettings/power 재시작..."
systemctl --user restart org.gnome.SettingsDaemon.Power.target 2>/dev/null || true

echo "[3/3] 현재 DRM 커넥터 상태 확인..."
for p in /sys/class/drm/card*-*/status; do
  [ -e "$p" ] || continue
  echo "$(basename "$(dirname "$p")"): $(cat "$p")"
done
EOF
chmod +x ~/fix-display.sh
```

---

## 2. 단계별 프롬프트 흐름 및 검토·수정 요약

### 2.1. Wayland 로그인 시 Fcitx 진단 알림 및 `kimpanel` 확장
- **상황:** X11 이슈 후 Wayland 로그인 시 Fcitx의 `Wayland Diagnose` 팝업이 발생하며 `Input Method Panel` (`kimpanel`) GNOME Shell Extension 설치를 권장함.
- **검토 및 판단:**
  - 기존 Fcitx를 삭제하지 않고 그대로 유지하며, `kimpanel`은 GNOME Shell 위에서 입력기 후보/상태 팝업을 표시하는 **보조 확장** 역할만 수행함.
  - 설치하지 않으면 GNOME Shell 액티비티 검색창 입력 시 팝업이 보이지 않을 수 있음.
- **조치 내용:**
  1. GNOME 확장 관리 도구(Extension Manager 또는 브라우저 연동) 준비
  2. `Input Method Panel` (`kimpanel`) 설치 및 활성화
  3. 재로그인 또는 확장 활성화 후 액티비티 검색창·브라우저·터미널에서 한글 입력 및 팝업 표시 확인

### 2.2. X11 저하 vs Wayland 정상 동작 원인 및 CLI 진단 스크립트
- **상황:** X11에서 Brave Browser, VS Code 등 가벼운 작업에도 리소스를 과다 소모하며 느려지고, Wayland에서는 일반 속도로 동작함.
- **검토 및 판단:**
  - 하이브리드 GPU(iGPU + dGPU)와 외부 USB-C 확장 모니터 조합에서 X11의 프레임 버퍼 복사/합성 오버헤드, PRIME/Xorg/Chromium·Electron 렌더링 경로 차이, 이종 해상도·스케일링 처리 부담 등이 원인으로 작용할 수 있음.
- **점검 스크립트 (`diag_x11_wayland.sh`):**

```bash
cat << 'EOF' > ~/diag_x11_wayland.sh
#!/usr/bin/env bash
set -u

echo "=== 1. Session & Desktop ==="
echo "XDG_SESSION_TYPE=${XDG_SESSION_TYPE:-unknown}"
echo "XDG_CURRENT_DESKTOP=${XDG_CURRENT_DESKTOP:-unknown}"
echo "WAYLAND_DISPLAY=${WAYLAND_DISPLAY:-none} \vert{} DISPLAY=${DISPLAY:-none}"
uname -r

echo -e "\n=== 2. GPU & Kernel Modules ==="
lspci -nn | grep -E "VGA|3D|Display" || true
lsmod | grep -E "nvidia|nouveau|i915|xe|amdgpu" | awk '{print $1}' | sort -u || true

echo -e "\n=== 3. NVIDIA Driver & PRIME Status ==="
if command -v nvidia-smi >/dev/null 2>&1; then
  nvidia-smi --query-gpu=name,driver_version,utilization.gpu,utilization.memory,memory.used,memory.total --format=csv,noheader 2>/dev/null || nvidia-smi -L || true
else
  echo "nvidia-smi not found"
fi
if command -v prime-select >/dev/null 2>&1; then
  echo "prime-select: $(prime-select query 2>/dev/null || true)"
fi

echo -e "\n=== 4. Displays & Monitors (DRM / xrandr) ==="
for p in /sys/class/drm/card*-*/status; do
  [ -e "$p" ] || continue
  conn=$(basename "$(dirname "$p")")
  status=$(cat "$p" 2>/dev/null || echo "unknown")
  modes=$(cat "$(dirname "$p")/modes" 2>/dev/null | head -n 3 | tr '\n' ' ')
  echo "$conn: $status \vert{} modes:${modes:-none}"
done
if command -v xrandr >/dev/null 2>&1 && [ -n "${DISPLAY:-}" ]; then
  xrandr --current 2>/dev/null | grep -E " connected| disconnected|\*" || true
fi

echo -e "\n=== 5. Memory & Top CPU/MEM Consumers ==="
free -h
ps -eo pid,pcpu,pmem,comm --sort=-pcpu | head -n 12
EOF
chmod +x ~/diag_x11_wayland.sh
~/diag_x11_wayland.sh
```

### 2.3. X11 튜닝 vs Wayland 유지 비교 및 Display 모드 추천

* **검토 및 판단:**
* **Wayland 모드 유지 추천:** Python, React+TypeScript, Kotlin 개발, Kdenlive/FFmpeg 영상 편집, 로컬 Ollama 활용 환경에서 Wayland의 멀티 모니터/합성 반응성이 유리하며, Ollama·FFmpeg·개발 서버는 디스플레이 서버 영향이 적음.
* X11 병목을 파고드는 것보다 Wayland 세션을 유지하며 `kimpanel`과 앱별 호환성/GPU 자원 관리를 보완하는 것이 효율적임.


### 2.4. `gpu-supergfxctl-switch` 모드별 특징 및 `Integrated` 검토

* **검토 내용:**
* `Integrated`: 외장 GPU 전원을 끄고 내장 GPU만 사용해 배터리 효율 최상(전환 시 로그아웃/재부팅 필요).
* `Hybrid`: 내장 GPU 기본 + 고부하 시 외장 GPU 오프로드.
* `Vfio`: 가상머신(KVM/QEMU) GPU 패스스루용.
* `AsusEgpu`: ASUS 전용 eGPU 제어용.
* `AsusMuxDgpu`: MUX 전환으로 외장 GPU 직접 구동(배터리 소모 큼).


* **외부 모니터(iGPU 연결 USB-C) 호환성:** 후면 USB-C 포트 중 Intel iGPU(Thunderbolt 4) 직결 포트를 사용하면 `Integrated` 상태에서도 외부 모니터 단일·확장 출력이 가능함.

### 2.5. `Failed to switch to Integrated profile` 오류 진단 및 원인 분석

* **상황:** Wayland에서 `Integrated` 전환 시 `Failed to switch to Integrated profile. Please try again or check system logs.` 오류 발생.
* **진단 명령:**

```bash
journalctl /usr/bin/gnome-shell -n 40 --no-pager | grep -iE "gpu|supergfx|switcher|error"
supergfxctl -g; supergfxctl -s
fuser -v /dev/nvidia* 2>/dev/null || true
lsmod | grep -E "nvidia|nouveau"
```

* **원인:** `supergfxctl` 명령이 설치되어 있지 않음(`command not found`), `supergfxd` 백그라운드 데몬 부재, `gnome-shell` 등 프로세스의 NVIDIA 디바이스 점유, Acer 계열 기기의 ASUS `supergfxctl` 하드웨어/펌웨어 제어 경로 미지원.

### 2.6. 절전(Sleep) 복귀 후 내장 4K Freeze 현상 진단 및 설정 확인

* **상황:** 절전 복귀 후 내장 4K 모니터 커서는 멈추고 외부 USB-C FHD 모니터만 커서가 움직이며 터미널 입력에 문제가 발생함.
* **기존 NVIDIA 설정 확인 결과:**
* `nvidia-suspend`, `nvidia-hibernate`, `nvidia-resume` 서비스 `enabled` 확인.
* `/proc/driver/nvidia/params`에서 `PreserveVideoMemoryAllocations: 1` 이미 활성화됨(추가 변경 스크립트 불필요).

* **VS Code / Brave 확인 결과:**
* VS Code 콘솔의 `X11` 표기는 Electron/Chromium 호환성 문자열이며 `--ozone-platform-hint=auto` 인자가 전달됨.
* Brave(1.100.62 / Chromium 158)는 `brave://flags`에 Ozone 항목이 노출되지 않을 수 있으며 CLI 플래그(`--ozone-platform-hint=auto`) 활용 가능.

* **커널 로그 확인 결과:**
* 절전 모드 `[s2idle]` 확인.
* `i915 0000:00:02.0: [drm] *ERROR* Atomic update failure on pipe A` 반복 발생 및 `ucsi_acpi USBC000:00: con1: failed to register partner alt modes (-5)` 로그 확인.

### 2.7. GRUB 커널 파라미터 적용 및 재부팅 후 `ucsi_acpi` 확인

* **적용 스크립트:**

```bash
sudo cp /etc/default/grub /etc/default/grub.bak
sudo sed -i 's/^GRUB_CMDLINE_LINUX_DEFAULT="\([^"]*\)"/GRUB_CMDLINE_LINUX_DEFAULT="\1 i915.enable_psr=0 i915.enable_dc=0"/' /etc/default/grub
grep GRUB_CMDLINE_LINUX_DEFAULT /etc/default/grub
sudo update-grub
sudo reboot
```

* **재부팅 후 검증 스크립트:**

```bash
cat /proc/cmdline
journalctl -b -k | grep -iE "Atomic update failure|ucsi_acpi"
```

* **결과 및 `unknown error 256` 해석:**
* `/proc/cmdline`에 `i915.enable_psr=0 i915.enable_dc=0` 반영 및 `Atomic update failure on pipe A` 해소 확인.
* `ucsi_acpi USBC000:00: unknown error 256`은 USB-C/EC 펌웨어가 반환한 비표준 상태 코드(256)를 커널 `ucsi_acpi`가 미등록 코드로 출력하는 메시지. 화면 출력·충전이 정상이라면 치명적 오류는 아니며, 필요 시 케이블 방향 변경·다른 USB-C 포트 테스트·전원/케이블 점검을 진행함.

### 2.8. 전력 소모 영향, UEFI `dbx` 알림 구분, 대체 전환 도구 검토

* **디스플레이 전력 소모 증가 요인:**
* `i915.enable_psr=0` (Panel Self Refresh 비활성화) 및 `i915.enable_dc=0` (Display C-states 절전 비활성화) 적용 시 패널/디스플레이 엔진 절전 진입이 줄어들어 배터리 구동 시 전력 소모가 늘어날 수 있음.

* **펌웨어 알림 구분:**
* `Firmware Updater`의 `Firmware update available for UEFI dbx (20180401 -> 20260707)`는 Secure Boot 차단 목록 업데이트 알림이며 GPU 스위처 실패와는 별개 항목임.

* **적용 방식 및 대안 도구 검토:**
* `i915.enable_psr=0` / `i915.enable_dc=0`은 **GRUB(`GRUB_CMDLINE_LINUX_DEFAULT`)** 방식으로 관리하는 것을 권장함.
* `supergfxctl` / `gpu-supergfxctl-switch`는 비활성화하고, `system76-power`나 `prime-select`의 무리한 혼용 대신 **Ubuntu 24 Wayland 기본 Hybrid + GNOME Power Saver 전원 모드 + 고부하 GPU 작업(Ollama/영상 인코딩) 분리**로 운용하는 방식을 권장함.
* 원상 복구 시 백업 파일로 복원 가능:

```bash
sudo cp /etc/default/grub.bak /etc/default/grub && sudo update-grub && sudo reboot
```

---

## 3. 다음 X11 → Wayland 전환 시 빠른 체크리스트

1. Wayland 로그인 후 `kimpanel` 확장으로 한글 입력 팝업 동작 확인
2. `~/diag_x11_wayland.sh`로 세션·GPU·디스플레이 상태 점검
3. `cat /proc/driver/nvidia/params | grep PreserveVideoMemoryAllocations` 값이 `1`인지 확인
4. 절전 복귀 Freeze 발생 시 `cat /sys/power/mem_sleep` 및 `journalctl -b -k`에서 `Atomic update failure` 여부 확인 후 필요 시 GRUB에 `i915.enable_psr=0 i915.enable_dc=0` 적용 및 재부팅
5. `gpu-supergfxctl-switch` 오류 발생 시 확장 비활성화 및 GNOME 전원 모드·외장 GPU 점유 작업 관리로 전환
