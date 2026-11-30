---
weight: 212
title: "OpenAI · Cisco Shirudo — 서명된 eBPF 실드와 TPM 검증으로 리눅스를 무중단 방어한다"
date: 2026-11-30T12:00:00+09:00
categories: ["AI 리포트"]
draft: false
---

> 영구 패치 전까지 엔지니어 · AI 에이전트가 짠 마이크로패치로 리눅스를 무중단 방어하고 TPM으로 상태를 증명하는 런타임 !

# 개요
- 무엇 : OpenAI · Cisco가 2026.11.23 Linux 보안 런타임 Shirudo를 공개함. (BSD-2-Clause, BPF는 BSD · GPL 듀얼)
- 한 줄 정의 : Shirudo는 취약 경로만 eBPF · 앱 바이트코드 실드(upatch)로 무중단 차단하고 서명 검증 · TPM 2.0으로 상태를 증명하는 런타임이다.
- 원문 : [OpenAI and Cisco introduce Shirudo](https://openai.com/index/introducing-shirudo)

# 그래서 도대체 뭔데 ?
- 영구 패치엔 수일 ~ 수주(커널 · 주요 라이브러리는 수개월) 걸리지만 AI 모델의 취약점 탐색 · 악용은 공개 전까지 빨라짐. 익스플로잇과 정상 요청이 같은 Linux 동작을 쓰면 통째로 막다 서비스가 중단될 수 있음.
- Isovalent Tetragon(2022)을 에이전트용으로 재작성함. 정책 언어 대신 에이전트가 **코드**(eBPF · Java 바이트코드)로 실드를 짜고, 운영자 서명 · 커널 검증(BPF) · TPM 2.0으로 신뢰를 확보함.
	- 💡 eBPF : verifier 검증 바이트코드를 실행 중 커널에 올려 무중단 관측 · 차단하는 기술.
	- 💡 upatch : 엔지니어 · 에이전트가 짜는 마이크로패치(BPF · Java).
	- 💡 TPM 2.0 : 하드웨어 무결성 모듈. upatch 이력을 측정 · 서명해 오프라인 증거를 만듦.
	- 💡 ML-DSA-87 : Quickstart의 upatch 로더 · 데이터 서명 알고리즘.

# 어떻게 동작하나 ?
1. 부팅 시 신뢰 경계 고정 (`shirudo init`)
	- `initrd`에서 `dm-verity` 런타임 · 서명된 설정 이미지를 마운트하고 인증서를 `.bpf` 키링에 등록해 `.bpf` · `.dm-verity`를 봉인함.
	- BPF LSM 부착과 TPM 레지스터(NV `0x01818E00`, PCR 9 · 11) 바인딩 후 루트 파일시스템 `init`가 인계받음.
	→ 런타임 권한 없는 `root`의 접근은 `Permission denied`로 막히며 비인가 BPF · 핀 열기는 `Tamper attempts`에 기록됨.
2. 실드 생성 · 서명 · OCI 배포
	- Codex 등 에이전트가 재현 → 완화 지점(eBPF · Java) 평가 → 검증을 반복함.
	- 승인 후 `shirudo-build`가 로더 · 데이터에 서명(Quickstart 기준 ML-DSA-87)해 `.upatch` · `.unload.upatch`를 만들고, CLI가 `.bee`로 OCI에 올림.
	→ 타깃은 원샷 CLI로 pull함. 통제 테스트에선 Codex가 만든 Java 실드를 실행 중 Elasticsearch 9.5.5(`Base64$Decoder.decode0`)에 붙여 Java4Shell을 차단함.
3. 커널 로드 · TPM 검증
	- `shirudo upatch load` 시 커널이 `.bpf` 키링 · verifier로 BPF 로더를 검증 · 실행하고 `shirudo`가 부착 · 아카이브 후 TPM 레지스터를 확장함. 언로드도 서명 · `payload_sha256` 일치가 필요하며 복귀하지 않음.
	- 32바이트 nonce로 `shirudo attest` 실행 시 ECDSA 서명 quote · 레지스터 인증 · 이벤트로그가 나오고, `attest predict` · `verify`로 오프라인 검증함.
	→ 하드웨어 서명 증거로 상태를 확인함.

# 기존이랑 뭐가 다른가 ?
- 이전 방식 : 영구 패치엔 수일 ~ 수주와 재시작이 따르고, 기존 도구에선 에이전트가 콘솔 · 정책 언어에 갇힘.
- 이번 방식 : 에이전트가 eBPF · Java 실드를 짜 승인 · 서명 후 무중단 주입하며, 데몬 없이 LSM · 키링 · TPM 2.0으로 키 없는 `root` 변조를 막음.
→ 사람용 추상화를 덜고 코드를 서명 검증 · eBPF verifier · TPM 측정에 연결했기 때문임.

# 숫자로 보면
| 항목 | 이전 | 이번 | 출처 |
|---|---|---|---|
| 패치 적용 · 중단 | 영구 패치 수일 ~ 수주(커널 · 주요 라이브러리는 수개월), 재시작 필요 | 실행 중 무중단 실드 주입 (Elasticsearch 9.5.5 Java4Shell 테스트) | OpenAI · Isovalent 블로그 |
| Java4Shell 차단 로그 | OpenJDK `Base64$Decoder.decode0` 취약 경로 노출 | 부착(`12:14:43.334Z`) 후 악성 입력(`length=65`, `padding=1`, `remainder=1`) 거부(`12:14:43.356Z`) | Isovalent 블로그 |
| 예시 upatch (`basic.bpf.c`) | — (`fentry/do_nanosleep` 최소 예제) | 8,605B (로더 992B / 124 명령 · ML-DSA-87 서명 4,853B · 데이터 2,400B) | Shirudo Quickstart |
| 언로드 (`basic.unload.upatch`) | — (Quickstart 예시 산출물) | 서명 필수 (로더 1,320B / 165 명령 · 서명 4,853B · 데이터 2,824B · `payload_sha256` 검증) | Shirudo Quickstart |
| 이벤트로그 (테스트 VM) | 부팅 직후 1건 / 1,975B | upatch 1개 로드 후 2건 / 2,311B (언로드 시에도 이전 값으로 복귀 안 됨) | Shirudo Quickstart |
| 상주 데몬 | — | 없음 (타깃 · 운영자 모두 원샷 CLI) | Isovalent 블로그 |
| 테스트 VM 사양 | — | 4 CPUs · 4G · 커널 `7.3.0-bpf-next+` · `swtpm` | Shirudo Quickstart |

# 주의할 점 / 한계
- **pre-release · 커스텀 커널** : 프로덕션엔 signed-loader ABI · Shirudo 패치 커널 · TPM 2.0 필요. 빌드엔 LLVM 23(BPF) · OpenSSL 3.5+ · libcurl 7.75+ · `tss2-esys` 4.0+, 실행엔 `ulimit -l unlimited`가 필요함.
- **아키텍처 편차** : `x86-64`만 CI 전체 티어 실행, `arm64`는 호스트 테스트 · VM 부팅 수준, `riscv64`는 검증 대기 중임.
- **Java 검증 · 부착** : BPF는 커널, Java upatch는 유저스페이스 검증임. README는 JVM 시작 시 로드를 적었으나 데모는 Elasticsearch 9.5.5에 `Attach Listener`로 부착함.
- **VM · 실운영 차이** : QEMU VM은 통합 커널 이미지(UKI)가 아니라 PCR 11이 빠짐. 실운영엔 attestation key 피닝과 `--expect-config-root` · `--expect-config-pcr`이 필요함.
- **임시 방어 · 조건** : 영구 패치 대체용이 아님. Java4Shell은 자체 통제 테스트, `basic.upatch`는 빈 예제라 툴체인 · 경로에 따라 크기가 다름.
- **아직 확인 안 된 것** : CPU · 메모리 · 지연 오버헤드, 실드 생성 성공률 · 오탐률, 대규모 OCI 확장성은 원문에 없음.

# 정리
- Tetragon 계보 eBPF 보안을 에이전트 코드 중심으로 재설계하고 서명 로더 · 봉인 키링 · TPM 2.0 오프라인 검증을 오픈소스로 연 점이 새로움.
- 커널 패치가 필요한 pre-release지만 패치 주기가 긴 Linux · 엣지 기기나 컨테이너 · Kubernetes · LLM 에이전트 정책 강제 팀이라면 볼 만함.

# 참고
- [OpenAI and Cisco introduce Shirudo](https://openai.com/index/introducing-shirudo) — OpenAI Blog
- [Cisco and OpenAI introduce Shirudo](https://isovalent.com/blog/post/cisco-openai-shirudo/) — Cisco Isovalent Blog
- [shirudo-dev/shirudo](https://github.com/shirudo-dev/shirudo) — GitHub
- [Quickstart · shirudo docs](https://docs.shirudo.dev/start/quickstart.html) — Shirudo Documentation
