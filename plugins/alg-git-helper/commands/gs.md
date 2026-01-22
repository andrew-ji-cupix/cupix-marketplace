---
name: agh:gs
description: Git status를 보기 좋게 요약해서 보여줍니다
---

# Git Status 요약

다음을 수행하세요:

1. `git status`와 `git diff --stat` 실행
2. 결과를 다음 형식으로 요약:

```
📁 현재 브랜치: {branch_name}

📝 변경된 파일:
- modified: {파일목록}
- added: {파일목록}
- deleted: {파일목록}

📦 Staged:
- {staged 파일목록}

❓ Untracked:
- {untracked 파일목록}
```

3. 변경사항이 없으면 "작업 디렉토리가 깨끗합니다" 출력
