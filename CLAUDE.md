# 봉화군지역사회보장협의체 홈페이지 — 함께 고칠 때 지킬 것

이 저장소는 사무국 직원 두 사람이 각자의 Claude로 함께 고친다. 충돌을 막으려면 아래 순서를 꼭 지킨다.

## 1. 작업 폴더 — 저장소 사본은 PC마다 하나
공유폴더(Z: 등 네트워크 드라이브)의 `community-council` 폴더는 **자동 반영 프로그램이 돌고 있는 PC 전용**이다.

- 먼저 `C:\Users\user\.council-sns\homepage-sync` 폴더가 있는지 확인한다.
  - **있으면** 자동 반영이 도는 PC다 → 지금처럼 공유폴더의 `community-council`에서 작업해도 된다.
  - **없으면** 다른 PC다 → 공유폴더의 `community-council`에서는 git 작업·파일 수정을 하지 않는다. 대신 이 PC의 `C:\homepage` 사본에서 작업한다. 처음 한 번만:
    ```
    git clone https://github.com/anyeongran02-design/anyeongran02-design.github.io.git C:\homepage
    ```
- 사진·공문·엑셀 같은 **자료는 어느 PC에서든 공유폴더에서 그대로 읽어 쓴다.** 홈페이지에 넣을 파일만 자기 저장소 사본(`assets/…`)으로 복사해 넣는다.

## 2. 고치기 전·올리기 전
1. 고치기 전에 반드시 `git pull --rebase` 로 최신본을 받는다.
2. 한 가지 수정이 끝나면 바로 커밋하고 올린다(오래 쥐고 있지 않기).
   ```
   git add <고친 파일>
   git commit -m "무엇을 고쳤는지"
   git pull --rebase
   git push
   ```
3. `git push` 가 거절(rejected)되면 `git pull --rebase` 후 다시 `git push`. **`git push --force` 는 절대 쓰지 않는다.**
4. 충돌이 나면 상대방 수정을 지우지 말고 두 내용을 모두 살려 합친다. 판단이 어려우면 멈추고 사람에게 묻는다.

## 3. 손으로 고치지 않는 파일 (자동 생성)
- `schedule.json` — 공유폴더 월간계획 엑셀에서 10분마다 자동으로 만들어 올림
- `instagram.json`, `assets/insta/` — 인스타그램 게시 기록에서 10분마다 자동으로 만들어 올림
- 이 파일에서 충돌이 나면 내 쪽 수정은 버리고 원격(GitHub) 것을 그대로 받는다: `git checkout origin/main -- <파일>` 후 `git add <파일>`, `git rebase --continue`

## 4. 사이트 구조
- 한 파일짜리 사이트: `index.html` 의 `<script>` 안 `SITE`·`NOTICES`·`GALLERY`·`PROJECTS`·`TEAMS` 등 데이터만 고치면 대부분 해결된다.
- 공개 저장소이므로 위원 개인정보·동의 없는 얼굴 사진·회의록 원본은 올리지 않는다.
- 올린 뒤 1~2분 지나 https://bonghwacsc.or.kr 에서 확인한다(브라우저 캐시 때문에 새로고침 필요할 수 있음).
- 요청 범위 밖 디자인(주요 사업 카드, 색 등)은 바꾸지 않는다.

## 5. 함께 작업하기
- 큰 수정(메뉴 구조, 디자인)은 시작 전에 서로 알린다.
- 같은 시간에 `index.html` 의 같은 부분을 고치지 않도록 한다.
