# 봉화군지역사회보장협의체 홈페이지 — Claude 작업 안내

https://bonghwacsc.or.kr 의 원본 저장소다(GitHub Pages, `main` 브랜치에 올리면 1~2분 뒤 사이트에 반영).
사무국 직원 두 사람이 각자의 PC·각자의 Claude로 함께 고친다. **아래 1·2를 지키면 충돌이 나지 않는다.**

## 1. 작업 폴더 — 저장소 사본은 PC마다 하나
공유폴더(Z: 등 네트워크 드라이브)의 `community-council` 폴더는 **자동 반영 프로그램이 돌고 있는 PC 전용**이다.

- 먼저 `C:\Users\user\.council-sns\homepage-sync` 폴더가 있는지 확인한다.
  - **있으면** 자동 반영이 도는 PC다 → 공유폴더의 `community-council`에서 작업한다.
  - **없으면** 다른 PC다 → 공유폴더의 `community-council`에서는 git 작업·파일 수정을 하지 않는다(다른 PC에서 쓰면 "dubious ownership" 오류와 충돌이 난다). 대신 이 PC의 `C:\homepage` 사본에서 작업한다.
- 사진·공문·엑셀 같은 **자료는 어느 PC에서든 공유폴더에서 그대로 읽어 쓴다.** 홈페이지에 넣을 파일만 자기 저장소 사본(`assets/…`)으로 복사해 넣는다.

### 다른 PC 처음 설정 (`C:\homepage`가 없을 때 한 번만)
PowerShell 5.1이면 `&&`를 쓰지 말고 한 줄씩 실행한다.
```
git clone https://github.com/anyeongran02-design/anyeongran02-design.github.io.git C:\homepage
git -C C:\homepage config user.name "jhj483952-collab"
git -C C:\homepage config user.email "351762057+jhj483952-collab@users.noreply.github.com"
```
- 첫 `git push` 때 GitHub 로그인 창(브라우저)이 뜨면 **사람이 직접** `jhj483952-collab` 계정으로 로그인한다(Claude가 비밀번호를 넣지 않는다). 다른 GitHub 계정으로 로그인하면 403 권한 오류가 난다 → 윈도 「자격 증명 관리자」에서 `git:https://github.com` 항목을 지우고 다시 push.
- `gh` 명령이 있으면 `gh auth status`로 로그인 계정을 확인할 수 있다.

## 2. 고치는 순서 (매번)
1. 고치기 전에 `git pull --rebase` 로 최신본을 받는다.
2. 고친다(아래 3 참고).
3. 한 가지 수정이 끝나면 바로 올린다(오래 쥐고 있지 않기):
   ```
   git add <고친 파일>
   git commit -m "무엇을 고쳤는지 한글로"
   git pull --rebase
   git push
   ```
4. `git push`가 거절(rejected)되면 `git pull --rebase` 후 다시 `git push`. **`git push --force`는 절대 쓰지 않는다.**
5. 충돌이 나면 상대방 수정을 지우지 말고 두 내용을 모두 살려 합친다. 판단이 어려우면 멈추고 사람에게 묻는다.
6. 올린 뒤 1~2분 지나 https://bonghwacsc.or.kr 에서 바뀐 화면을 확인한다(캐시 때문에 새로고침 필요할 수 있음).

### 손으로 고치지 않는 파일 (자동 생성)
- `schedule.json` — 공유폴더 `홈페이지_월간계획\월간계획.xlsx`에서 10분마다 자동으로 만들어 올림. **일정은 엑셀에 적는다.**
- `instagram.json`, `assets/insta/` — 인스타그램 게시 기록(공유폴더 `인스타그램\2_올린것`)에서 10분마다 자동으로 만들어 올림.
- 이 파일에서 충돌이 나면 내 쪽 수정은 버리고 원격 것을 받는다: `git checkout origin/main -- <파일>` → `git add <파일>` → `git rebase --continue`

## 3. 어디를 고치나 — 사이트 지도
`index.html` 한 파일짜리 사이트다. 대부분은 `<script>` 안의 데이터 배열만 고치면 화면이 알아서 바뀐다(디자인·함수는 건드리지 않는다).

| 바꿀 것 | `index.html`에서 찾을 이름 | 메모 |
|---|---|---|
| 협의체 기본 정보(주소·전화·위원장·숫자·직원) | `const SITE = {` | `SITE.office` 사무국 직원 |
| 공지사항·소식 | `const NOTICES = [` | 맨 위에 새 글, `id`는 가장 큰 번호+1, `cat`은 공지/소식/회의, 본문 줄바꿈은 `\n` |
| 첫 화면 큰 사진 | `const HERO = [` | 사진은 `assets/photos/` |
| 예전 활동 사진(인스타 이전) | `const GALLERY = [` | 지금 갤러리는 인스타 자동 반영 |
| 함께모아 행복금고 연도별 | `const HAPPYFUND = [` | 해마다 맨 위에 새 해 추가 |
| 주요 사업 카드 | `const PROJECTS = [` | 카드 모양·아이콘은 바꾸지 않는다 |
| 실무분과 소개·인원 | `const TEAMS = [` | |
| 회의자료 목록 | `const MINUTES = [` | `body`: rep 대표·work 실무·team 분과·ops 운영·town 읍면 |
| 유튜브 영상 | `const VIDEOS = [` | 맨 위 영상이 첫 화면에 크게 |
| 기수별 계획서 | `const PLAN_DOCS = [` | |
| 메뉴 | `const MENU = [` | 메뉴 구조 변경은 두 사람이 먼저 합의 |

- 사진을 넣을 때는 긴 쪽 1280px 정도로 줄이고, 위치정보(EXIF)를 지운다.
- 다른 파일: `invite/index.html`(성과공유회 초대장), `monitoring.html`(모니터링 대시보드), `firestore.rules`(게시판 보안 규칙 — 고치면 Firebase 콘솔에도 같이 게시해야 함), `sitemap.xml`.

## 4. 지킬 것
- 공개 저장소다. 위원 개인 연락처·대상자 정보·동의 없는 얼굴 사진·회의록 원본은 올리지 않는다. 아이 얼굴은 모자이크.
- 요청 범위 밖 디자인(색, 주요 사업 카드, 배너 그림 등)은 바꾸지 않는다.
- 큰 수정(메뉴 구조·디자인)은 시작 전에 서로 알린다. 같은 시간에 `index.html`의 같은 부분을 고치지 않는다.
- 지울 때·되돌릴 때는 사람에게 먼저 확인한다.
