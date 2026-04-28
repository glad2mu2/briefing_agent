# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **건설업 주간 브리핑 PPT 자동 생성 솔루션** — 매 세션 자동 로드되는 프로젝트 메모리.
> 이 문서의 규칙은 **모든 서브에이전트와 스킬에 우선합니다**.

---

## 0. 현재 상태 (Status)

**스캐폴딩 + 4-Layer 설계 검증 완료.** Layer 1 Python 모듈 구현 진행 중.

레포지토리 파일:
- `CLAUDE.md` (이 문서)
- `DESIGN.md` — 4-Layer 아키텍처 (Orchestrator + 결정론 모듈 + 서브에이전트 + 메인 LLM 호출 + 스킬)
- `ROADMAP.md` — 미해결 결정사항 + 구현 우선순위
- `건설업 주간 브리핑 PPT 자동 생성 솔루션_기능명세서_2026-04-27.md`
- `pyproject.toml`, `.gitignore`, `.env.example`
- `src/config.py`, `src/collectors/pdf_collector.py`, `src/extractors/pdf_text.py` (Layer 1 시작)
- `tests/test_pdf_collector.py`, `tests/test_pdf_text.py`

미존재 (계획 중): Layer 0 (Orchestrator + state), Layer 2 서브에이전트, Layer 3 LLM 호출 모듈, Layer 4 스킬.

다음 단계: Orchestrator 골격 → Layer 2 첫 서브에이전트 (`pdf-issue-extractor`) 순.

---

## 1. 프로젝트 정체성

**한 줄 정의**: 건설업 관련 PDF(KFCC/CERIK 등) 및 사용자 업로드 자료를 분석하여 주간 경영 브리핑용 PPT를 자동 생성하는 멀티 에이전트 솔루션.

- **사용자**: 건설사 기획팀 / 경영지원팀의 보고서 작성 담당자
- **산출물**: 기사별 1페이지 슬라이드로 구성된 `.pptx` (10~15장 권장)
- **언어 / 모델**: Python 3.11+ / Opus 4.7(분석·추론) + Sonnet 4.6(수집·요약·생성) 혼용

---

## 2. 1차 진실 공급원

코드 결정 시 다음 순서로 참조:

1. **기능명세서** (`...기능명세서_2026-04-27.md`) — 요구사항, 수용 기준
2. **`DESIGN.md`** — 기술 청사진 (디렉토리, 에이전트 카탈로그, 7단계 파이프라인, 명령어)
3. **`ROADMAP.md`** — 미해결 결정사항 / TODO

명세서와 코드 / CLAUDE.md가 충돌하면 **명세서가 우선**. 충돌 발견 시 사용자에게 확인.

---

## 3. 절대 규칙 — 보안 / 저작권 / 데이터

### 🚫 금지 사항

1. **뉴스 기사 본문 전체 복제 금지**. 200자 이내 요약 + 원문 URL만 허용.
2. **이미지 무단 사용 금지**. 출처 명시 없는 기사 이미지 슬라이드 삽입 금지. 대안: 출처 표기 + thumbnail, 또는 직접 차트 생성.
3. **API 키 / 인증 정보 하드코딩 금지**. 반드시 환경변수 또는 `.env` (gitignore).
4. **사용자 업로드 PDF의 외부 전송 금지**. 로컬 처리만.
5. `data/output/` 외부 디렉토리에 PPT 생성 금지.

### ✅ 필수 준수 사항

- 모든 슬라이드에 **출처(매체명) + 원문 URL** 표기.
- 기사 검색은 **신뢰도 화이트리스트 우선** (§4).
- 요약 생성 후 **원문 대조 검증** 단계 거치기 (사실 왜곡 방지).
- 처리 후 30일 경과 PDF / 기사 캐시는 자동 정리 대상.

---

## 4. 도메인 지식 — 건설업 정보 출처

### 신뢰도 화이트리스트 (검색 우선순위)

**1순위 — 공공/협회/연구원**
- KFCC (한국건설기술연구원): https://www.kfcc.or.kr
- CERIK (한국건설산업연구원): https://www.cerik.re.kr
- 국토교통부 보도자료: https://www.molit.go.kr
- 대한건설협회: https://www.cak.or.kr

**2순위 — 건설 전문지**
- 건설경제신문: https://www.cnews.co.kr
- 매일건설신문: https://www.mcnews.co.kr
- 대한경제: https://www.dnews.co.kr

**3순위 — 종합 일간지 경제/건설 섹션**
- 한국경제, 매일경제, 서울경제, 조선비즈

### 이슈 분류 카테고리 (7종)

분류기는 다음 중 하나 이상으로 라벨링:
- `cost` — 원자재가, 자재값, 인건비 변동
- `orders` — 수주, 신규 계약, 입찰
- `safety` — 안전사고, 중대재해처벌법 관련
- `tech` — 스마트건설, 모듈러, BIM, AI 도입
- `labor` — 인력 수급, 외국인력, 고령화
- `regulation` — 정부 정책, 법령 개정, 인허가
- `market` — 시장 동향, 부동산, 주택

---

## 5. 알려진 함정 (Gotchas)

구현 전 반드시 인지:

1. **PDF 인코딩**: KFCC PDF는 일부 페이지가 EUC-KR 임베딩. `pdfplumber` 사용 시 인코딩 fallback 로직 필수.
2. **CERIK 동적 렌더링**: React 기반이라 `httpx` 단독으로 PDF 링크 못 잡음. `playwright` 사용 필수.
3. **python-pptx 한글 폰트**: 기본 미지원. 템플릿에 `Pretendard` 또는 `Noto Sans KR` 사전 임베딩 필요.
4. **뉴스 사이트 봇 차단**: User-Agent 헤더 명시 + 요청 간 1초 이상 sleep 권장.
5. **OPUS 비용**: 단순 요약 / 분류는 Sonnet, 핵심 인사이트 도출에만 Opus.
6. **서브에이전트 prompt 길이**: Windows에서 8191자 초과 시 실패. 긴 컨텍스트는 파일로 저장하고 경로만 전달.

---

## 6. 한국어 / 인코딩 처리

- **요약 길이는 "글자 수"** (영어 word count 아님). `len(text)` 기준 200자.
- 한국어 형태소 분석 필요 시 `kiwipiepy` 사용 (KoNLPy보다 가볍고 정확).
- 모든 파일 입출력 인코딩은 **UTF-8**.
- **응답 / 사용자 메시지는 한국어**, 코드 / 주석 / 커밋 메시지는 영어.

---

## 7. 코드 컨벤션 (구현 시 적용)

### 스타일
- **타입 힌트 필수**: 모든 함수 시그니처. `mypy --strict` 통과.
- **docstring**: Google 스타일 (Args, Returns, Raises).
- **로깅**: `print()` 금지. 표준 `logging` 모듈 사용.
- **에러 처리**: 외부 API / 네트워크는 `try/except` + 재시도 (`tenacity` 권장).
- **비동기**: I/O 바운드 (PDF / 뉴스 수집)는 `async/await`.

### 파일명
- Python 모듈: `snake_case.py`
- 생성 PPT: `briefing_YYYYMMDD_v{version}.pptx`
- 수집 PDF: `{source}_{YYYYMMDD}_{original_name}.pdf`

### 서브에이전트 사용 (구현 후 적용)
- **컨텍스트 격리가 필요할 때만** 사용. 단순 작업은 메인에서.
- prompt에 **모든 필요 정보 명시** (파일 경로, URL, 출력 위치). 부모 컨텍스트 안 보임.
- 서브에이전트가 자신의 서브에이전트를 spawn 할 수 없음 (SDK 제약).
- 병렬 권장: 다중 PDF 분석, N개 이슈의 뉴스 검색, 슬라이드 검증.

---

## 8. 작업 시 행동 지침

- **계획 먼저, 코드 나중**: 복잡한 작업은 plan mode (`/plan`)로 시작.
- **컨텍스트 50% 도달 시 `/compact` 수동 실행**.
- **작업 완료 = 테스트 통과**. "코드 작성 완료"는 테스트 통과 후에만 보고.
- **수정 범위 최소화**: 무관한 파일 건드리지 않기. 리팩터링은 명시적 요청 시에만.
- **불확실하면 사용자에게 질문**. 추측 금지.
- **모든 파일 수정 전 현재 상태 확인** (특히 명세서 / 추후 `templates/`, `data/`).
- **`templates/`, `data/pdfs/` 파일은 수정 / 삭제 금지**. 새 파일 추가만 허용.

---

_문서 정책: 코드가 추가되면 본 문서는 "현재 진실"만 담도록 진화. 청사진은 `DESIGN.md`로, 미해결 결정은 `ROADMAP.md`로._
_마지막 업데이트: 2026-04-28_
