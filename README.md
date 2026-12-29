# 전민우 · AI Engineer

**흩어진 기존 시스템을 분석해 하나의 AI 서비스로 통합합니다.**

헬스케어 백엔드 개발 3년 2개월을 거쳐, 지금은 멀티 에이전트와 문서 검색(RAG) 서비스를 설계부터 배포까지 맡고 있습니다.

[블로그](https://velog.io/@walker/series) · [대표 코드](https://github.com/walker0625/multi-agent-router-enterprise-chatbot)

<table>
<tr>
<td align="center" width="25%"><h3>2종 → 1개</h3>따로 쓰던 사내 AI를<br>한 대화창으로 통합</td>
<td align="center" width="25%"><h3>91.9%</h3>질문 연결 정확도<br>이전 85.4%</td>
<td align="center" width="25%"><h3>3.3%</h3>또 되묻는 비율<br>이전 46.7%</td>
<td align="center" width="25%"><h3>264개</h3>인수한 코드의 테스트<br>이전 9개</td>
</tr>
</table>

## 걸어온 길

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/career-dark.svg">
<img src="assets/career-light.svg" width="100%" alt="2021년 5월부터 2024년 6월까지 헬스케어 백엔드, 2025년 7월부터 2026년 1월까지 AI 에이전트 과정, 2026년 2월부터 AI Engineer">
</picture>
</p>

## 실무 성과: 사내 업무 AI 통합

대기업 고객사에서 따로 운영되던 AI 2종을 하나의 멀티 에이전트 서비스로 통합했습니다. AI 백엔드를 혼자 맡아 설계부터 배포까지 진행했습니다.

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/impact-dark.svg">
<img src="assets/impact-light.svg" width="100%" alt="질문 연결 정확도 85.4%에서 최고 91.9%, 또 되묻는 비율 46.7%에서 3.3%">
</picture>
</p>

| 한 일 | 결과 |
|---|---|
| 키워드, 벡터, LLM의 3단 라우팅 설계 | 질문을 알맞은 AI로 연결하는 정확도 85.4%에서 최고 91.9%로 향상 |
| 요구사항에 없던 되묻기(HITL)를 먼저 제안해 구현 | 되물은 뒤 또 되묻는 비율 46.7%에서 3.3%로 감소 |
| 서비스마다 다르던 인증을 공통 JWT로 통합 | 조직별 열람 권한에 맞는 문서만 검색 |
| 기존 AI 2종의 코드를 인수해 고도화 | 자동 테스트 9개에서 264개로 확대 |

<sub>정확도는 고객 평가 문항 260개, 되묻는 비율은 개발 단계 평가 기준입니다.</sub>

## 공개 코드: [멀티 에이전트 라우터 기업용 챗봇](https://github.com/walker0625/multi-agent-router-enterprise-chatbot)

위 실무 구조를 가상 회사 도메인으로 처음부터 다시 구현했습니다. 고객사의 코드와 데이터는 들어 있지 않습니다. API 키 없이 바로 실행할 수 있습니다.

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/routing-dark.svg">
<img src="assets/routing-light.svg" width="100%" alt="질문을 키워드 규칙, 벡터 유사도, LLM 판정 순서로 분류해 Agent 하나가 답하거나, Agent 둘을 동시에 실행하거나, 되묻는 구조">
</picture>
</p>

| 문제 | 해결 |
|---|---|
| 모든 질문을 LLM으로 분류하면 느리고 비싸다 | 키워드와 벡터로 먼저 거르고, 남은 질문만 LLM이 판정 |
| LLM이 스스로 매긴 확신도는 믿기 어렵다 | 점수 대신 예/아니오와 근거를 받아 판정 이유를 추적 |
| 모호한 질문에 엉뚱한 답을 한다 | 답하기 전에 맞춤 질문을 제안해 되묻기 |
| 한 질문이 두 영역에 걸친다 | 두 Agent를 동시에 실행해 하나의 답변으로 통합 |

<table>
<tr>
<th width="50%">두 Agent의 답변을 하나로 통합</th>
<th width="50%">모호한 질문에는 되묻기</th>
</tr>
<tr>
<td valign="top"><img src="assets/parallel.png" alt="수행 Agent와 영업 Agent가 각각 답하고 아래에서 종합 요약하는 화면"></td>
<td valign="top"><img src="assets/hitl.png" alt="모호한 질문에 맞춤 질문 3개와 찾을 영역을 제안하는 화면"></td>
</tr>
</table>

## 팀 프로젝트

### [K-Lingo](https://github.com/walker0625/k-lingo-ai-server) · XR 한국어 교육 플랫폼의 AI 서버 (6인)

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/k-lingo-dark.svg">
<img src="assets/k-lingo-light.svg" width="100%" alt="학습자의 음성, 필기, 글을 Supervisor가 문법, 맥락, 표현 Agent에 나누고 평가를 거쳐 피드백하는 흐름">
</picture>
</p>

학습자 수준별 LoRA 3종을 모델 하나에 얹어 VRAM을 3분의 1로 줄였습니다.

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/vram-dark.svg">
<img src="assets/vram-light.svg" width="100%" alt="VRAM 사용량: 수준별 모델 3개 15GB, 모델 1개와 LoRA 3종 5GB">
</picture>
</p>

### [K-Trip](https://github.com/walker0625/k-trip-agent-kt) · 외국인을 위한 한국 여행 가이드 Agent (3인)

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/k-trip-dark.svg">
<img src="assets/k-trip-light.svg" width="100%" alt="질문과 사진의 의도를 분류하고 BM25와 벡터로 검색해 재정렬한 뒤 로컬 LLM이 답하는 흐름">
</picture>
</p>

한국어 로컬 LLM(Midm 2.0)으로 만들어 2025 K-Intelligence 해커톤 63개 팀 중 최종 7위에 올랐습니다.

### [Kalantir](https://github.com/walker0625/kalantir-consulting-ai-agent) · 기업 컨설팅 리포트를 보내는 멀티 에이전트 (3인)

<p>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/kalantir-dark.svg">
<img src="assets/kalantir-light.svg" width="100%" alt="DB, 웹, PDF 자료를 모아 벡터로 저장하고 전문가 Agent들이 인터뷰한 뒤 리포트를 작성해 메일로 보내는 흐름">
</picture>
</p>

여러 전문가 역할의 Agent가 동시에 인터뷰하고, 그 결과를 리포트 하나로 종합합니다.

## 프로젝트별로 쓴 기술

| | 멀티 에이전트 라우터 | K-Lingo | K-Trip | Kalantir |
|---|:---:|:---:|:---:|:---:|
| 멀티 에이전트 | ✅ | ✅ | | ✅ |
| LangGraph | ✅ | ✅ | | ✅ |
| 벡터 검색(RAG) | ✅ | ✅ | ✅ | ✅ |
| Hybrid 검색·재정렬 | ✅ | | ✅ | ✅ |
| 로컬 LLM 서빙 | | ✅ | ✅ | |
| LoRA 파인튜닝 | | ✅ | | |
| MCP | | | | ✅ |
| FastAPI | ✅ | ✅ | ✅ | ✅ |

## 기술과 자격

| 분야 | 기술 |
|---|---|
| **Agent·LLM** | LangGraph, MCP, vLLM, Ollama, LoRA |
| **검색·평가** | Hybrid Search, Rerank, Azure AI Search, Databricks Vector Search, MLflow |
| **백엔드** | Python, FastAPI, Java, Spring Boot |
| **인프라** | Databricks, Azure, AWS, Docker |
| **자격** | Databricks Certified Generative AI Engineer Associate, 빅데이터분석기사, 정보처리기사, SQLD |
