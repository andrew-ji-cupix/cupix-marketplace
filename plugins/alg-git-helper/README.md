# git-helper

간단한 Git 워크플로우 명령어 플러그인

## Commands

| 명령어 | 설명 |
|--------|------|
| `/gs` | Git status 요약 (변경/staged/untracked 파일) |
| `/branches` | 로컬/원격 브랜치 목록 |
| `/cm` | Staging된 파일을 보고 적당한 commit message를 만들어서 commit |

## 사용법

```bash
# 플러그인 로드
claude --plugin-dir /path/to/plugins/git-helper

# 명령어 실행
/gs
/branches
/cm
```
