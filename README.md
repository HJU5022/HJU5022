### 안녕하세요, AI 에이전트 개발자 하정운입니다.

**“LLM의 답을 그대로 믿지 않고, 근거를 보여 주고 [코드로 검증하는](https://github.com/HJU5022/Marvia/blob/v2/src/marvia/graph/verify.py) 에이전트를 만듭니다.”**

해군 전자부사관으로 6년간 함정 항해장비 및 통신·전자장비 정비와 장비 도입 사업을 담당했고, 현재는 현장의 데이터를 도구·RAG·평가 체계로 연결하는 AI 에이전트 서비스를 개발합니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-hajeongun--portfolio.vercel.app-111111?style=flat-square)](https://hajeongun-portfolio.vercel.app)
[![Email](https://img.shields.io/badge/Email-hajeongun.dev@gmail.com-313131?style=flat-square&logo=gmail&logoColor=white)](mailto:hajeongun.dev@gmail.com)

---

### 대표 프로젝트

- [**SojaFit**](https://github.com/HJU5022/SojaFit) <sub>3인 팀장 · 기획 · RAG · LangGraph · 평가</sub><br>회로(KiCad)에서 다이오드 역할을 읽어 데이터시트 근거로 대체 부품을 판정하는 RAG 에이전트<br>→ 검색 정확도(Page Recall@5) **0.579 → 0.908** · 동결 50문항 **50/50 · 49/50** (2회)

- [**Marvia v2**](https://github.com/HJU5022/Marvia) <sub>2인 팀장 · v2 에이전트 · 검증 · 평가</sub><br>부산항 수입 화물 상태와 신고 기한을 현행 법령 근거와 함께 안내·검증하는 에이전트<br>→ 30문항 행동 정확도 **0.90** (3회 평균) · 테스트 **1,413개** · 정적 타입 검사 CI

- [**K-Menu Voice Guide**](https://github.com/HJU5022/K_Menu_Voice_Guide) <sub>4인 팀장 · OCR 튜닝 · TTS 공동 · 앱 · 통합</sub><br>한국어 메뉴판 사진을 찍으면 음식 설명과 맵기별 영어 음성을 제공하는 멀티모달 서비스<br>→ OCR 매칭 재현율 **0% → 91.67%** (숫자 붕괴 복구) · 음성 응답 **33초 → 1.8ms**

> 각 프로젝트의 화면 캡처, 협업 조율 사례, AI 활용·검증 기록은 [포트폴리오 웹사이트](https://hajeongun-portfolio.vercel.app)에서 한 번에 볼 수 있습니다.

---

### 일하는 방식

- **판단은 코드로 고정**: 숫자·단위 비교, 기한 계산, 인용 출처 검증, 민감 정보 가림은 LLM에 맡기지 않고 코드로 강제합니다.
- **원시 결과와 사전 등록 기준**: 예전에 모델 가중치와 기준 점수를 잃어버린 뒤로, 보고하는 모든 숫자는 원시 결과 파일과 반복 측정 편차를 함께 남깁니다.
- **효과 없는 기술은 채택하지 않음**: `Marvia`에서 GraphRAG·맥락 보강 검색을 직접 비교 측정한 뒤 이득이 불분명해 기본값에서 제외했습니다.

---

### 기술 스택

- **Agent · RAG**: Python, LangGraph, FastMCP, pgvector, BM25 Hybrid Search, Docling, Langfuse
- **Backend · Infra**: FastAPI, Starlette, PostgreSQL, Supabase, Docker, Cloud Run, GitHub Actions
- **Model · Client**: PyTorch, PaddleOCR, Qwen3-TTS(LoRA), Next.js, React, TypeScript, Flutter

---

<sub>터미널에서 간단히 보기: `npx github:HJU5022/HJU5022`</sub>
