# GROOVI DJ - The 1st Mixx

> 끊임없이 이어지는 무한 디제잉! HTML5 Canvas와 Web Audio API로 제작한 아케이드 리듬 스크래치 게임

<p align="center">
  <img src="screenshots/01_title.jpg" width="22%" alt="Title Screen" />
  <img src="screenshots/02_lobby.jpg" width="22%" alt="Lobby Screen" />
  <img src="screenshots/03_ingame_bga_spectrum.jpg" width="22%" alt="In-Game Spectrum BGA" />
  <img src="screenshots/04_ingame_bga_story.jpg" width="22%" alt="In-Game Story BGA" />
</p>

## 주요 특징

- **아케이드 턴테이블 & REMIX 스위치**: 모바일 터치 스크래치 및 PC 키보드 조작 완벽 지원 (`MOBILE PLAY` / `PC PLAY`)
- **원본 Web Audio API 실시간 신스 키음 엔진**: 지연 없는 제로 레이턴시 폴리포닉 합성 사운드
  - `COOL` (6음 하모닉 사인 + 트라이앵글 옥타브)
  - `GOOD` (6음 트라이앵글)
  - `MISS` (WaveShaper 디스토션 쏘투스 다운스윕)
  - `REMIX!` (쏘투스 라이저 + 3음 스퀘어 아르페지오)
- **댄스 BGM 5종 랜덤 재생**: `CLUB RAVE 132`, `ELECTRO BOUNCE 126`, `EUPHORIC TRANCE 138`, `BASS HOUSE 124`, `HAPPY RAVE 142` (타이틀/로비 전용 BGM 별도 포함)
- **13종 풀 스테이지 BGA (뮤직비디오 연출)**: 12종 실시간 EDM 비주얼라이저 + 4컷 애니메이션 DJ 스토리 MV
- **독립 오디오 제어**: 인게임 `SFX ON/OFF` 버튼으로 BGM은 유지한 채 키음/효과음만 자유롭게 토글
- **로컬 랭킹 & 등급 시스템**: S~D 등급 결과 카드, `DJ RECORDS` Top 10 자동 저장 (`localStorage`)

## 조작 방법

| 모드 | 스크래치 (노트 입력) | REMIX 스위치 |
| --- | --- | --- |
| **MOBILE PLAY** | 좌측 턴테이블 터치·드래그 | 우측 `REMIX` 버튼 터치 |
| **PC PLAY** | `↑` / `↓` 방향키 또는 마우스 드래그 | `Space` |

## 실행 / GitHub Pages 배포

별도 빌드 도구 없이 정적 HTML 파일로 즉시 실행됩니다.

1. 이 저장소를 Fork 또는 Upload
2. `Settings` → `Pages` → `Branch: main` / `/ (root)` 선택 후 저장
3. 생성된 `https://<username>.github.io/<repo>/` 주소로 즉시 플레이 가능

## 제작 정보

- **Title**: GROOVI DJ - The 1st Mixx
- **Label**: Groovity ARTs
- **Tech Stack**: HTML5 Canvas 2D · Vanilla JavaScript · Web Audio API · HTML5 Audio
