# overlap-check

AI 코딩 도구가 파일을 고치기 직전에, 다른 작업 복사본이나 동료의 브랜치와 열린 PR이 같은 줄을 바꾸는 중이면 알려 주는 도구

> 아직 쓸 수 있는 코드가 없음. 실제로 도움이 되는지 공개 저장소로 재는 중이고, 결과에 따라 범위가 달라짐

## 왜 만드나
- 동료와 내 AI가 같은 곳을 고치면 PR을 올린 뒤에야 충돌을 알게 됨
- 같은 파일을 고친다는 것만으로 알리면 대부분 헛알림임
  - 공개 저장소 4곳의 PR 1,067개에서 다른 계정끼리 같은 파일을 고친 383쌍 중 실제 충돌은 50쌍(13%)
  - 3줄 이내로 가까운 80쌍으로 좁히면 50쌍(63%)
  - 네 곳 모두 AI 도구 저장소이고 PR의 마지막 모습으로 쟀음. 보통 제품 저장소에서 다시 재는 중

## 만들려는 것
- 첫 수정 직전에 세 곳을 줄 단위로 견줌
  - 내 컴퓨터의 다른 작업 복사본(커밋하지 않은 변경 포함)
  - 동료가 올린 브랜치
  - 열린 PR
- 알리기만 하고 수정을 막지 않음
- 확인하지 못한 것은 「확인 못 함」으로 표시함
- 서버와 로그인 없이 git과 GitHub만으로 동작함

## 하지 않는 것
- 파일 잠금, 대신 병합하기, 채팅
- 동료가 아직 올리지 않은 변경 찾기

## 비슷한 도구
- [Clash](https://github.com/clash-sh/clash), [moire](https://github.com/jamescazzetta/moire), [worktree-overlap](https://github.com/nikiz8485/worktree-overlap): 내 컴퓨터의 작업 복사본끼리 견줌
- [pr-conflict-detector](https://github.com/github-community-projects/pr-conflict-detector): 열린 PR끼리 견줌
- [Aethyme](https://github.com/schiste/Aethyme): 로컬 세션과 열린 PR을 함께 보며, 자기 실행기 안에서 동작함

## 라이선스
MIT
