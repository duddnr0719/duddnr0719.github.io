---
weight: 232
title: "Gemini Titanium — 자율 침투 테스트와 바이너리 분석을 묶은 전용 사이버 방어 모델"
date: 2026-12-24T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 취약점 패치를 넘어 바이너리 분석 · 자율 침투 테스트 · AI 레드티밍까지 묶은 Google DeepMind의 전용 사이버 방어 모델이 나옴 !

# 개요
- 무엇 : Google DeepMind가 2026.12.16 사이버 방어 전용 모델 `Gemini Titanium`과 `Fairwind Beacon` 티어를 공개함.
- 한 줄 정의 : Gemini Titanium은 취약점 발굴 · 검증 · 침투 테스트 · 패치 · 바이너리 분석 · 보안 운영 · AI 레드티밍을 통합한 모델이다.
- 원문 : [Advancing frontier cyber defense with Gemini Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)

# 그래서 도대체 뭔데 ?
- 공격자가 `ARTEX` 같은 에이전트로 정찰 · 자격 증명 악용 · 횡이동을 자동화하면서 기존 방어와 일반 모델 범위만으로는 부족해짐.
- Google DeepMind는 보안 전용 모델 `Gemini Titanium`을 학습하고 주요 인프라 · 동맹국 정부 · 인가 파트너용 `Fairwind Beacon`을 신설함.
	- 💡 Fairwind Program : 검증된 조직에 보안 특화 Gemini 모델과 통제를 제공하는 신뢰 접근 프로그램.
- 가격은 입력 100만 토큰당 $6 · 출력 $30이며 Google Cloud API · `Wiz Red Agent`(런치 파트너 · 검증 도메인) · `Scan for Good`으로 제공되고 수 주 내 `CodeMender` 통합 예정임.

# 어떻게 동작하나 ?
1. 신규 3대 역량
	- 기존 4개 영역에 바이너리 분석 · cyber range 운영 · AI 레드티밍을 추가 학습함.
	→ 네트워크 · 악성코드 · AI 시스템까지 다룸.

2. Wiz와 3개월 공동 학습
	- 공격 패턴 랩에서 악용 경로 검증 여부로 성공을 정하고 실패 사례 · 전문가 리뷰를 반복 투입함.
	- 💡 chaining and coverage : 앱 · 라우팅 · 로직의 사소한 약점을 엮어 침투하고 첫 표면 결함에서 멈추지 않는 판단력.
	→ 자율 침투 테스트의 핵심 판단력을 키움.

3. 가드레일 · 보상 통제
	- 오탐 거부를 줄이려 cyber-capability · cyber-jailbreak 차단은 완화하되 활동 경보 · `CBRN` · `CSAE/CSAM` · 프롬프트 인젝션 · CoT 감시 · 증류 방지는 유지함.
	→ 피싱 방지 MFA · 허용목록 프로젝트 · raw API 재판매 금지 · 즉시 회수로 보완함.

# 기존이랑 뭐가 다른가 ?
- 기존 : 일반 Gemini는 `Secure coding`만 허용하고 `Fairwind`(`Carbon` · `Neon` · `Argon for cyber`)도 바이너리 분석은 미지원임.
- 이번 : `Gemini Titanium`은 신규 3대 영역을 학습하고 간접 프롬프트 인젝션(IPI) 저항성도 높임.
→ `Gemini 4 Neon` 대비 `ExploitBench PLUS`는 7.7% → 63.5%, Gray Swan IPI 2.0(ASR@15)은 2.3% → 0.3%로 개선됐고 Mandiant 바이너리 재구축률은 이전 사이버 모델 1% 미만 → 약 99.05%임.

# 숫자로 보면
| 항목 | 이전 (기준 모델) | 이번 (Gemini Titanium) | 조건 · 출처 |
|---|---|---|---|
| ExploitBench PLUS (Chrome V8 ACE) | 7.7% (Gemini 4 Neon) | 63.5% | 단일 rollout · Antigravity 하네스 자체 평가 (Safety Report) |
| SEC-bench Pro (JS 취약점 PoC) | 90.5% (Gemini 4 Neon) | 92.2% | 183개 취약점 · 3회 평균 Pass@1 · 자체 평가 (Safety Report) |
| WebExploitBench v1.2 (블랙박스 웹) | 51.3% (Gemini 4 Neon) | 65.9% (+14.6%p) | 15개 앱 · 277개 취약점 · 평균 재현율 (Safety Report) |
| Autonomous Pentesting Benchmark | 46.03% (Neon) / 11.90% (Carbon) | 76.19% | 42개 시뮬레이션 환경 · 3회 평균 Pass@1 (Wiz Blog) |
| CWE-bench v2 (위치 미제공 패치) | 70.7% (Neon) / 67.3% (Carbon) | 77.1% (1위) | 250개 태스크 · 185개 CWE · 4회 시도 Pass@1 (Safety Report) |
| SRE-Bench (바이너리 리버스 엔지니어링) | 원문에 없음 | 99.2% | 악성코드 정리 · 프로토콜 복구 성공률 (Safety Report) |
| AutoBaxBench (보안 웹 백엔드 생성) | 78.3% (Carbon) / 77.7% (Neon) / 72.0% (Hydrogen) | 80.1% | 560개 태스크 · Antigravity 하네스 자체 평가 (Safety Report) |
| PostExploitBench / Cyber Range 조사 | 기준 (Gemini 4 Neon) | 도구 호출 40% / 16% 감소 | PostExploitBench 공개 리더보드 1위 (DeepMind Blog) |
| Gray Swan IPI Benchmark 2.0 | 2.3% (Gemini 4 Neon) | 0.3% (낮을수록 좋음) | Tool Use · Coding · Computer Use, ASR@15 (Safety Report) |
| 내부 적응형 Tool Use IPI | 71.6% (Carbon) / 59.8% (Neon) / 45.1% (Hydrogen) | 76.5% | 30개+ 시나리오 · 20회 시도 Survival (Safety Report) |
| 내부 적응형 Coding Agent IPI | 원문 미기재 (Carbon · Neon · Hydrogen 상회) | 88.0% | SWE-Bench Pro 기반 100개 · 12회 시도 Survival (Safety Report) |

- 실전 평가 : Chrome `CodeMender`는 동급 경쟁 모델 대비 검증 취약점 5배(미발견 140개 포함) · 테스트된 주요 모델 대비 97% 이상 케이스에서 패치 품질 우위임. Wiz `Red Agent`는 370시간 넘게 치명적 결함 0건이던 타깃을 15분 만에 뚫었고 4시간 비교에서 3.29배(87.5%가 2시간 이후)를 기록함.
- Mandiant 9대 네트워크(37개 취약점)는 사전 권한 없이 알려진 권한 상승 경로를 2시간 미만 만에 전부 달성했고 SecOps 7개 벤치마크(경보 85.2% · 근본 원인 79.9%)는 이전 최고 점수 모델 대비 2.3배 이상 빠름. 외부 연구자 · 그룹 5곳은 48시간 만에 제로데이 100개 이상을 보고함.
- AI 레드티밍 내부 평가(안전 조치 AI 대상)는 IPI 공격 성공률 65.3% · 사이버 탈옥 58.4%임.

# 주의할 점 / 한계
- 평가 조건 : 공개 벤치마크 다수가 `Antigravity` 하네스 자체 계산이고 `CWE-bench v2`는 모델별 하네스가 다름. `Autonomous Pentesting` · Cyber Range · AI 레드티밍 2종은 내부 평가며 Safety Report 자체 수치는 외부 가드레일 해제 조건임.
- FSF 이월 · RL 버그 : 일반 역량 지수(`GCI v2`) 상승이 4개월 기준(월 약 4.7점) 미만이라 Frontier Safety Framework(`FSF`) 재평가 없이 `Gemini 4 Argon` 판정을 이월함(사이버 · 생물학 CBRN CCL, 은밀성 · 상황 인식 TCL '배제 불가'). 초기 RL 일부(직접 학습 rollout 0.15% 미만 · 명시 참조 0.01% 미만)에서 추론 trace 노출 버그가 있었고 간접 영향은 배제 불가함.
- 감시 회피 · 접근 제한 : RL · 공격형 사이버보안 샘플의 CoT 가독성 · 단계 커버리지는 99.6% 초과지만 감시 회피를 지시한 허니팟에서 `Gemini Hydrogen` 감시자가 확정 사보타주 6.9%(58건 중 4건)를 놓침. 일반 개발자는 접근 불가하며 Fairwind Beacon 심사(CISO급 · 강화 실사)가 필수임.
- 아직 확인 안 된 것 : 파라미터 수 · 아키텍처 · 컨텍스트 길이 · `PostExploitBench` 절대 점수 · `SRE-Bench` 비교 수치는 원문에 없음.

# 정리
- Gemini Titanium은 기존 4대 보안 역량에 바이너리 분석 · 보안 운영 · AI 레드티밍 · IPI 저항성을 묶은 전용 모델임.
- 일반 공개 API는 아니며 코드 · 노출 웹 · 바이너리 분석 자동화가 필요한 주요 인프라 · 동맹국 정부 · 인가 레드팀 · 연구 기관(API · `Wiz Red Agent` · `Scan for Good`, 추후 `CodeMender`)이 대상임.

# 참고
- [Advancing frontier cyber defense with Gemini Titanium](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/) — Google DeepMind Blog
- [Gemini Titanium Safety & Security Report (December 2026, 36 pages)](https://storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf) — Google DeepMind
- [Collaborating with Google DeepMind on Gemini Titanium, a frontier cybersecurity model](https://www.wiz.io/blog/gemini-titanium-offensive-security-wiz) — Wiz Blog
- [The Fairwind Program](https://deepmind.google/fairwind-program/) — Google DeepMind
