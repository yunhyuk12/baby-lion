# 개인 프로젝트: 나만의 풀스택 서비스 구축하기 (Guestbook)

수업에서 사용한 기술만으로 **Create/Read(등록/조회)** 흐름을 끝까지 연결하는 예시 프로젝트입니다.

## 기술 스택
- **Frontend**: Next.js (JavaScript) + Tailwind CSS
- **Backend**: Spring Boot
- **DB**: MySQL
- **Container**: Docker, Docker Compose
- **Deploy**: AWS EC2
- **CI/CD**: GitHub Actions

## 기능 범위
- **구현**: 목록 조회(READ), 등록(CREATE)
- **미구현**: 로그인/회원가입, 수정/삭제, 페이징/검색, 권한/인증, 디자인 고도화

## 로컬 실행 (Docker Compose)
1) 환경변수 파일 생성

```bash
cp .env.example .env
# .env의 DB_PASSWORD 값을 변경하세요
```

2) 실행

```bash
docker-compose up --build
```

3) 접속
- **Frontend**: `http://localhost:3000`
- **Backend API**: `http://localhost:8080/api/guestbooks`

## 문서
가이드에서 요구한 문서를 `docs/` 폴더에 작성/정리합니다.
- `docs/01-project-design.md`
- `docs/02-api-spec.md`
- `docs/03-docker.md`
- `docs/04-deploy.md`
- `docs/05-cicd.md`
- `docs/06-retrospective.md`
