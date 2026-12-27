# [PS1] 샤먼킹 스피리트 오브 샤먼 한글패치 v2.1

**[다운로드](https://github.com/mpsto33421-maker/korean-patches/releases/tag/shaman-king-spirit-of-shamans-v2.1)**

![한글 메뉴 화면](images/menu.png)

| 스토리 | 대전 |
| :---: | :---: |
| ![스토리 대화](images/story.png) | ![대전 승리 화면](images/battle.png) |
| **설정** | **퀴즈** |
| ![설정 화면](images/options.png) | ![퀴즈 화면](images/quiz.png) |

## 패치 종류

두 가지 구성 중 하나를 고르고, 오프닝 영상 교체 여부를 선택합니다.

| 구성 | 기존 오프닝 | Over Soul 오프닝 |
| --- | --- | --- |
| 1. 한글패치 + 모든 요소 해금 | `..._UNLOCK.bps` | `..._UNLOCK_OPENING.bps` |
| 2. 한글패치 + 모든 요소 해금 + 하오 추가 | `..._UNLOCK_HAO.bps` | `..._UNLOCK_HAO_OPENING.bps` |

BPS 파일명은 모두 `Shaman_King_Korean_FINAL_v2.0`으로 시작합니다.

안정적인 플레이를 우선하신다면 하오 추가가 없는 1번을 권장합니다. 모든 플레이 상황에서의 구동 안정성은 보장하지 않습니다.

## 적용 방법

**방법 1. BAT 사용 (Python 3 필요)**

1. ZIP 파일의 내용을 모두 같은 폴더에 풉니다.
2. 일본판 원본 BIN을 `APPLY_PATCH.bat`에 끌어다 놓고 1번 또는 2번을 고릅니다.
3. 오프닝 영상을 바꾸려면 `y`, 기존 오프닝을 쓰려면 `n`을 입력합니다.
4. 만들어진 CUE 파일로 게임을 실행합니다.

**방법 2. BPS 직접 적용**

1. 일본판 원본 BIN에 위 표의 BPS 파일 하나만 적용합니다.
2. 결과 BIN의 이름을 동봉된 CUE 안의 파일 이름과 맞추고, 같은 폴더에 둡니다.

- 반드시 일본판 원본에 한 번만 적용해 주세요. 여러 패치를 겹쳐 적용할 수 없습니다.
- 이전 상태 저장을 불러오지 말고, 새 CUE로 처음부터 부팅해 주세요.
- 패치 파일과 결과 파일의 이름에는 내부 버전인 v2.0이 표시됩니다.
- 게임 본편과 BIOS는 포함되어 있지 않습니다.

## 파일 확인

| 항목 | 값 |
| --- | --- |
| 원본 BIN 크기 | 609,560,784바이트 |
| 원본 BIN SHA-256 | `b4934fdde02eb7c17ead79d877f3e56ab32332e9391c9509dfa7d6f81a518b58` |
| 배포 ZIP SHA-256 | `02ca12cbf919bfb79b423a005dc9566edcf59586c3a2d18749dd6602b226107e` |
