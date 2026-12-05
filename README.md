# SOMBRAS: negative frames 한글 패치

[English](README.en.md)

*SOMBRAS: negative frames*의 Windows GOG판에 한국어를 추가하는 비공식 패치입니다. 원작은 Maboroshi Artworks가 개발하고 Entalto Publishing이 배급했습니다. [GOG 게임 페이지](https://www.gog.com/en/game/sombras_negative_frames)

## 한글화 범위

- 메뉴, 설정, 조작 안내, 대사, 임무, 아이템, 일지와 휴대전화 메시지
- 화면 이미지 36개의 문구
- 영상 27개의 한글 자막. 기존 화면 자막과 음성을 보존합니다.

## 지원 버전

한글 패치 **v1.0.0**은 Windows용 **GOG 빌드 `60273877569574921`**의 원본 파일에 적용합니다. 설치 도구는 원본 PAK와 IoStore 파일을 확인합니다. 해당 빌드의 복사본에서 설치와 제거를 확인했습니다. 최종 패치의 게임 내 동작과 Steam판 호환성은 미확인입니다.

## 설치

배포 파일은 `SOMBRAS-Korean-Patch-v1.0.0-GOG.zip`이며 약 60 MB입니다. 압축을 푼 뒤 게임 설치 드라이브에 300 MB 이상의 여유 공간을 확보하세요.

1. 게임을 종료하고 ZIP의 파일을 한 폴더에 모두 풉니다.
2. `Patch.cmd`를 실행하고 `1`을 입력합니다.
3. `Sombras.exe`가 있는 게임 설치 폴더의 경로를 입력합니다.
4. 게임을 실행하고 **설정 → 게임 → 언어**에서 **한국어**를 선택합니다. 한국어 항목이 보이지 않으면 영어 항목을 선택하세요.

## 제거 및 복원

게임을 종료한 뒤 같은 `Patch.cmd`를 실행하고 `2`를 입력하세요. 설치에 사용한 게임 폴더를 지정하면 패치가 제거되고 원본 PAK가 복원됩니다.

설치 도구는 `Sombras/Content/Paks/Sombras-Windows.pak.sombras-ko.bak`에 원본 PAK를 보관합니다. 제거할 때 이 백업이 필요합니다. 게임 업데이트 전에는 패치를 제거하세요. [상세 설치·복원 안내](tools/release/안내문.txt)

## 프로젝트 자료

- [한글화 용어집](editable_files/glossary.csv)
- [빌드 방법 및 작업 기록](WORK.md)
