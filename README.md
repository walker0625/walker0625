# 전민우 · AI Engineer

**흩어진 기존 시스템을 분석해 하나의 AI 서비스로 통합합니다.**
헬스케어 백엔드 개발 3년 2개월을 거쳐, 지금은 멀티 에이전트와 문서 검색(RAG) 서비스를 설계부터 배포까지 맡고 있습니다.

[Blog](https://velog.io/@walker/series)

## 대표 프로젝트

### [멀티 에이전트 라우터 기업용 챗봇](https://github.com/walker0625/multi-agent-router-enterprise-chatbot)

실무에서 설계한 구조를 가상 회사 도메인으로 처음부터 다시 구현했습니다. API 키 없이 바로 실행할 수 있습니다.

- 키워드, 벡터 유사도, LLM 판정의 3단 라우팅
- 모호한 질문에는 되묻고, 두 영역에 걸친 질문은 두 Agent를 동시에 실행해 하나의 답변으로 통합

<a href="https://github.com/walker0625/multi-agent-router-enterprise-chatbot"><img src="https://raw.githubusercontent.com/walker0625/multi-agent-router-enterprise-chatbot/main/docs/images/parallel.png" width="520" alt="두 Agent가 동시에 답하고 요약하는 화면"></a>

### 더 보기

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [K-Lingo](https://github.com/walker0625/k-lingo-ai-server) | XR 한국어 교육 플랫폼의 AI 서버. LoRA 3종을 모델 하나에 얹어 VRAM을 15GB에서 5GB로 절감 | LangGraph, vLLM, LoRA |
| [K-Trip](https://github.com/walker0625/k-trip-agent-kt) | 로컬 LLM 기반 여행 가이드 Agent. 2025 K-Intelligence 해커톤 63개 팀 중 최종 7위 | Midm 2.0, Hybrid RAG, Qdrant |
| [Kalantir](https://github.com/walker0625/kalantir-consulting-ai-agent) | 사내 DB, 웹, PDF를 분석해 컨설팅 리포트를 보내는 멀티 에이전트 | LangGraph, MCP, Qdrant |

## 기술

- **Agent·LLM:** LangGraph, MCP, vLLM, Ollama, LoRA
- **검색·평가:** Hybrid Search, Rerank, Azure AI Search, Databricks Vector Search, MLflow
- **백엔드·인프라:** Python, FastAPI, Java, Spring Boot, Databricks, Azure, AWS, Docker

## 자격

Databricks Certified Generative AI Engineer Associate · 빅데이터분석기사 · 정보처리기사 · SQLD
