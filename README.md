# ZZongAI | 쫑알: 요약부터 노래까지, 알아서 쫑알쫑알

### 🏆 2025년 에듀테크 창의적 아이디어 해커톤 경진대회 대상 (명지대학교 총장상) 수상

- **팀원: 김성엽, 배한준, 김유정, 김연재, 안현준**
- **팀명: BAKKK공**

---

## 🌟 Project Overview | 프로젝트 개요

쫑알은 외우기 어려운 공부 내용을 텍스트로 요약 후 노래로 자동 변환해 주는 멀티 에이전트 기반 AI 학습 서비스입니다. 낯선 외국어 문장 암기 점수 비교 연구에서 노래하기가 말하기보다 효과적이라는 결과를 바탕으로 멜로디 라인을 통한 기억력 향상 가능성에 주목하였습니다. 외우고 싶은 내용 또는 해당 내용이 담긴 이미지를 업로드하고 멜로디 생성에 적용할 감정 태그를 선택하여 학습에 최적화된 요약과 노래를 생성할 수 있습니다.

<img width="875" height="485" alt="Image" src="https://github.com/user-attachments/assets/6f139466-b20c-480f-9462-ce9f433f54ec" />

---

## 🚀 Pipeline | 파이프라인

쫑알은 중앙 Orchestrator가 다섯 역할의 Agent를 순차적으로 호출하고 각 단계의 결과를 다음 단계에 전달하는 RAG 기반 구조입니다. 검색된 동요의 형식과 분위기 정보를 활용해 학습용 가사를 생성하고 검토합니다. 

쿼리 작성 에이전트는 사용자 입력으로 검색 쿼리를 생성합니다.
<br>
서칭 에이전트는 검색 질의를 바탕으로 벡터·키워드 검색 후보를 결합하고 카테고리 필터링을 적용합니다. 감정 태그는 음악 스타일 구성에 반영합니다.
<br>
추론 에이전트는 가사 생성 권장 사항을 도출합니다.
<br>
최종 생성 에이전트는 앞서 모든 과정을 거쳐 최종 가사를 생성합니다.
<br>
자기 검증 에이전트는 생성된 가사를 검증하고 개선합니다.

마지막 에이전트까지 거친 가사와 멜로디 가이드는 Suno AI API를 통해 멜로디가 적용되어 노래가 생성됩니다.

<img width="1023" height="564" alt="Image" src="https://github.com/user-attachments/assets/ba86ea26-db39-462c-9e33-7d2402fe373c" />

---

## 📊 Dataset | 데이터셋

동요는 단순하고 명료한 선율 및 가사, 쉬운 운율과 형식으로 구성되어 있어 학습 가사 생성에 최적화되어 있습니다. 한국어 동요 165곡에 대해 음절과 각 동요의 느낌을 LLM으로 생성한 데이터를 Vector DB로 변환하여 구축하였고 사용자가 선택한 감정 태그와 쿼리를 보고 관련 동요 정보를 검색해 가사와 멜로디 구성에 참고할 수 있도록 하였습니다.

<img width="557" height="203" alt="Image" src="https://github.com/user-attachments/assets/c3541d47-aebf-45a4-a669-7f80f326fc4f" />

---

## Technical Implementation | 기술 구성

| 구성 | 기술 및 설정 |
| --- | --- |
| Backend | Python, FastAPI |
| LLM | GPT-4o-mini (RAG Orchestrator 기본값) |
| Embedding | text-embedding-3-small |
| Retrieval | FAISS 벡터 검색, 키워드 검색, 카테고리 필터링 |
| Music Generation | Suno API, V4_5 |
| Deployment | Dockerfile, GitHub Actions |

### Retrieval

벡터 검색과 키워드 검색의 후보 점수를 0.7:0.3 비율로 결합합니다. 카테고리 필터링 후 거리 기준으로 최종 정렬하며, 가사 생성 API의 검색 결과 수는 3개입니다. 가중치별 검색 품질은 별도 평가가 필요한 부분입니다.

- [Orchestrator](src/rag/orchestrator.py)
- [Retriever](src/rag/agents/retriever_agent.py)
- [Vector DB](src/rag/vector_db.py)

### API

| Method | Endpoint | 기능 |
| --- | --- | --- |
| GET | / | 웹 화면 |
| POST | /extract-text | 텍스트 추출 |
| POST | /extract-from-files | 파일에서 학습 내용 추출 |
| POST | /generate-lyrics | RAG 기반 가사 생성 |
| POST | /mnemonic-plan | 멜로디 가이드 생성 |
| POST | /generate-song | 음악 생성 |
| GET | /health | 서버 상태 확인 |

### Local setup (Windows PowerShell)

Python 3.11 기준이며 프로젝트 루트에서 실행합니다.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

프로젝트 루트에 `.env` 파일을 만들고 본인의 API 키를 입력합니다. 실제 키는 Git에 커밋하지 않습니다.

```dotenv
OPENAI_API_KEY=
SUNO_API_KEY=
```

검색에는 `data/dongyo_embeddings.pkl`과 `data/dongyo_faiss.index`가 필요합니다. 신뢰할 수 있는 인덱스 및 메타데이터 파일만 사용합니다.

```powershell
python -m uvicorn src.server:app --host 127.0.0.1 --port 8000
```

- Web: http://127.0.0.1:8000/
- API docs: http://127.0.0.1:8000/docs
- Health: http://127.0.0.1:8000/health

### Docker

```powershell
docker build -t zzongai .
docker run --rm --env-file .env -p 127.0.0.1:8000:8000 zzongai
```

설치 및 실행 명령은 저장소의 requirements.txt, Dockerfile, 서버 진입점을 기준으로 작성했습니다. 새 환경에서 전체 API 호출을 재검증한 기록은 아닙니다. 외부 API 사용에는 비용이 발생할 수 있습니다.

## Service Logging | 시연 기록

생성 시간, 입력 길이, 감정 태그, 업로드 유형, 재시도 횟수 및 성공 여부를 기록했습니다.

| 시연 | 생성 시간 |
| --- | ---: |
| 1 | 76.83 s |
| 2 | 65.03 s |
| 3 | 80.09 s |
| 4 | 83.52 s |
| 평균 | 76.37 s |

해커톤 시연 로그 4건은 모두 음악 생성에 성공했습니다. 전체 서비스의 성공률이나 학습 효과를 검증한 결과는 아닙니다.

## Contribution | 담당 역할

김성엽: 서비스 기획, 백엔드 개발, AI 파이프라인 구축. 프론트엔드를 제외한 개발 과정에 팀원들과 공동 참여했습니다.

---

## 📁 Key Directories and Files | 주요 디렉토리 및 파일

- `.github/`: GitHub Actions 기반 자동화 워크플로 및 CI 설정 파일
- `dashboard_logs/`: 사용자 로그 수집 및 대시보드 관련 코드
- `data/`: 서비스에서 사용하는 Vector DB
- `src/`: 핵심 로직과 백엔드 처리 코드
- `web/`: 웹 인터페이스 및 프론트엔드 관련 코드

---

## 📽️ Demonstration | 데모 시연

### 1. 동영상 데모
https://github.com/user-attachments/assets/772b30d2-b627-40d4-974e-3c3a74a70c43

### 2. 생성된 노래
[음원 파일 듣기 (클릭해주세요)](https://github.com/user-attachments/files/25836569/zzongai_._.mp3)
