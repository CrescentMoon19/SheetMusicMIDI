# SheetMusicMIDI

피아노 악보 PDF를 인식해서 MIDI 파일로 바꿔주는 Windows 프로그램입니다. 설치 후에는 인터넷 없이 동작합니다.

A Windows program that recognizes piano sheet music PDFs and converts them to MIDI files. Works offline after installation.

## 다운로드 / Download

[Releases](https://github.com/CrescentMoon19/SheetMusicMIDI/releases)에서 `SheetMusicMIDI_0.2.0_x64-setup.exe` (310 MB)를 받으세요. Python 등 별도 준비 없이 설치 파일만 실행하면 됩니다.

처음 실행할 때 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요. 개인이 만든 프로그램이라 코드 서명이 없어서 뜨는 경고입니다.

## 주요 기능 / Features

- 피아노 악보 PDF 인식 → MIDI 저장
- 도돌이표 펼치기: 체크하면 homr의 음표와 Audiveris의 반복·엔딩 구조를 함께 사용합니다 (인식 시간 약 2배). 인식이 끝난 뒤에 켜고 끄면 다시 인식을 눌러야 반영됩니다.
- BPM 설정, 목표 재생시간으로 BPM 역산
- 오른손/왼손 트랙 솔로·음소거, 조옮김
- 음 수 제한 편곡 (기본 36개, 12~88개, 추천 범위 + 기준점 슬라이더)
- 기존 MIDI 파일 BPM 수정, 트랙/채널 삭제
- 악보 미리보기 자동 스크롤
- UI 언어: 한국어 / English / 日本語 / 中文

## 주의 / Notes

- 스캔본·사진 악보보다 디지털 악보 PDF에서 인식이 훨씬 잘 됩니다.
- 인식 결과는 악보 상태에 따라 음이 빠지거나 틀릴 수 있습니다. 저장 전에 미리듣기로 확인하세요.
- Windows용입니다.

## 라이선스 고지 / License notices

이 프로그램은 homr, Audiveris, Poppler 등 오픈소스 구성 요소를 수정 없이 동봉합니다. 각 라이선스 전문은 설치 폴더의 `engines/licenses`에 들어 있으며, 앱 타이틀바의 ⓘ 버튼에서도 확인할 수 있습니다.

버그 제보는 [Issues](https://github.com/CrescentMoon19/SheetMusicMIDI/issues)에 남겨주세요.
