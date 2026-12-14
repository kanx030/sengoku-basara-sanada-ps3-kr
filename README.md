# 전국BASARA 사나다 유키무라전 — PS3 한글 패치 v1.1

<p align="center"><img src="images/title.jpg" width="560" alt="한글 타이틀 화면"></p>

2016년 캡콤이 만든 액션 게임 **戦国BASARA 真田幸村伝**(전국BASARA 사나다 유키무라전)의 PS3 일본판(BLJM-61332)을 우리말로 옮긴 비공식 팬 패치입니다.

사나다 유키무라의 어린 시절부터 오사카 여름 전투까지, 그의 생애를 장별로 따라가는 이야기입니다. 대사·메뉴·그림 글자·동영상·컷신 음성까지 한국어로 즐길 수 있게 하는 데 집중했습니다.

**[⬇ 패치 내려받기 (v1.1)](https://github.com/kanx030/sengoku-basara-sanada-ps3-kr/releases/tag/v1.1)** · 적용 방법은 [아래](#패치하는-법)를 보세요.

## v1.1 에서 바뀐 것
- 패처에서 **RPCS3용**(트로피까지 한글)과 **PS3 실기용**(트로피 원본, 실기 구동 확인됨)을 골라 만듭니다.
- 치트를 켜면 결정음, 끄면 취소음이 납니다. 사나다의 시련에서 재도전을 고른 상태에도 치트 안내가 보입니다.
- 전담 비화(갤러리) 글이 윗줄과 겹치던 것, 해설서 제목 띠·육환 챌린지 설명, 일시정지 메뉴 '게임 안내', 스태프롤·시련 모드 표시·결과 화면 등을 고쳤습니다.
- v1.0 한글판 ISO, 처음 올린 치트 없는 v1.1 ISO 를 패처에 넣으면 새 v1.1 로 업데이트합니다.

## 특징

### 💬 대사·메뉴 전부 한글화
- 이야기 대사, 전투 중 대화, 메뉴·설명·도감 글을 모두 옮겼습니다. 일본어가 남은 줄 0을 자동 점검으로 확인했습니다.
- 대사 글꼴은 Noto Sans KR 로 새로 만들었습니다.

| 장 시작 | 전투 중 대화 |
|---|---|
| <img src="images/chapter.jpg" width="320"> | <img src="images/dialog.jpg" width="320"> |

### 🖌 그림 글자 한글화
- 타이틀 로고, 메뉴 판, 형 장비·출진 준비·결과 화면, 전투 화면 표시 등 그림에 찍힌 글자를 다시 그렸습니다. 붓글씨 느낌을 살리려고 송명체를 썼습니다.
- PS3 메뉴(XMB)에 보이는 게임 아이콘·배경 로고도 한글입니다. 트로피는 RPCS3용에서 한글, 실기용은 원본 그대로.

| 생애 | 형 장비 |
|---|---|
| <img src="images/life.jpg" width="320"> | <img src="images/equip.jpg" width="320"> |
| **출진 준비** | **일시정지** |
| <img src="images/prep.jpg" width="320"> | <img src="images/pause.jpg" width="320"> |

### 🎬 컷신·동영상 자막
- 일본어 음성이 나오는 컷신 97개에 한글 자막을 넣고 말과 시간을 맞췄습니다.
- 장 제목 동영상 12개는 영상 속 글자를 한글로 바꿨습니다. 엔딩 제작진 자막도 한글입니다.

### 🎮 치트 메뉴 (RPCS3)
- 전투 중 START 로 상태 메뉴를 열고 **L1 을 누른 채** △ 체력 무한 / ○ 바사라 게이지 무한 / □ 무심 게이지 무한 / × 돈 무한 / R2 한 방. 켜진 치트는 메뉴 안내에 노란색으로 표시되고, 켤 때 결정음·끌 때 취소음이 납니다.
- RPCS3 게임 패치로 들어 있습니다(패처가 넣어 줌, 아래 참고). 실기에서는 안내 글만 보이고 동작하지 않습니다.

<p align="center"><img src="images/battle.jpg" width="420" alt="전투 화면"></p>

## 표기 기준
- 사람 이름은 일본어 발음(사나다 유키무라, 다케다 신겐, 사루토비 사스케, 도쿠가와 이에야스 등), 땅·전투 이름은 한자음 또는 일본 지명 발음(다케다 괴멸 텐모쿠산 전투, 오사카 여름 전투).
- 돈 단위 文 은 '문'(문전), 型 은 '형', 장 번호 第N戦 은 '제N전'.

## 원본 정보
| 파일 이름 (Redump) | 크기 | CRC32 |
|---|---|---|
| `Sengoku Basara - Sanada Yukimura-den (Japan).iso` (BLJM-61332) | 6,043,860,992 바이트 | `90647DF4` |

이 ISO 는 암호화되어 있으므로, 디스크 키(.key)로 풀어 만든 **게임 폴더**(`PS3_DISC.SFB` + `PS3_GAME`, 파일 4,937개)를 씁니다. 패처가 이 폴더를 정해진 방식으로 ISO 로 묶고, 아래 값과 같은지 확인한 뒤 패치합니다.

| 패처가 묶은 원본 ISO | 크기 | CRC32 | SHA-256 |
|---|---|---|---|
| 패치 대상 | 5,763,037,184 바이트 | `CD57EF7E` | `FB02665217B744FB2448E9653171AFC3F5956043ED140461EC42FF94911A66BE` |
| v1.0 한글판 | 5,718,462,464 바이트 | `4CB5F60A` | `58B69DCA91D7C66951134EAA98B1D1EA2D997DF15984AFB1187A528D1EFA73A3` |
| **v1.1 한글판** | 5,718,378,496 바이트 | `7C9C5F7B` | `5B87D46FB797DA814921F526885CAA5A2F1A32D05D5A45B5E04D8111C8F05E63` |

## 패치하는 법

### 방법 1: 한글 패처 (권장)
<p align="center"><img src="images/patcher.png" width="420" alt="한글 패처"></p>

1. 릴리스에서 `Sanada_Yukimura-Den_KR_Patcher_v1.1.zip` 을 내려받아 압축을 풉니다.
2. `사나다_한글패처.exe` 를 실행하고 ① 게임 폴더(PS3_GAME 이 들어 있는 폴더, 또는 그 위 폴더)를 고릅니다. v1.0 한글판 ISO 를 고르면 v1.1 로 업데이트합니다.
3. ② 저장할 곳과 이름을 정합니다. 저장할 드라이브에 약 12GB 빈 공간이 필요합니다(끝나면 한글판 ISO 약 5.3GB 만 남음).
4. ③ 에서 RPCS3 또는 PS3 실기를 고릅니다. RPCS3 면 ④ 'RPCS3 에 한글 패치 설정도 넣기'를 켜고 rpcs3.exe 가 있는 폴더를 고릅니다.
5. '패치 시작'을 누르면 ISO 묶기 → v1.0 패치 → v1.1 패치 → 결과 확인까지 자동으로 진행됩니다(몇 분).

### 방법 2: xdelta 로 직접
1. 릴리스의 `Sanada_KR_Patcher_v1.1_source.zip` 에 든 `make_iso.py`(파이썬 3)로 게임 폴더를 ISO 로 묶습니다. **`--fixed` 를 꼭 붙여야** 위 표의 패치 대상 값과 같아집니다.
   `python make_iso.py "게임 폴더" original.iso --fixed`
2. `original.iso` 의 CRC32·SHA-256 이 위 표와 같은지 확인합니다.
3. xdelta 로 `Sanada_Yukimura-Den_KR_v1.0.xdelta` 를 적용해 v1.0 을 만든 뒤, 이어서 `Sanada_Yukimura-Den_KR_v1.0_to_v1.1.xdelta` 를 적용합니다(v1.0 한글판이 있으면 두 번째만, 처음 올린 치트 없는 v1.1 이 있으면 `Sanada_Yukimura-Den_KR_v1.1-nocheat_to_v1.1.xdelta` 하나만). 파일이 커서 xdelta3 명령줄을 권합니다.
   - **받는 곳**
     - xdelta UI (윈도우, 창으로 쓰는 프로그램): https://www.romhacking.net/utilities/598/
     - xdelta3 (명령줄, 공식 배포): https://github.com/jmacd/xdelta/releases (윈도우는 `xdelta3-…-windows-x86_64.zip`)
   - **xdelta UI**: 'Apply Patch' 탭 → Patch 에 xdelta 파일, Source File 에 `original.iso`, Output File 에 결과 이름 → 'Patch'
   - **xdelta3**:
     `xdelta3 -d -B 2147483648 -s original.iso Sanada_Yukimura-Den_KR_v1.0.xdelta korean_v1.0.iso`
     `xdelta3 -d -B 2147483648 -s korean_v1.0.iso Sanada_Yukimura-Den_KR_v1.0_to_v1.1.xdelta korean_v1.1.iso`
4. RPCS3 설정은 아래를 직접 맞춥니다.

## PS3 실기
- 커스텀 펌웨어(CFW) 또는 HEN 이 필요합니다. ISO 를 `/dev_hdd0/PS3ISO/` 등에 넣고 webMAN MOD 또는 multiMAN 으로 마운트해 실행합니다.
- ISO 가 4GB 를 넘으므로 FAT32 USB 에는 못 넣습니다. 내장 하드에 FTP 로 넣거나 exFAT/NTFS 를 쓰세요.

## RPCS3 설정 (꼭 확인)
- 게임별 설정 → CPU → **SPU Decoder: Recompiler (ASMJIT)** (LLVM 이면 튕길 수 있음)
- 게임별 설정 → GPU → **Write Color Buffers: 끔** (켜면 컷신 들어갈 때 튕김)
- 게임 패치: 릴리스의 `BLJM61332_KR_patch.yml` 을 가져와(관리 → 게임 패치 → 패치 가져오기) 세 가지를 켭니다.
  - `Cheat menu (KR patch)` — 치트 메뉴
  - `Korean system messages (KR patch)` — 트로피 설치·세이브·캐시 등 시스템 메시지 한글
  - `Heap lock fix (always lock game heaps)` — 컷신을 불러올 때 멈추는 것을 막음(원작 일본판에도 있는 멈춤)

## 확인한 환경과 알려진 점
- RPCS3 0.0.44-20699 (윈도우)에서 확인했습니다. PS3 실기용(트로피 원본)은 사용자 실기 구동 확인을 받았습니다.
- 시스템 메시지 한글은 RPCS3 게임 패치라서 실기에서는 일본어로 나옵니다.
- 치트 메뉴는 RPCS3 게임 패치라서 실기에서는 동작하지 않습니다.
- 이 패치는 2016년 판 실행 파일(EBOOT)을 기준으로 만들어, 결과 ISO 에는 그 실행 파일이 들어갑니다.

## 저작권·출처
- 원작 © CAPCOM. 이 패치는 비영리 팬 번역이며, 원작 게임 자료는 들어 있지 않은 차분 패치입니다.
- 글꼴: Noto Sans KR·Noto Serif KR, 송명(SongMyung) — 모두 SIL Open Font License 1.1.
- 한글 패처: GPL-2.0-or-later. 들어 있는 xdelta 3.1.0 은 GPL-2.0 (소스: https://github.com/jmacd/xdelta).
