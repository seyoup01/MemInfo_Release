# MemInfoMonitor — 배포 패키지

Android PSS Memory Monitor 의 Windows 배포용 바이너리 패키지입니다.
**Python / ADB 사전 설치 없이** 실행할 수 있습니다.

## 빠른 시작

1. 이 저장소를 ZIP 으로 다운로드하거나 clone
2. `MemInfoMonitor.exe` 더블클릭
3. Android 기기를 USB 디버깅 켠 상태로 연결

## 폴더 구성

```
MemInfoMonitor/
├── MemInfoMonitor.exe      ← 실행 진입점
├── _internal/              ← Python / Qt 의존성 (수정 금지)
├── assets/
│   └── adb/                ← 번들 Android Platform-Tools
│       ├── adb.exe
│       ├── AdbWinApi.dll
│       └── AdbWinUsbApi.dll
└── README_사용법.txt        ← 한글 사용자 안내
```

## ADB 폴백 동작

앱은 다음 순서로 ADB 를 탐색합니다.

1. **번들** — `assets/adb/adb.exe` (기본 동작)
2. **시스템 PATH** — 위가 동작하지 않으면 `PATH` 의 `adb` 사용
3. **자동 다운로드** — 둘 다 없으면 Google 공식 platform-tools 자동 다운로드 다이얼로그

## 변경 사항 (이번 업데이트)

- ADB subprocess 호출 시 cmd 콘솔 창이 깜빡거리던 현상 제거
  (`CREATE_NO_WINDOW` + `STARTUPINFO.SW_HIDE` 적용)

## 빌드 정보

- Python 3.13 + PyQt6 6.x + pyqtgraph
- PyInstaller 6.20 (onedir 모드)
- 빌드 스크립트: 원본 저장소의 `MemInfoMonitor/build_release.ps1`

## 라이선스

`assets/adb/` 에 포함된 Android Platform-Tools 는 Android Software Development Kit License Agreement 를 따릅니다.
