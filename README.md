# 산업통상부 공공데이터 공모전 클론

사용자가 제공한 실제 화면과 이미지 자료를 기준으로 제작한 FastAPI + Jinja2 수업용 클론입니다.

## 실행

```bash
uv sync
uv run python -m uvicorn main:app --reload
```

Windows 애플리케이션 정책 때문에 `uv run uvicorn ...`이 차단되면
반드시 위처럼 `uv run python -m uvicorn ...`을 사용하세요.

접속 주소:

```text
http://127.0.0.1:8000
```

## 구조

```text
datacontest_pixel_clone/
├─ main.py
├─ pyproject.toml
├─ templates/
│  └─ index.html
└─ static/
   ├─ css/style.css
   ├─ js/main.js
   └─ images/
      ├─ hero-network.jpg
      └─ logo.png
```
