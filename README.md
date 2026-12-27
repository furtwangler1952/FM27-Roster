# FM27 로스터 모음

[최신 배포본 받기](https://github.com/furtwangler1952/FM27-Roster/releases/latest/download/FM27-Rosters.zip) · [버전별 다운로드](https://github.com/furtwangler1952/FM27-Roster/releases)

압축을 풀고 원하는 파일만 골라 사용하세요. **폴더 전체를 한꺼번에 설치하면 대회와 유럽 이동 규칙이 중복됩니다.** 기존 세이브에는 적용되지 않습니다.

## 로스터 선택

| 콘텐츠 | 사용 방법 |
|---|---|
| [한국 7부 확장](https://www.fmkorea.com/10697084672) | XXX_한국7부확장.fmf 사용 |
| [북한 1~4부 확장 v11](https://www.fmkorea.com/10697096103) | X_북한리그 v11.fmf 사용. 원작 trevanbaxter · proseuche |
| 유럽 이동 v5 | 한국·일본·북한 중 이동할 국가가 모두 적힌 파일 **한 개만** 선택. 아시아에 남길 경우 생략 |
| OPSEC | 국제친선컵은 국가대표, 국제단결컵은 클럽 대회. 각각 선택 가능 |
| [한일 클럽대항전](https://www.fmkorea.com/10693051229) | 한일 슈퍼.fmf 하나에 슈퍼컵과 마이너컵 포함. 동북아 대회까지 사용하면 일정 증가 가능 |
| [세계 국제대회 v1](https://www.fmkorea.com/10696984925) | 연동판과 개별판 중 한 방식만 사용 |

연동판은 동북아 챌린지컵 → 슈퍼컵, 월드 라이징컵 → 오픈컵 → 챔피언스 트로피로 직전 우승팀이 우선 선발됩니다. 개별판은 원하는 대회만 선택하세요. 네이션스컵과 유스컵은 양쪽 공통입니다. 기존 쥘 리메 컵 및 월드 챌린저스·유망주 챔스·챔프컵 묶음은 해제하세요.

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
