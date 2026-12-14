# Notion Quick Schedule

아이폰 사파리 PWA에서 노션 `todolist 2` 데이터베이스로 일정을 빠르게 등록하고, Make 클라우드 자동화(`Integration Notion`)를 통해 Google Primary Calendar로 단방향 연동하는 프로젝트 저장소입니다.

***

## 핵심 인수인계 및 문서 목록

* **MUSE 연동 종합 인수인계서 (메인)**: [03_muse_integration_handoff.md](interim_reports/03_muse_integration_handoff.md)
* **GitHub Pages 배포 문서 소스**: [docs/index.md](docs/index.md)
* **초기 구글 캘린더 연동 설계서**: [01_notion_gcal_sync_handoff.md](interim_reports/01_notion_gcal_sync_handoff.md)
* **아이폰 모바일 퀵 일정 웹앱 보고서**: [02_mobile_quick_add_webapp.md](interim_reports/02_mobile_quick_add_webapp.md)

***

## 주요 코드 및 폴더 구조

* `api/index.py`: Vercel 서버리스 FastAPI 엔트리포인트 (`GET /api/health`, `POST /api/schedule`)
* `public/`: Vercel 배포용 정적 PWA 프론트엔드 (`index.html`, `app.js`, `style.css`, `manifest.json`)
* `scripts/notion_client.py`: 노션 API 연동 클라이언트 모듈
* `scripts/02_mobile_web_server.py`: 로컬 네트워크용 FastAPI 웹 서버
* `web/`: 로컬 FastAPI 서버 서빙용 정적 프론트엔드

***

## 보안 안내

* 실제 API 토큰(`.env`) 및 개인정보가 포함된 Make 시나리오 원본 백업(`primary_data/*.json`)은 `.gitignore` 설정을 통해 원격 저장소 업로드에서 제외됩니다.
