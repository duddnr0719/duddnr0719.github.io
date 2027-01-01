---
weight: 239
title: "Agentic Resource Discovery 1.0과 Banyan — 125,000개 공개 변수를 복제 없이 에이전트에 연결한다"
date: 2027-01-01T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 도구 · 스킬을 찾던 ARD가 1.0으로 안정화되며 OKF · Banyan과 결합해 125,000개 이상 공개 변수를 연결함 !

# 개요
- 무엇 : 워킹그룹의 Agentic Resource Discovery (ARD) 1.0(2026.12.28 스펙)에 맞춰 Hugging Face가 2026.12.30 Banyan 호스팅 · Discover 연합을 공개함.
- 한 줄 정의 : ARD 1.0은 실행 전 도구 · 스킬 · 데이터셋 탐색 프로토콜, Banyan은 125,000개 이상 공개 변수의 OKF 색인 서비스다.
- 원문 : [Agentic Resource Discovery 1.0 and Banyan: Connecting Agents to the World's Open Data](https://huggingface.co/blog/agentic-resource-discovery)

# 그래서 도대체 뭔데 ?
- MCP(도구) · Agent Skills(지침) · A2A(에이전트)는 사전 설치를 가정함. ARD 1.0은 앞단 런타임 탐색을 맡고 미디어 타입으로 **데이터셋**까지 올림.
- Banyan은 테이블 복제 없이 변수 의미 · 단위 · 출처 · API 호출법 · 주의사항만 OKF로 색인, 실시간 수치는 원본 API에서 조회함.
	- 💡 ARD : Microsoft · Google · Hugging Face · GoDaddy 등 참여 오픈 탐색 프로토콜 (Apache 2.0). 실행 런타임 · 중앙 카탈로그 아님.
	- 💡 OKF (Open Knowledge Format) : 스키마 레지스트리 없이 YAML 1.2 · 마크다운으로 데이터 설명 · 출처 · 검증을 적는 포맷 (v0.3).
	- 💡 Banyan : `banyan.neuralweb.dev` 기반 탐색 서비스. `huggingface/banyan-search` Space로 키 없는 원격 MCP · ARD `POST /search` 제공.

# 어떻게 동작하나 ?
1. ARD 1.0의 3가지 축
	- AI Catalog(`ai-catalog.json`) : `urn:air` · 다중 버전 · `trustManifests`
	- JSON-LD(`@context`) : `okf:*` 등 도메인 어휘 부착
	- `POST /search` 연합 : `source` 보존 · 경계별 자격증명 격리
	→ 도구 · 스킬 · 사내 · 공개 데이터를 한 인터페이스로 검색함.

2. OKF 카드와 직접 조회
	- OKF는 `type`만 필수라 `cat` · `git clone`으로 쓰며 `sources` · `generated` · `verified` 분리 · `stale_after` · `Attested Computation`은 선택임.
	- 커넥터 없이 2023년 Apple · 스페인 R&D 비교 시 `search_datasets`가 SEC EDGAR(CIK 10자리 0패딩, 비달력 회계연도는 `frame` 대신 350 ~ 380일 `10-K` / `20-F` `end[:4]` 판독) · World Bank 카드를 줌.
	→ 원본 API로 Apple FY2023 **$29.915B**(2023.09.30 종료) vs 스페인 약 **$24.2B**(GDP $1,619B의 1.49%), 약 **$5.7B** 차이.

3. CPU 서빙과 사내 연합
	- `huggingface/banyan-search`는 CPU Space 한 대로 키 없이 서빙 (`BAAI/bge-small-en-v1.5` · `float16`). `banyan.neuralweb.dev`는 소형 결정 모델 리랭커를 얹되 같은 ARD 1.0 사용.
	- 기업은 웨어하우스 메타데이터로 OKF를 만들어 사내 ARD로 테이블 존재까지 통제하고 Banyan · Discover로 연합함.
	→ 원본 이동 없이 사내 · 공개 데이터를 한 인터페이스로 탐색함.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : MCP 하드코딩 · 컨텍스트 덤프는 확장 한계. 프런티어 모델도 낯선 스키마에서 턴 낭비 (그린란드 썰매개 질문에서 Statistics Greenland `"farm animals"` 헛돌다 `"tourism"` 표 발견). 일반 RAG는 텍스트 조각 반환.
- 이번 방식 : 2026.06 ARD 0.5(`hf discover`)는 MCP · 스킬 · Spaces 중심이었으나 ARD 1.0은 OKF · Banyan으로 데이터셋까지 확장. 로컬 동기화(`banyan-okf`)는 수십만 건(`hosts.txt`) · 브라우저 · 모바일 · 원격 MCP 불가, ARD 1.0으로 랭킹 · 접근 제어 분리.
→ 테이블 코드 · API 규약 암기 · 재학습이 없어 소형 오픈웨이트 모델에서 효과가 더 뚜렷함.

# 숫자로 보면

실시간 Banyan 탐색 비교 (18개 다단계 질문 · 모델당 5회 · 설정당 720회 시도):

| 항목 | 탐색 미제공 | Banyan 탐색 제공 | 변화 | 출처 |
|---|---|---|---|---|
| 평균 소요 시간 (wall time) | 130.8s | 45.9s | -65% | Hugging Face Blog |
| 컨텍스트 + 출력 토큰 (uncached + output) | 41.2k | 18.3k | -56% | Hugging Face Blog |
| 턴 누적 입력 토큰 | 원문 미기재 | 원문 미기재 | -83% | Hugging Face Blog |
| 평균 추론 비용 (탐색 추론 포함) | 4.30¢ | 2.15¢ | -50% | Hugging Face Blog |
| 정확도 (테스트 전 모델) | 원문 미기재 | 동등 이상 | 유지 · 향상 | Hugging Face Blog |

Banyan 카탈로그 (125,000+ 변수):

| 데이터 소스 | 변수 수 | 주요 대상 | 출처 |
|---|---|---|---|
| US Census | 48,299 | 미국 주 · 카운티 | Hugging Face Blog |
| 각국 통계청 (Estonia · Sweden 등) | 20,623 | 해당 국가 | Hugging Face Blog |
| Census business statistics | 15,668 | 미국 산업 | Hugging Face Blog |
| Data Commons | 15,097 | 국가 · 미국 주 · 카운티 | Hugging Face Blog |
| SEC EDGAR | 8,000+ | 상장기업 | Hugging Face Blog |
| Eurostat | 7,559 | 유럽 국가 | Hugging Face Blog |
| NOAA ERDDAP (해양) | 3,438 | 해역 | Hugging Face Blog |
| World Bank | 1,498 | 국가 | Hugging Face Blog |
| UN SDG | 713 | 국가 | Hugging Face Blog |
| Federal Reserve G.17 | 400 | 미국 산업 | Hugging Face Blog |
| US Treasury | 186 | 미국 | Hugging Face Blog |
| 기타 (USGS 광물 · CDC PLACES 등) | 4,218 | 항목별 상이 | Hugging Face Blog |

# 주의할 점 / 한계
- 커버리지 · 미국 편중 : 125,000개는 공개 데이터의 극히 일부(원문 명시). US Census · SEC EDGAR 등 미국 비중이 큼.
- 벤치마크 미공개 : 18개 질문 · 720회 평균만 있고 모델 목록 · 모델별 정확도 · 비교군은 원문 텍스트에 없음.
- 실행 계층 부재 : ARD는 탐색만 맡고 호출 · 인증 · 파싱은 런타임 몫임.
- OKF v0.3 : 1.0 미만이라 breaking change 가능, 영수증 포맷 · attester ABI는 미뤄짐.
- 호스팅 차이 : CPU Space는 벡터 검색만, 리랭커는 `banyan.neuralweb.dev` 쪽 적용. 정밀도 · 지연 차이는 원문에 없음.

# 정리
- ARD 1.0 · OKF · Banyan은 데이터 복제 대신 변수 위치 · API 주의사항을 탐색 계층으로 분리한 구조다.
- 키 없이 `https://huggingface-banyan-search.hf.space/mcp` · `hf discover`로 연결돼 소형 오픈웨이트 에이전트나 사내 · 공개 데이터를 함께 다루는 팀이 볼 만함.

# 참고
- [Agentic Resource Discovery 1.0 and Banyan: Connecting Agents to the World's Open Data](https://huggingface.co/blog/agentic-resource-discovery) — Hugging Face Blog
- [Agentic Resource Discovery Specification](https://agenticresourcediscovery.org/) — AgenticResourceDiscovery.org
- [Open Knowledge Format (OKF) Specification v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) — Open Knowledge Format (GitHub)
- [Agentic Resource Discovery: Let agents search](https://huggingface.co/blog/agentic-resource-discovery-launch) — Hugging Face Blog
- [AI Catalog Specification](https://github.com/Agent-Card/ai-catalog) — Agent-Card (GitHub)
- [huggingface/banyan-search Space](https://huggingface.co/spaces/huggingface/banyan-search) — Hugging Face Spaces
- [huggingface/banyan-okf Bucket](https://huggingface.co/buckets/huggingface/banyan-okf) — Hugging Face Buckets
- [Banyan](https://banyan.neuralweb.dev/) — neuralweb.dev
- [Hugging Face Discover](https://huggingface-hf-discover.hf.space/) — Hugging Face
