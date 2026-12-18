---
description: Security-first coding rules and mandatory checklist for auto-english
---

# Secure Coding Guidelines (`auto-english`)

이 프로젝트에서 코드를 작성, 수정, 리뷰할 때 아래 보안 지침을 **반드시** 준수한다. 편의성보다 보안을 우선하며, 불확실한 경우 항상 보수적(Fail-Closed)으로 구현한다.

---

## 1. 시크릿 및 민감정보 보호 (Secrets & PII)

- **하드코딩 절대 금지**: API 키, 토큰, 비밀번호, DB 접속 문자열, 서명 키, 개인키 등은 코드·주석·테스트·설정 파일에 절대 하드코딩하지 않는다.
- **환경 변수 사용**: 모든 시크릿은 환경 변수(`process.env`, `os.environ` 등) 또는 시크릿 매니저로만 주입한다.
- **`.env` 관리**:
  - 실제 값이 담긴 `.env`, `.env.*` 파일은 절대 스테이징/커밋하지 않는다.
  - 필요한 환경 변수 목록은 플레이스홀더 값만 포함한 `.env.example`에 문서화한다.
  - 앱 시작 시 필수 환경 변수의 존재 여부를 검증하되, 누락 에러 메시지에 실제 값이나 민감한 경로를 출력하지 않는다.
- **로그/응답 마스킹**: 로그, 에러 응답, 클라이언트 번들(`NEXT_PUBLIC_*`, `VITE_*` 등)에 시크릿, 인증 헤더(`Authorization`, `Cookie`), 개인정보(이메일·전화번호 등), 내부 스택 트레이스를 노출하지 않는다.

---

## 2. 입력값 검증 및 인젝션 방어 (Input Validation & Injection)

- **Zero Trust 입력 검증**: HTTP 요청(body, query, params, headers), 파일, CLI 인자, 외부 API/LLM 응답 등 모든 외부 입력은 신뢰하지 않는다. 경계 지점에서 스키마 라이브러리(예: Zod, Pydantic)로 타입·길이·범위·형식·허용 목록(Allowlist)을 엄격히 검증한다.
- **SQL / NoSQL 인젝션 방지**:
  - 문자열 결합이나 템플릿 리터럴로 쿼리를 조립하지 않는다.
  - 반드시 Parameterized Query / Prepared Statement 또는 안전한 ORM 바인딩 메서드를 사용한다.
- **커맨드 인젝션 방지**:
  - `eval()`, `new Function()`, `exec()`, `shell=True` 등 동적 코드/셸 실행을 금지한다.
  - 외부 프로세스 실행이 불가피하면 인자 배열 방식(`execFile`/`spawn` with `shell: false`, `subprocess.run([...], shell=False)`)만 사용하고, 사용자 입력을 명령어나 플래그로 직접 전달하지 않는다.
- **XSS 방어**:
  - 외부/사용자 입력을 원시 HTML로 렌더링(`innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `document.write`)하지 않는다.
  - 마크다운/HTML 렌더링이 필요하면 검증된 Sanitizer(예: DOMPurify)를 거치고, `javascript:` / `data:` 스킴 URL을 차단한다.
- **경로 탐색(Path Traversal) 방지**:
  - 사용자 입력이 포함된 파일 경로는 `path.resolve` 등으로 정규화한 뒤, 최종 경로가 허용된 기준 디렉터리 내부(`resolved.startsWith(baseDir + path.sep)`)인지 반드시 검증한다.
- **SSRF 방어**:
  - 사용자 입력 URL로 서버 측 HTTP 요청을 보내야 할 경우, `https:` 스킴과 허용 도메인(Allowlist)만 허용하고 로컬호스트·사설 IP·클라우드 메타데이터 대역(`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.169.254`, `::1`)을 차단한다.

---

## 3. 인증, 인가 및 세션 보안 (AuthN / AuthZ)

- **기본 거부 (Deny by Default)**: 공개 API로 명시되지 않은 모든 엔드포인트와 작업은 인증을 필수로 요구한다.
- **객체 단위 권한 검사 (IDOR/BOLA 방지)**: 로그인 여부뿐 아니라 요청자가 해당 리소스의 소유자 또는 권한 보유자인지 모든 조회·수정·삭제 로직에서 검증한다.
- **비밀번호 저장**: 평문 또는 단순 해시(MD5, SHA-1, SHA-256 단독) 저장을 금지한다. 반드시 `Argon2id`, `bcrypt`, `scrypt` 등 솔트가 포함된 느린 패스워드 해시 알고리즘을 사용한다.
- **상수 시간 비교**: API 키, HMAC 서명, 토큰 비교 시 타이밍 공격 방지를 위해 상수 시간 비교 함수(`crypto.timingSafeEqual`, `hmac.compare_digest`)를 사용한다.
- **쿠키 & CORS & CSRF**:
  - 인증 쿠키는 `HttpOnly`, `Secure`, `SameSite=Lax`(또는 `Strict`)로 설정한다.
  - CORS는 자격 증명(`credentials: true`)과 와일드카드(`*`)를 함께 사용하지 않고 명시적 Origin Allowlist만 허용한다.
  - 쿠키 기반 인증의 상태 변경 요청(`POST`, `PUT`, `PATCH`, `DELETE`)에는 CSRF 방어를 적용한다.

---

## 4. 암호화 및 난수 생성 (Cryptography)

- **안전한 난수**: 토큰, 세션 ID, 상태값, 비밀번호 재설정 코드 등 보안 목적 난수는 `Math.random()`이나 Python `random` 대신 암호학적 안전 난수 생성기(`crypto.randomBytes`, `crypto.randomUUID`, `secrets.token_urlsafe`)만 사용한다.
- **표준 알고리즘**: MD5, SHA-1, DES, RC4, AES-ECB 등 취약한 알고리즘 사용을 금지하고, 검증된 표준(AES-256-GCM, SHA-256/512, Ed25519 등)을 사용한다.
- **전송 계층 보안**: 모든 외부 통신은 HTTPS/TLS를 강제하며, TLS 인증서 검증 비활성화(`rejectUnauthorized: false`, `verify=False`, `NODE_TLS_REJECT_UNAUTHORIZED=0`)를 금지한다.

---

## 5. AI / LLM 및 외부 API 연동 보안

- **프롬프트 인젝션 방어**:
  - 시스템 지침(System Prompt)과 사용자 입력·외부 문서를 명확히 분리한다.
  - LLM 출력은 신뢰할 수 없는 외부 입력으로 간주하고, 스키마 검증 없이 코드 실행, DB 쿼리, 셸 명령, 원시 HTML 렌더링에 직접 연결하지 않는다.
- **비용 및 남용 방지**:
  - 외부 API/LLM 호출 시 명시적 타임아웃, 최대 입력 길이/토큰 상한, Rate Limiting, 재시도 횟수 제한을 반드시 설정한다.

---

## 6. 파일 업로드, 에러 처리 및 의존성 관리

- **파일 업로드**: 허용 확장자·MIME 타입·매직 바이트·최대 파일 크기를 검증하고, 원본 파일명을 그대로 사용하지 않고 서버 생성 무작위 이름으로 웹 루트 외부에 저장한다.
- **Fail-Closed 에러 처리**: 예외 발생 시 인증·인가가 우회되지 않도록 차단(deny) 처리하며, 사용자에게는 일반적인 오류 메시지만 반환하고 상세 로그는 민감정보를 제거한 뒤 서버 내부에만 기록한다.
- **의존성 보안**:
  - 불필요하거나 출처가 불명확한 패키지를 추가하지 않는다.
  - Lockfile(`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `poetry.lock` 등)을 항상 커밋해 재현 가능한 빌드를 유지한다.
  - 새 의존성 추가 시 취약점 점검(`npm audit`, `pip-audit` 등)을 수행한다.

---

## 7. 커밋 전 필수 보안 체크리스트

코드를 작성·수정하거나 커밋하기 전에 아래 항목을 반드시 확인한다.

1. `git status` 및 `git diff --cached`에 `.env`, API 키, 토큰, 개인키, DB 파일 등 민감정보가 포함되지 않았는가?
2. 모든 외부 입력(요청, 파일, LLM 응답 포함)에 타입·길이·형식 검증이 적용되었는가?
3. SQL/커맨드/HTML/경로/URL 처리에서 인젝션·XSS·Path Traversal·SSRF 위험이 없는가?
4. 인증·인가가 필요한 모든 경로에 권한 검사가 누락되지 않았는가?
5. 에러 메시지·로그·클라이언트 코드에 내부 구현이나 민감정보가 노출되지 않는가?
