# ArtRun Cloud

GPX 러닝 코스를 업로드하고 경로 메타데이터, 렌더링 이미지, 임베딩 정보를 저장한 뒤 키워드나 자연어 질문으로 코스를 추천하는 네이버클라우드 배포용 프로젝트입니다.

## 프로젝트 구성

- `web-server/`: 정적 웹 클라이언트, NGINX 설정, Clova Speech 프록시
- `app-server/gpx-fastapi-mvp/`: FastAPI 기반 GPX 업로드, 조회, 추천 API와 RAG API
- `app-server/systemd/`: Web API 서버와 RAG 서버용 systemd 서비스 예시
- `DEPLOYMENT.md`: 네이버클라우드 서버별 배포 절차
- `server-latest-backup/`: 이전 서버 코드 백업

## 주요 기능

- GPX 파일 업로드 및 좌표 파싱
- 코스명, 지역, 모양, 유형, 태그, 설명 저장
- GPX 경로 이미지 렌더링 및 `/uploads` 정적 파일 제공
- 등록 코스 목록, 상세 조회, 이미지 조회, GPX 다운로드
- CLIP 텍스트 임베딩 생성 및 PostgreSQL `pgvector` 기반 검색
- 짧은 키워드 검색과 LLM 기반 자연어 검색어 정리
- 웹 화면의 코스 업로드, 추천 채팅, 코스 미리보기
- Naver Clova Speech 프록시를 통한 음성 입력 연동

## 서버 역할

이 레포지토리의 FastAPI 코드는 Web API 서버와 RAG 서버에서 함께 사용하되 실행 app이 다릅니다.

| 서버 | 실행 app | 기본 포트 | 역할 |
| --- | --- | --- | --- |
| Web API | `main:app` | `8000` 또는 `8001` | GPX 업로드, 조회, 다운로드, 추천 요청 처리 |
| RAG | `rag_main:app` | `8002` | 임베딩 생성, 벡터 검색 |
| DB | PostgreSQL | `5432` | `running_routes` 테이블과 벡터 저장 |
| Web static | NGINX | `80/443` | `web-server/web` 정적 파일 제공 및 `/api` 프록시 |

자세한 운영 배포 절차는 [DEPLOYMENT.md](DEPLOYMENT.md)를 참고합니다.

## 백엔드 로컬 실행

```bash
cd app-server/gpx-fastapi-mvp
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

PostgreSQL DB와 테이블을 생성합니다.

```bash
createdb -O postgres gpx_routes
PGPASSWORD=postgres psql -h localhost -U postgres -d gpx_routes -f schema.sql
```

Web API 서버를 실행합니다.

```bash
uvicorn main:app --host 127.0.0.1 --port 8001 --reload
```

RAG 서버를 별도 터미널에서 실행합니다.

```bash
uvicorn rag_main:app --host 127.0.0.1 --port 8002 --reload
```

Swagger 문서는 각 서버의 `/docs`에서 확인할 수 있습니다.

## 웹 클라이언트

정적 파일은 `web-server/web`에 있습니다. 운영 환경에서는 `web-server/nginx/artrun.conf`를 기준으로 NGINX가 정적 파일을 제공하고 `/api` 요청을 Web API 서버로 프록시합니다.

로컬에서 간단히 확인할 때는 정적 서버를 띄워 접근할 수 있습니다.

```bash
cd web-server/web
python3 -m http.server 5173
```

로컬 정적 서버만 사용할 경우 `/api` 프록시가 없으므로, 실제 API 연동 테스트는 NGINX 설정 또는 별도 프록시 설정이 필요합니다.

## 환경변수

백엔드는 `app-server/gpx-fastapi-mvp/.env`를 사용합니다. 실제 비밀번호와 API 키가 들어갈 수 있으므로 `.env`는 Git에 올리지 않습니다.

주요 값:

- `UPLOAD_DIR`: GPX 파일 저장 경로
- `RENDERED_IMAGE_DIR`: 렌더링된 코스 이미지 저장 경로
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`: PostgreSQL 연결 정보
- `RAG_SERVER_BASE_URL`: RAG 서버 주소
- `RAG_REQUEST_TIMEOUT_SECONDS`: RAG 서버 요청 제한 시간
- `LLM_SERVER_BASE_URL`, `LLM_MODEL`: 자연어 검색어 정리에 사용할 LLM 서버 주소와 모델명
- `CLIP_MODEL_NAME`: RAG 서버에서 사용할 CLIP 모델명

## API 예시

GPX 업로드:

```bash
curl -X POST \
  -F "file=@sample.gpx" \
  -F "title=하트런" \
  -F "area=서울" \
  -F "shape=하트" \
  -F "course_type=모양런" \
  -F "tags=초보,모양런" \
  -F "description=하트 모양 러닝 코스" \
  http://127.0.0.1:8001/upload-gpx
```

코스 추천:

```bash
curl -X POST http://127.0.0.1:8001/recommend-routes \
  -H "Content-Type: application/json" \
  -d '{"message":"하트 코스 추천","top_k":3}'
```

RAG 검색:

```bash
curl "http://127.0.0.1:8002/search-routes?query=하트%20러닝%20코스&top_k=5"
```

코스 조회:

```bash
curl http://127.0.0.1:8001/routes
curl http://127.0.0.1:8001/routes/1
curl -OJ http://127.0.0.1:8001/routes/1/download
```

## 추천 검색 흐름

`/recommend-routes`는 사용자 메시지를 검색어로 정리한 뒤 RAG 서버에 전달합니다.

- 20자 이하의 짧은 입력은 LLM을 호출하지 않고 바로 검색어로 사용합니다.
- 짧은 입력에 `코스`, `러닝`, `런`이 없으면 `러닝 코스`를 붙입니다.
- 긴 자연어 질문은 LLM으로 검색용 문장으로 정리합니다.
- 최종 검색은 등록된 코스의 텍스트 임베딩 유사도 기반으로 수행됩니다.

## 배포

네이버클라우드 배포 시 Web 서버, RAG 서버, DB 서버의 역할을 분리해서 구성합니다.

- Web 서버: `web-server/`, `app-server/gpx-fastapi-mvp/`, `gpx-fastapi.service`, NGINX 설정 배포
- RAG 서버: `app-server/gpx-fastapi-mvp/`, `gpx-rag.service` 배포
- DB 서버: `schema.sql` 반영 및 PostgreSQL/pgvector 구성
- LLM 서버: 기존 LLM 앱을 유지하고 필요 시 `RAG_SERVER_BASE_URL`로 RAG 검색 API 연결

서버 경로, systemd 등록, 방화벽/ACG 설정, 운영 `.env` 예시는 [DEPLOYMENT.md](DEPLOYMENT.md)에 정리되어 있습니다.
