# 지식 저장소 (Knowledge Vault)

업무 메모, 반복되는 문제의 해결 방법, 참고 자료를 저장하고 검색하기 위한 경량 지식 관리 도구입니다. 카테고리와 태그로 지식을 정리하고, 첨부파일을 연결하며, 브라우저 UI와 CLI에서 같은 데이터를 조회할 수 있습니다.

- **영문 문서:** [README.md](README.md)
- **애플리케이션 UI:** 한국어
- **기술 구성:** Python, FastAPI, SQLite FTS5, Jinja2, uv

## 주요 기능

- 지식 항목 등록, 수정, 삭제 및 검색
- 카테고리와 태그를 이용한 분류
- SQLite FTS5 기반 제목·본문·태그 전문 검색
- 지식 항목별 첨부파일 관리
- 웹 화면에서 카테고리와 검색 결과 확인
- CLI에서 지식 항목 검색 및 조회
- SQLite 데이터베이스와 첨부파일 백업

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Python, FastAPI |
| Database and search | SQLite, FTS5 |
| Templates | Jinja2 |
| Runtime | uv, Uvicorn |

## 요구 사항

- Python 3.11 이상
- uv

## 설치 및 실행

```bash
git clone https://github.com/BaeDoge/python-knowledge-store.git
cd python-knowledge-store
uv sync
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

브라우저에서 http://127.0.0.1:8000 을 엽니다.

Windows에서는 편의 실행 파일인 `run.bat`도 사용할 수 있습니다.

## CLI

CLI는 실행 중인 Knowledge Vault 서버와 통신합니다. 웹 애플리케이션을 먼저 실행한 다음 사용 가능한 명령을 확인하세요.

```bash
uv run python cli.py --help
```

서버 주소는 CLI 옵션으로 지정할 수 있습니다.

## 데이터와 백업

실행 시 데이터 디렉터리가 자동으로 생성됩니다. SQLite 데이터베이스, 업로드한 첨부파일 및 백업 파일은 `data/` 아래에 저장됩니다. 데이터베이스와 첨부파일의 정합성을 위해 두 항목을 함께 백업하세요.

백업 스크립트:

```bat
backup.bat
```

## 보안 및 사용 범위

현재 프로젝트는 경량 셀프 호스팅 도구이며 완전한 다중 사용자 인증이나 조직 단위 권한 관리를 제공하지 않습니다. localhost 또는 신뢰할 수 있는 네트워크에서 실행하고 호스트와 데이터 디렉터리 접근을 보호하세요. 업무 자료를 공개 네트워크에 노출하기 전에는 인증과 접근 제어를 추가해야 합니다.
