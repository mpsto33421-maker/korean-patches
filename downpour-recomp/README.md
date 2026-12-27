# [PC/Xbox 360] 사일런트 힐: 다운포어 한글패치 v0.3.3

**[다운로드](https://github.com/mpsto33421-maker/korean-patches/releases/tag/downpour-recomp-v0.3.3)**

[LittleBitUA의 DownpourRecomp](https://github.com/LittleBitUA/DownpourRecomp) 1.1.6용 사일런트 힐: 다운포어 한글패치입니다. Xbox 360판 게임 파일에도 적용할 수 있습니다.

## 주요 내용

- **게임 한글화**: 대사, 메뉴, 도움말, 지도, 퍼즐, 일지와 한글 폰트
- **영상 자막**: 교도소 이감 영상의 일반/3D 자막 각 20개
- **런처 한글화**: 메뉴와 설정 등 217개 문구
- **언어 선택**: 런처와 게임의 언어를 각각 한국어나 영어로 선택 가능

## PC판(DownpourRecomp 1.1.6) 적용 방법

1. ZIP 파일을 새 폴더에 모두 풉니다.
2. 게임과 런처를 닫고 `KoreanPatcher.exe`를 실행합니다. 실행되지 않으면 `패처실행.bat`을 사용하세요.
3. `PlayDownpour.exe`와 `downpour.exe`가 있는 게임 폴더를 선택합니다.
4. **원본 검사**로 확인한 뒤 **설치 / 다시 설치**를 누릅니다.
5. `PlayDownpour.exe`를 실행하고 **Settings → Advanced**에서 언어를 고릅니다.
   - **Launcher Language → 한국어 (KO)**: 저장하고 런처를 다시 실행하면 적용됩니다.
   - **Game Language → 한국어 (KO)**: 게임을 시작하면 적용됩니다.

PC판은 원본 게임 파일을 덮어쓰지 않습니다. 되돌리려면 패처에서 **원본 런처 복원**을 누르세요.

## Xbox 360판 적용 방법

PC에서 추출한 게임 폴더에 직접 패치하는 방식입니다. 원본 게임 파일을 바꾸므로 먼저 백업해 주세요.

1. ZIP의 `payload/DownpourRecomp_Korean_v0.1_DeltaPatch` 폴더에서 PowerShell을 엽니다.
2. 아래 명령에서 경로를 추출한 게임의 `CookedXenon` 폴더로 바꿔 실행합니다.

```
powershell -ExecutionPolicy Bypass -File .\Downpour_KR_Patcher.ps1 "D:\게임폴더\SHGame\CookedXenon"
```

원본은 `CookedXenon`의 상위 폴더에 있는 `KoreanPatchBackup_v0.1`에 백업됩니다. 같은 명령 끝에 `-Uninstall`을 붙이면 복원합니다.

## 주의 사항

- PC판 설치 프로그램은 1.1.6 전용입니다. 다른 버전에는 설치되지 않습니다.
- 원본 파일이 다르거나 다른 모드로 수정된 경우 설치가 중단됩니다.
- PC판은 원본 게임과 같은 NTFS 드라이브에 설치해야 합니다.
- 런처가 자동 업데이트되면 한국어 기능이 사라질 수 있습니다.
- 모든 분기와 엔딩, 3D 모드까지 확인한 것은 아닙니다.
- 게임 본편은 포함되어 있지 않습니다.

## 출처

대사 번역은 PS3 한글패치를 바탕으로 이식했습니다.

## 파일 확인

| 항목 | 값 |
| --- | --- |
| 배포 ZIP SHA-256 | `a7313a57f372cfeb83688caefca9807e3898cf01be0c4bf0e004e555a36bdcf5` |
