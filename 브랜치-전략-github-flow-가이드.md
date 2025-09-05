![alt](https://github.com/user-attachments/assets/816b93d3-cd02-4d65-868e-2fb320cf2c93)
---

# GitHub Flow

## GitHub Flow의 핵심 개념

1. **main 브랜치가 항상 배포 가능한 상태**

   * `main`은 항상 안정적이고, 바로 프로덕션(운영 서버)에 배포할 수 있어야 합니다.

2. **새로운 기능이나 수정은 브랜치로 시작**

   * 기능을 추가하거나 버그를 고칠 때는 `main`에서 분기해서 새 브랜치를 만듭니다.
   * 보통 `feature/기능이름` 또는 `fix/이슈번호` 같은 네이밍을 사용합니다.

3. **작업은 커밋과 푸시로 기록**

   * 브랜치에서 개발하면서 자주 커밋하고 GitHub에 푸시합니다.

4. **Pull Request (PR)로 코드 리뷰**

   * 기능이 완료되면 `main`에 병합하기 전 **PR**을 열고,
   * 규섭님의 코드 리뷰 후 승인을 받아야 머지할 수 있습니다.

5. **Merge 후 배포**

   * 리뷰를 통과하면 `main`에 머지 후 배포합니다.

---

## GitHub Flow 작업 흐름

1. 새 브랜치 생성

   ```bash
   git checkout -b feature/login
   ```
2. 로그인 기능 개발 → 커밋 & 푸시
3. GitHub에서 **Pull Request(PR)** 생성
4. 코드 리뷰 + 자동 테스트 확인
5. `main`에 머지
6. 배포

---

## Branch Protection Rule 적용

1. **Merge 전 Pull Request 필수**
   → 직접 main에 푸시하지 못하도록 제한
2. **승인 없는 Merge 방지**
   → 규섭님의 승인 없이는 머지 불가
3. **Merge 후 브랜치 자동 삭제**
   → 불필요한 브랜치 정리 (커밋 기록은 남음)
4. 위 규칙들은 **경고가 아니라 강제**로 활성화할 예정
   → 실수를 방지하기 위함

---

## Branch Naming 원칙

1. 모든 작업은 **main 브랜치에서 분기**
2. 브랜치 이름은 **`feat`** 또는 **`fix`** 만 사용

   * 예시:

     * `feat/add-user-profile`
     * `fix/login-issue`
3. 네이밍 규칙: **소문자와 하이픈(-)** 사용

---

## 작업시 주의사항

1. 항상 하루 작업 전 remote repository main branch를 local repositorty로 pull하고 시작한다. (conflict 예방)