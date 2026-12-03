# 사주 SaaS (saju-saas)

만세력 계산 + Gemini 해석을 제공하는 Flask 앱입니다. 루트의 `saju_final.html`이 화면이고,
`/api/saju`가 원국·대운 계산, `/api/analyze`가 Gemini 해석을 돌려줍니다.

## Render 배포

1. Render 대시보드 → **New +** → **Blueprint** → 이 저장소(`studioireum/saju-saas`) 선택.
2. `render.yaml`이 자동으로 읽히며 서비스가 생성됩니다.
3. `GEMINI_API_KEY` 값을 입력합니다 (Google AI Studio에서 발급).
4. 배포가 끝나면 `https://<서비스이름>.onrender.com`으로 접속됩니다.

배포 상태는 `https://<서비스이름>.onrender.com/api/health`로 확인할 수 있고,
`{"status":"ok","api_key":"set"}`이면 키까지 정상입니다.

## 필요한 환경변수

| 이름 | 필수 | 설명 |
| --- | --- | --- |
| `GEMINI_API_KEY` | 필수 | Gemini API 키. 없으면 `/api/analyze`가 500으로 실패합니다(원국 계산은 동작). |
| `PYTHON_VERSION` | 선택 | `render.yaml`에 3.11.9로 지정되어 있습니다. |

## 로컬 실행

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # GEMINI_API_KEY 입력
set -a; source .env; set +a
python app.py          # http://localhost:5000
```
