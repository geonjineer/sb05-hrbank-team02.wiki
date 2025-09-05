
<img width="1671" height="930" alt="image" src="https://github.com/user-attachments/assets/7da4ae96-3794-4f82-bfef-91cb23183c47" />

# github flow 
---

## GitHub Flow의 핵심 개념

1. **main 브랜치가 항상 배포 가능한 상태**

   * `main`은 항상 안정적이고, 바로 프로덕션(운영 서버)에 배포할 수 있어야 합니다.

2. **새로운 기능이나 수정은 브랜치로 시작**

   * 기능을 추가하거나 버그를 고칠 때는 `main`에서 분기해서 새 브랜치를 만듭니다.
   * 보통 `feature/기능이름` 또는 `fix/이슈번호` 같은 네이밍을 사용합니다.

3. **작업은 커밋과 푸시로 기록**

   * 브랜치에서 개발하면서 자주 커밋하고 GitHub에 푸시합니다.

4. **Pull Request (PR)로 코드 리뷰**

   * 기능이 완료되어 push할시 `main`에 merge전 PR을 열어서 규섭님이 코드리뷰후 merge 승인

5. **Merge 후 배포**

   * 리뷰를 통과하면 `main`에 머지합니다.

---

## 📌 GitHub Flow 작업 흐름

1. `git checkout -b feature/login` → 새 브랜치 생성
2. 로그인 기능 개발, 커밋/푸시
3. GitHub에서 `Pull Request` 생성
4. 코드 리뷰 + 자동 테스트 확인
5. `main`에 머지
6. 배포

---

github branch protection rule 적용
1. merge 전 pull request를 필수로 작성하도록 할 예정입니다.
2. pull request이후 규섭님의 승인 없이 merge가 되는것을 방지할 예정입니다.
3. merge가 완료되면 해당 브랜치가 자동으로 삭제되도록 할 예정입니다. (commit 기록은 남습니다.)
4. 위 rule들은 경고를 해줄뿐 강제가 아니나 첫 프로젝트다 보니 실수할수가 있어서 강제 적용 하도록 활성화 할 예정입니다.


branch naming 원칙
1. 모든 작업은 main branch로 부터 새로운 브랜치를 만드는것부터 시작합니다.
2. 브랜치 이름은 feat or fix 만 사용합니다. ex) feat/add-user-profile or fix/login-issue (Github 이름 규칙은 소문자와 -를 사용합니다.)

