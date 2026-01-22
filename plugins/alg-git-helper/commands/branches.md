---
name: agh:branches
description: 로컬/원격 브랜치 목록과 현재 위치를 보여줍니다
---

# Git Branches 정보

다음을 수행하세요:

1. `git branch -vv`와 `git branch -r` 실행
2. 결과를 다음 형식으로 정리:

```
🌿 현재 브랜치: {current_branch}

📍 로컬 브랜치:
  * {current} → {tracking_info}
    {branch1} → {tracking_info}
    {branch2} → {tracking_info}

🌐 원격 브랜치:
    origin/{branch1}
    origin/{branch2}
```

3. 현재 브랜치가 원격보다 앞서거나 뒤처진 경우 표시
