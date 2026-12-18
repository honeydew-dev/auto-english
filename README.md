# auto-english

## Security Guardrails (로컬 초기 설정)

이 저장소는 커밋·푸시 전 API 키 및 민감정보 유출을 차단하는 Git 훅(`.githooks/`)과 `gitleaks`를 사용합니다.
새 환경에서 클론한 뒤 아래 명령을 1회 실행하세요.

```powershell
# 1. gitleaks 설치 (Windows)
winget install --exact --id Gitleaks.Gitleaks

# 2. 저장소 Git 훅 활성화
git config core.hooksPath .githooks
```

