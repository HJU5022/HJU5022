### 하정운 · AI Agent Developer

**“LLM의 답을 믿지 않고, 근거를 보여 주고 [코드로 검증하는](https://github.com/HJU5022/Marvia/blob/v2/src/marvia/graph/verify.py) 에이전트를 만듭니다.”**

해군 전자부사관으로 6년간 함정 항해장비 및 통신·전자장비 정비와 장비 도입 사업을 담당했고, 현재는 현장의 데이터를 도구·RAG·평가 체계로 연결하는 AI 에이전트 서비스를 개발합니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-hajeongun--portfolio.vercel.app-111111?style=flat-square)](https://hajeongun-portfolio.vercel.app) [![Email](https://img.shields.io/badge/Email-hajeongun.dev@gmail.com-313131?style=flat-square&logo=gmail&logoColor=white)](mailto:hajeongun.dev@gmail.com)

---

### 대표 프로젝트

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/HJU5022/SojaFit">
        <img src="https://hajeongun-portfolio.vercel.app/images/sojafit.webp" alt="SojaFit 화면" width="100%" />
      </a>
      <br />
      <a href="https://github.com/HJU5022/SojaFit"><b>SojaFit</b></a><br />
      회로(KiCad) 다이오드 대체 판정 RAG 에이전트<br />
      <sub>3인 팀장 · 기획 · RAG · LangGraph · 평가<br />검색 정확도 <b>0.579 → 0.908</b><br />50문항 <b>50/50 · 49/50</b> (2회)</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/HJU5022/Marvia">
        <img src="https://hajeongun-portfolio.vercel.app/images/marvia.webp" alt="Marvia 화면" width="100%" />
      </a>
      <br />
      <a href="https://github.com/HJU5022/Marvia"><b>Marvia v2</b></a><br />
      부산항 수입 화물·법령 근거 검증 에이전트<br />
      <sub>2인 팀장 · v2 에이전트 · 검증 · 평가<br />30문항 행동 정확도 <b>0.90</b> (3회 평균)<br />테스트 <b>1,413개</b> · 정적 타입 검사 CI</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/HJU5022/K_Menu_Voice_Guide">
        <img src="https://hajeongun-portfolio.vercel.app/images/k-menu.webp" alt="K-Menu Voice Guide 화면" width="100%" />
      </a>
      <br />
      <a href="https://github.com/HJU5022/K_Menu_Voice_Guide"><b>K-Menu Voice Guide</b></a><br />
      한국어 메뉴판 → 영어 설명·음성 가이드<br />
      <sub>4인 팀장 · OCR 튜닝 · TTS 공동 · 앱<br />OCR 재현율 <b>0% → 91.67%</b> (숫자 복구)<br />음성 응답 <b>33초 → 1.8ms</b></sub>
    </td>
  </tr>
</table>

> 상세 아키텍처, 협업 조율 사례, AI 활용·검증 기록은 [포트폴리오 웹사이트](https://hajeongun-portfolio.vercel.app)에서 한 번에 볼 수 있습니다.

---

### 일하는 방식

- **판단은 코드로 고정**: 숫자·단위 비교, 기한 계산, 인용 검증, 민감 정보 가림은 LLM 대신 코드로 강제합니다.
- **원시 결과와 반복 측정**: 모델 가중치와 기준 점수를 잃어버린 뒤로, 모든 수치에 원시 파일과 반복 편차를 남깁니다.
- **효과 없는 기술은 제외**: `Marvia`에서 GraphRAG·맥락 보강 검색을 비교 측정한 뒤 이득이 불분명해 기본값에서 뺐습니다.

---

### 기술 스택

![Python](https://img.shields.io/badge/Python-313131?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-313131?style=flat-square&logo=fastapi&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-313131?style=flat-square&logo=langgraph&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-313131?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Langfuse](https://img.shields.io/badge/Langfuse-313131?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-313131?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-313131?style=flat-square&logo=docker&logoColor=white)<br />![PyTorch](https://img.shields.io/badge/PyTorch-313131?style=flat-square&logo=pytorch&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-313131?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-313131?style=flat-square&logo=typescript&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-313131?style=flat-square&logo=flutter&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-313131?style=flat-square&logo=supabase&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-313131?style=flat-square&logo=githubactions&logoColor=white)

---

<sub>터미널에서 간단히 보기: `npx github:HJU5022/HJU5022`</sub>
