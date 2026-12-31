# FM27 로스터 모음

**[뉴비 딸깍 로스터 4.5 설치기](https://github.com/furtwangler1952/FM27-Roster/releases/download/manager-v4.5/FM27_Roster_Manager_v4.5.zip)** · [설치기 사용 안내](https://github.com/furtwangler1952/FM27-Roster/releases/tag/manager-v4.5)

게임을 종료한 뒤 설치기에서 원하는 항목을 고르고 새 게임에 적용하세요. 전체 로스터 ZIP에는 서로 배타적인 버전이 함께 들어 있습니다.

## 한국 로고 보조 매칭 (v4.5)

기존 4.4 사용자도 한국 로고 메뉴에서 세이브 파일을 다시 선택하고 자동 설치하세요. 원본 로스터 및 로고팩은 [mediocre](https://www.fmkorea.com/10687591649) 제작입니다. [김천시민 이름 보정 파일과 설치 안내](https://github.com/furtwangler1952/FM27-Roster/releases/tag/manager-v4.5)

## 로스터 선택

| 콘텐츠 | 사용 방법 |
|---|---|
| [한국 7부 확장](https://www.fmkorea.com/10697084672) | XXX_한국7부확장.fmf r2 사용 · [한국 로고 설치와 원작자 안내](KOREA.md) |
| [북한 1~4부 확장 v11](https://www.fmkorea.com/10697096103) | X_북한리그 v11.fmf 사용. 원작 trevanbaxter · proseuche |
| 유럽 이동 v5 | 한국·일본·북한 중 이동할 국가가 모두 적힌 파일 **한 개만** 선택. 아시아에 남길 경우 생략 |
| OPSEC | 북한 로스터용 별도 선택. 국제단결컵은 국가대표 16팀, 국제우호컵(구 국제친선컵)은 클럽 32팀입니다. 합본 또는 개별판을 선택하세요. |
| [한일 클럽대항전](https://www.fmkorea.com/10693051229) | 한일 슈퍼.fmf 하나에 슈퍼컵과 마이너컵 포함. 동북아 대회까지 사용하면 일정 증가 가능 |
| 세계 국제대회 V2 | 연동판 또는 선택 설치판 중 한 방식을 선택하세요. OPSEC는 별도입니다. |

### 세계 국제대회 V2

- 연동판은 지역 29개와 세계 클럽 3개 대회를 한 파일로 연결합니다. 월드 네이션스컵과 월드 아카데미컵은 공통 선택입니다.
- 선택 설치판은 지역대회 묶음과 월드 오픈컵, 월드 챌린저스컵, 월드 챔피언스컵을 독립적으로 제공합니다.
- 직전 우승팀을 우선 선발하며, 대회별로 총 162개 수상을 설정했습니다. 북미·중미·카리브·오세아니아는 기존 대회를 참조합니다.
- 기존 V1 동북아·세계대회, 쥘 리메 컵과 구 챌린저스·유망주 챔스·챔프컵 묶음은 해제하세요.
- 기본 DB와 유럽 이동 7개 조합의 파일 충돌을 검사했습니다. 게임 내 일정 진행, 실제 시상, OPSEC 두 유형 동시 개최 및 다음 시즌 출전권은 미검증입니다.

## 설치

1. 게임을 종료하고 교체할 구버전은 별도 폴더에 백업하세요.
2. 선택한 FMF를 문서 → Sports Interactive → Football Manager 27 → editor data에 넣으세요.
3. 북한 제휴처 DDT를 원하면 게임 설치 폴더 → shared → data → database → db → 2700 → 2700_fm에 아래 파일 중 하나만 넣으세요.
4. 새 게임을 시작할 때 설치한 FMF를 선택하세요.

| DDT | 일반 | Pangaea 사용 시 추가판 |
|---|---|---|
| 전체 | All 263곳 | All_Pangaea 245곳 |
| 소규모 | Small 124곳 | Small_Pangaea 119곳 |

추가판은 Pangaea 2026.11.11 기준입니다. Pangaea 원본은 유지하세요. DDT는 기존 선수 보존용이며 빈 구단에 선수를 생성하거나 소속 리그를 활성화하지 않습니다.

## 검증 범위

FMF 내부 구조와 변경 건수, 대회 식별자, 파일 무결성을 검사했습니다. 북한 확장 v11의 영입 선호 51건과 유럽 이동 v5 일곱 조합을 비교했습니다. 영입하는 국가와 대상 국가가 모두 같은 항목이나 중복된 변경 ID는 없었습니다. [검사 내역](audit.md)에서 확인할 수 있습니다. 게임 내 장기 진행은 별도 검증이 필요합니다.

## 배포 정보

[최신 목록](https://github.com/furtwangler1952/FM27-Roster/releases/latest/download/catalog.json) · [SHA-256](https://github.com/furtwangler1952/FM27-Roster/releases/latest/download/SHA256SUMS.txt)

목록의 r1은 원본에 버전 표기가 없는 파일의 첫 배포 번호입니다. 개별 영문 파일을 받은 경우 목록의 file 항목이 원래 설치 파일명입니다.
