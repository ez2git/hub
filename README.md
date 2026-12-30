# GROOVI DJ - The 1st Mixx

> 끊임없이 이어지는 무한 디제잉! HTML5 Canvas와 Web Audio API로 완성한 **싱글 파일** 아케이드 리듬 스크래치 게임

[![Play Now](https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-ez2git.github.io%2Fhub-00e5ff?style=for-the-badge)](https://ez2git.github.io/hub/)
![Version](https://img.shields.io/badge/version-v2.5.0-ff33cc?style=flat-square)
![Build](https://img.shields.io/badge/build-single%20HTML-ffe033?style=flat-square)
![Audio](https://img.shields.io/badge/audio-Web%20Audio%20API%20synth-39ff88?style=flat-square)

### ▶ 지금 바로 플레이 → **[https://ez2git.github.io/hub/](https://ez2git.github.io/hub/)**

<p align="center">
  <img src="screenshots/01_title.jpg" width="22%" alt="Title Screen" />
  <img src="screenshots/02_lobby.jpg" width="22%" alt="Lobby Screen" />
  <img src="screenshots/03_ingame_bga_spectrum.jpg" width="22%" alt="In-Game Spectrum BGA" />
  <img src="screenshots/04_ingame_bga_story.jpg" width="22%" alt="In-Game Story BGA" />
</p>

## 주요 특징

- **아케이드 턴테이블 & REMIX 스위치**: 모바일 터치 스크래치(`MOBILE PLAY`)와 PC 노클릭 마우스 스크래치(`PC PLAY`) 완벽 지원
- **리얼 턴테이블 패드 엔진 v0.5**: 가속 곡선·4px 반동·태블릿 좌표 보정·입력 복구까지 손맛에 직결되는 스크래치 물리를 직접 구현
- **미스터리 `?` 게이지 & 아이템 10종**: `REMIX` 적중으로 게이지를 채우면 **버프 6종·디버프 4종**이 무작위로 발동
- **인게임 BGM 10곡**: 모든 곡이 정확한 짝수 마디 끝 + 0.85초 백스핀 내장 (타이틀·로비 전용 BGM 별도)
- **BGA 15종 + 스토리 컷씬 2종**: 15종 실시간 비주얼라이저와 4컷 DJ 스토리·6컷 클럽 스토리 MV가 30% 확률로 등장
- **원본 Web Audio API 실시간 신스 키음 엔진**: 지연 없는 폴리포닉 합성 사운드 (`COOL` / `GOOD` / `MISS` / `REMIX!`)
- **독립 오디오 제어**: 인게임 `SFX ON/OFF` 버튼으로 BGM은 유지한 채 키음/효과음만 토글, 상단 `BGM ON/OFF` 버튼으로 BGM 따로 제어
- **로컬 랭킹 & 등급 시스템**: S~D 등급 결과 카드, `DJ RECORDS` Top 10 자동 저장 (`localStorage`)

## v2.5.0 하이라이트 — `item overhaul + debuffs + mystery box + cutin marquee` (+ PC PLAY 개편)

### PC PLAY 개편

- **노클릭 마우스 스크래치**: PC PLAY 중에는 마우스를 위·아래로 움직이기만 해도 스크래치가 동작합니다(클릭 불필요).
- **마우스 좌클릭 `REMIX!`**: PC PLAY 중에는 게임 화면 아무 곳이나 **마우스 왼쪽 클릭**해도 `REMIX!`가 즉시 판정됩니다(판정 보정 없음 — 빗나가면 그대로 `MISS`).
- **컨트롤 패널 자동 반전**: PC PLAY 진입 시 `REVERSE CONTROL PANEL`이 자동으로 켜져 스크래치가 오른쪽, `REMIX`가 왼쪽에 배치됩니다.
- **`ESC` / `P` 일시정지**: 플레이 중 `ESC` 또는 `P`로 일시정지, 일시정지 중 다시 누르면 재개합니다. 종료 확인 중에는 `ESC`/`P`가 확인창을 닫습니다.
- **컬러 튜토리얼**: PC·모바일 한글/영어 조작 안내가 키워드별 색상으로 하이라이트됩니다.

### 리얼 턴테이블 패드 엔진 v0.5

| 요소 | 동작 |
| --- | --- |
| **가속 곡선** | `120ms` 윈도우 안에서 같은 방향으로 `36px` 이상 흘리면 5단계 **ease-in(제곱) 곡선**으로 가속 — `1.00 → 1.02 → 1.07 → 1.16 → 1.29 → 1.45×` |
| **즉시 리셋** | 방향 전환, 윈도우 이탈, 손 뗌 순간 `1.0×`로 복귀 — 관성으로 미끄러지는 느낌 없음 |
| **4px 반동** | 중간 라인(2·3·4라인)에서 손을 떼면 마지막 스크래치 반대 방향으로 `4px` 반동(무입력 `65ms` 후 자동 발동, 1·5 벽 라인은 제외) |
| **태블릿 보정** | 터치 좌표를 논리 좌표(400×700)로 환산할 때 `gameScale`을 보정해 대화면에서도 스크래치 감도가 일정 |
| **입력 복구** | `touchcancel`·`blur`·`pagehide`·`visibilitychange`에서 입력 상태를 초기화하고, 백그라운드 복귀 시 오디오 컨텍스트를 자동 재개 |

### 아이템 시스템 (총 10종 · 버프 6 / 디버프 4)

조작판 위의 **미스터리 `?` 게이지**는 `REMIX` 노트를 맞힐 때마다 1칸씩 차오릅니다(첫 발동까지 5회, 이후 필요 횟수 +1씩 증가). 가득 차면 10종 중 하나가 **무작위**로 발동하며, 2.1초 컷인 마키가 아이템 이름·아이콘·효과를 콤보 영역 위로 흘려 보냅니다. 중첩되면 지속 시간이 합산되고, 남은 시간은 조작판 위에 세로로 정렬됩니다.

| 구분 | 아이템 | 효과 |
| --- | --- | --- |
| 🟢 버프 | `MISS GUARD +5` | 다음 MISS 5회 무효 (AUTO 판정) |
| 🟢 버프 | `AUTO PLAY` | 5초간 노트 자동 판정 |
| 🟢 버프 | `BIG NOTE x2` | 10초간 노트 크기 2배 · 점수 2배 |
| 🟢 버프 | `BIG CUE +50%` | 10초간 판정 큐·판정 폭 +50% |
| 🟢 버프 | `SPEED DOWN -5%` | 현재 BPM -5% (최소 60) |
| 🟢 버프 | `BABY SCRATCH` | 20초간 노트가 맨 위·맨 아래 라인에만 등장 |
| 🔴 디버프 | `SMALL NOTE x2` | 10초간 노트 크기 -50% · 점수 2배 |
| 🔴 디버프 | `SMALL CUE -30%` | 10초간 판정 큐·판정 폭 -30% |
| 🔴 디버프 | `SPEED UP +3%` | 현재 BPM +3% (최대 200) |
| 🔴 디버프 | `SUDDEN ATTACK` | 8초간 노트 진입 방향 구간의 30%(120px)를 방해판으로 가림 (`REVERSE PLAY`에서도 진입 방향 기준 유지) |

> 같은 계열의 상·하위 아이템(`BIG NOTE`↔`SMALL NOTE`, `BIG CUE`↔`SMALL CUE`)은 서로를 덮어씁니다.

### 인게임 BGM 10곡 — 짝수 마디 + 백스핀 내장

| # | 트랙 | BPM | 마디 | 길이 |
| --- | --- | --- | --- | --- |
| 1 | `CLUB RAVE` | 132 | 32 | 59.0s |
| 2 | `ELECTRO BOUNCE` | 126 | 32 | 61.8s |
| 3 | `EUPHORIC TRANCE` | 138 | 36 | 63.5s |
| 4 | `BASS HOUSE` | 124 | 32 | 62.8s |
| 5 | `HAPPY RAVE` | 142 | 36 | 61.7s |
| 6 | `FUTURE BASS` | 130 | 32 | 59.9s |
| 7 | `CYBER HARDSTYLE` | 150 | 36 | 58.5s |
| 8 | `STARLIGHT POP` | 128 | 32 | 60.8s |
| 9 | `NEON GROOVE` | 134 | 34 | 61.7s |
| 10 | `MIDNIGHT CLUB` | 140 | 36 | 62.5s |

- 모든 인게임 곡은 **정확한 짝수 마디(32·34·36마디) 끝**에 **0.85초 백스핀을 PCM으로 구워 넣어**, 곡이 끝나는 순간 끊김 없이 다음 곡으로 넘어갑니다.
- 10곡을 무한 릴레이하며 **직전 곡은 연속으로 나오지 않습니다.** 재생 실패 시 `0.9s` 폴링과 `error` 이벤트로 자동 스킵·복구합니다.
- 타이틀 `title_bgm.m4a`(120 BPM Electro) · 로비 `lobby_bgm.m4a`(108 BPM Groove) 별도 수록.
- 플레이 중에는 5초마다 BPM이 1씩 자연 상승(80 → 최대 200)하고, 노트 속도도 BPM에 연동됩니다.

### 비주얼라이저 & 스토리 BGA

15종의 실시간 비주얼라이저가 4.5초마다 랜덤 전환되고(직전 패턴 제외), **30% 확률**로 스토리 컷씬이 열립니다.

<details>
<summary><b>비주얼라이저 15종 목록 펼치기</b></summary>

- `0` Synthwave Sunset + 3D Perspective Neon Grid
- `1` Cyber Warp Hexagon Tunnel
- `2` Mega Festival Sweeping Laser Array
- `3` Mirror-Reflected Neon Skyline Equalizer
- `4` Sacred Geometry Rotating Club Mandala
- `5` Hyperspace Starfield Warp
- `6` Floating Rotating Neon Wireframe Diamonds
- `7` Twin Plasma DNA Helix Ribbons
- `8` Concert Crowd Silhouette + Overhead Spotlights
- `9` Digital Cyber Matrix Rain Columns
- `10` Expanding Chromatic Bass Shockwaves
- `11` Prismatic Aurora Light Curtains
- `13` Neon Prism Rings
- `14` Cyber Mirrored Audio Waveform Ribbons
- `15` Disco Mirrorball Spotlights & Sparkle Burst

</details>

- **4컷 DJ 스토리 MV** (`mv_story_1~4.jpg`, 14초) — 켄 번스 줌/팬 + 크로스페이드 + 비트 플래시
- **6컷 클럽 스토리 MV** (`mv_club_1~6.jpg`, 18초) — 신인 DJ의 클럽 입장부터 앙코르 피날레까지

## 조작 방법

| 모드 | 스크래치 (노트 입력) | REMIX 스위치 | 일시정지 |
| --- | --- | --- | --- |
| **MOBILE PLAY** | 좌측 턴테이블 터치·드래그 | 우측 `REMIX` 버튼 터치 | 우측 상단 `PAUSE` |
| **PC PLAY** | 마우스(터치패드) **위·아래 이동** — 클릭 없이 스크래치 | `Space` 또는 **마우스 좌클릭**(화면 아무 곳이나) | `ESC` / `P` (전체화면에서는 `P` 권장) |

- **PC PLAY**는 시작할 때 컨트롤 패널이 자동으로 반전됩니다(스크래치 오른쪽 / `REMIX` 왼쪽). `MOBILE PLAY`는 원래 배치(스크래치 왼쪽 / `REMIX` 오른쪽)를 유지합니다.
- PC PLAY에서는 마우스 버튼을 누르지 않고 움직이기만 해도 스크래치가 동작합니다. 상단 `PAUSE`·`SFX` 버튼 위를 지나갈 때는 큐가 튀지 않도록 이동량을 건너뜁니다.
- PC PLAY에서는 게임 화면 어디든 **마우스 왼쪽 클릭**으로 `REMIX!`를 입력합니다. 판정 윈도우 보정이나 드래그 필터 없이 즉시 판정하므로 헛클릭은 그대로 `MISS`가 됩니다. 상단 `PAUSE`·`SFX`·`BGM` 버튼 클릭은 예외입니다.
- 튜토리얼 화면은 PC·모바일 모두 한글/영어 조작 안내가 색상으로 하이라이트됩니다(`스크래치`, `REMIX`, `마우스 좌클릭`, `일시정지` 키워드).
- 설정 화면에서 `REVERSE PLAY DIRECTION`(노트 진행 방향 좌우 반전), `REVERSE CONTROL PANEL`(스크래치 ↔ REMIX 버튼 위치 교환)을 켜고 끌 수 있습니다. PC PLAY로 다시 들어오면 자동 반전이 다시 켜지고, 수동으로 끌 수도 있습니다.
- 인게임 좌측 상단 `SFX ON/OFF`: BGM은 유지한 채 키음·효과음만 토글합니다.

## 게임 규칙 요약

- **5레인 판정**: 화면 위에서 흘러내리는 노트가 판정선에 닿을 때 스크래치해 큐를 라인에 맞춥니다. 빨간 `REMIX` 노트는 `REMIX` 스위치로 받아냅니다.
- **판정**: `COOL` / `GOOD` / `REMIX!` / `MISS`. REMIX 노트 적중은 `COOL 300점` + 게이지 1칸 + HP 회복. 노트를 놓치면 `-46 HP`, 빈 REMIX 스위치는 `REMIX MISS`(`-400점`, `-90 HP`).
- **HP**: 최대 `1000`. 적중 시 소량 회복, `0`이 되면 `PLAY END` 후 결과 화면으로 넘어갑니다.
- **등급**: `S` 25,000점 이상 / `A` 16,000 / `B` 10,000 / `C` 5,000 / `D`. 최대 100건을 저장하고 `DJ RECORDS`에서 Top 10을 봅니다.
- **키음**: Web Audio API 실시간 합성 (`COOL` 6음 하모닉 사인 + 옥타브 트라이앵글, `GOOD` 6음 트라이앵글, `MISS` WaveShaper 디스토션 쏘투스 다운스위프, `REMIX!` 쏘투스 라이저 + 스퀘어 아르페지오).

## 제작 과정 — 무료 AI 릴레이, 0원으로 1인 프로토타입 완성

이 게임은 **예산 0원**으로 만들었습니다. 유료 툴도, 라이선스 음원도, 외부 라이브러리도 없습니다. 기획·연출 판단과 최종 검수는 12년 차 게임 기획자·PD가 직접 잡고, 구현과 검증은 네 AI를 순서대로 넘기며 진행했습니다.

**Gemini → GPT → Claude → Pickle**

각 AI의 결과를 다음 AI가 이어받는 릴레이 방식으로 아이디어, 구조 설계, 코드 구현, 실기 테스트 피드백 반영, 빌드·문서화까지 한 흐름으로 완주했습니다. 배경·스토리 이미지와 BGM도 모두 이 프로젝트를 위해 새로 제작했습니다.

"AI로 만들었다"보다 중요한 건 **12년 차 PD의 기준으로 끊임없이 깎아낸 디테일**입니다.

- 곡이 끝날 때 어중간한 마디에서 끊기던 문제를 잡아 **모든 곡을 정확한 짝수 마디 끝 + 0.85초 PCM 백스핀**으로 다시 구웠습니다.
- 손을 떼는 순간 큐가 미끄러지지 않도록 **ease-in 가속 곡선과 4px 반동**을 직접 설계했습니다.
- 버프·디버프 10종의 밸런스, 중첩 규칙, 일시정지 중에도 타이머가 어긋나지 않는 보정을 넣었습니다.
- iOS 인앱 웹뷰와 모바일 브라우저에서 다르게 동작하는 오디오 제약을 **Web Audio 실시간 신스 + 경량 백업 오디오** 하이브리드로 우회했습니다.

**솔직한 스코프**: 수제 채보와 오디오 타임라인 동기화가 없는 **무한 랜덤 패턴** 1인 프로토타입입니다. 대신 코어 루프의 손맛과 연출 완성도, 그리고 "적은 리소스로 끝까지 내보내는 마감력"을 보여 주는 포트폴리오 피스입니다.

## 저장소 구성

```text
index.html                 단일 HTML 파일 — 게임 전체 (코드 · 스타일 · 합성 키음 엔진)
title_bgm.m4a / lobby_bgm.m4a   타이틀 · 로비 BGM
ingame_bgm_1~10.m4a        인게임 BGM 10곡 (짝수 마디 + 백스핀 내장)
bg_title.jpg / bg_lobby.jpg / bg_ingame.jpg / turntable.png / logo_main.png    배경 · UI 아트
mv_story_1~4.jpg           4컷 DJ 스토리 MV
mv_club_1~6.jpg            6컷 클럽 스토리 MV
screenshots/               README용 실기 스크린샷 4장
```

## 실행 / GitHub Pages 배포

별도 빌드 도구 없이 정적 HTML 파일로 즉시 실행됩니다.

1. 이 저장소를 Fork 또는 Upload
2. `Settings` → `Pages` → `Branch: main` / `/ (root)` 선택 후 저장
3. 생성된 `https://<username>.github.io/<repo>/` 주소로 즉시 플레이 가능

> 이 저장소는 이미 **https://ez2git.github.io/hub/** 로 배포되어 있습니다.
> 로컬에서는 `index.html`을 브라우저로 열거나 `python3 -m http.server`로 실행하면 됩니다.

## 제작 정보

- **Title**: GROOVI DJ - The 1st Mixx
- **Version**: v2.5.0 (clean portfolio build)
- **Label**: Groovity ARTs
- **Tech Stack**: HTML5 Canvas 2D · Vanilla JavaScript · Web Audio API · HTML5 Audio
- **비고**: 이 저장소는 포트폴리오용 클린 빌드입니다. 앱(피클 미니앱) 버전에 들어간 인트로 컷인(`intro_cutin`) 전용 에셋은 포함하지 않았고, 순수 `GROOVITY ARTS GAMES` CI 시퀀스로 시작합니다.
