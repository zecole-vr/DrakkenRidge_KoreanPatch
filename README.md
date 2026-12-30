# DrakkenRidge 한국어 패치

DrakkenRidge(드라켄 릿지, Meta Quest 단독판)의 비공식 한국어 패치입니다.

- 메뉴, 설정, 자막, 퀘스트, 도움말, 제작 안내를 한글로 보여 줍니다.
- 지도, 레시피 포스터, 안내판 그림의 글자도 한글로 바꿨습니다.
- 레트로 판타지 분위기에 맞춰 도트 글꼴 Neo둥근모 Pro를 씁니다.

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 최신 버전 | **0.1.0** |
| 지원 게임 | Meta Quest 단독판 9.9 (빌드 96) |
| 지원 기기 | Quest 3 (실기 확인) · Quest 3S (설치 가능, 실기 미확인) |
| 설치 도구 | [ZECOLE VR 런처](https://github.com/zecole-vr/zecole-launcher) 1.1.10 이상 (Windows 10/11 64비트, WebView2, .NET Framework 4.8) |
| 필요 여유 공간 | PC 약 4 GiB / Quest 약 2 GiB |
| 제작 | 제콜 (ZECOLE) · [YouTube](https://www.youtube.com/@zecole) |

- 게임 앱(APK)은 바꾸지 않습니다. 게임을 지우거나 다시 설치할 필요가 없습니다.
- 다른 게임 버전에서는 설치되지 않습니다.

## 설치

**[ZECOLE_Launcher.exe 받기](https://github.com/zecole-vr/zecole-launcher/releases/latest/download/ZECOLE_Launcher.exe)** · 설치 없이 바로 실행 · 설치·업데이트·원본 복구를 모두 런처에서 합니다.

1. 게임을 9.9 버전으로 업데이트하고 완전히 종료합니다.
2. Quest의 개발자 모드를 켜고 USB로 PC와 연결합니다. 헤드셋에서 USB 디버깅을 허용합니다.
3. 런처를 실행하고 왼쪽 목록에서 **DrakkenRidge**를 고릅니다.
4. **한글패치 설치**를 누르고 완료 안내가 나올 때까지 기다립니다.

### 알아 둘 점

- 한글패치 데이터는 약 12MB입니다.
- 처음 설치할 때 게임 원본(약 1.2 GiB)을 PC에 백업하느라 몇 분 걸립니다.
- 한글패치 전에 받은 퀘스트는 최근 퀘스트 목록에 영어 제목으로 남을 수 있습니다.
- 새 한글패치 버전이 나오면 런처가 **업데이트 있음**으로 알려 주며, 같은 화면에서 설치하면 됩니다.
- 게임이 업데이트되면 그 버전용 한글패치가 나올 때까지 기다려 주세요.

## v0.1.0 변경 내용

- 첫 공개 버전입니다.

## 제거·복구

1. 게임을 종료합니다.
2. 런처의 DrakkenRidge 화면에서 **원본 복구**를 누릅니다.

### 복구되는 범위

- 바꾼 게임 데이터 파일이 원본으로 돌아갑니다.
- 세이브는 바꾸지 않습니다. 설치하기 전에 PC에 한 번 더 백업합니다.

### 백업과 기록

- 백업·설치 기록: `%LOCALAPPDATA%\ZECOLE\DrakkenRidge\Quest\`

## 번역 범위와 제한

### 번역한 것

- 메뉴, 설정, 조작법 안내, 도움말
- 퀘스트 제목과 내용, 대화 자막, 이름표
- 제작 안내, 레시피 포스터, 지도, 사망 안내 책 등 그림 속 글자

### 영어로 남는 것·제한

- 음성은 바꾸지 않습니다.
- 게임 앱 안에 들어 있는 문구 일부(플레이 시간, 기본 로딩 안내 등)는 영어로 나올 수 있습니다.
- 제작진 이름과 회사 이름은 원문 그대로 둡니다.
- 모든 지역과 퀘스트를 끝까지 확인하지는 못했습니다. 이상한 곳은 아래 링크로 알려 주세요.

## 출처와 문의

- 번역과 패치 제작: 제콜
- [버그 제보 / 수정 요청](https://github.com/zecole-vr/DrakkenRidge_KoreanPatch/issues/new/choose)
- 글꼴: [Neo둥근모 Pro](https://github.com/neodgm/neodgm-pro-webfont) 1.020 · Copyright (c) 2022, Eunbin Jeong (Dalgona.) · [SIL Open Font License 1.1](licenses/NeoDunggeunmo-Pro-OFL.txt)

### 권리 안내

- 게임과 게임 자산의 권리는 Garage Collective 등 각 권리자에게 있습니다.
- 배포 파일에는 원본 게임 파일이 통째로 들어 있지 않습니다. 바뀐 데이터만 담겨 있고, 사용자가 가진 게임 파일로 한글판을 만듭니다.
- 이 프로젝트는 공식 게임 배포물이 아닙니다.
