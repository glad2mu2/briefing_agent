# DESIGN.md — 기술 청사진

본 문서는 `CLAUDE.md`에서 분리된 구현 청사진입니다.
코드가 작성되면서 결정이 굳어지면 해당 항목은 `CLAUDE.md`로 승격되거나, 코드 자체로 자명해지면 본 문서에서 제거됩니다.

> ⚠️ Layer 1 일부 모듈만 스캐폴딩 단계. Layer 0 / 2 / 3 / 4는 설계 확정, 구현 대기.

---

## 1. 기술 스택

- **언어**: Python 3.11+
- **패키지 관리**: uv (또는 pip + venv)
- **에이전트 런타임**: Claude Code (Claude Agent SDK 기반)
- **모델**: Opus 4.7 (이슈 추출), Sonnet 4.6 (검색·요약·검증·레이아웃), Haiku 4.5 (단순 분류)
- **PDF 처리**: pdfplumber (텍스트), pypdf (fallback), pdf2image + pytesseract (OCR)
- **웹 수집**: httpx, beautifulsoup4, playwright (CERIK 동적 페이지)
- **PPT 생성**: python-pptx + Anthropic 공식 `pptx` 스킬
- **시각 자료**: matplotlib, pandas
- **한국어 처리**: kiwipiepy
- **재시도**: tenacity
- **테스트**: pytest, pytest-asyncio, pytest-cov, pytest-httpx, respx
- **린트 / 타입**: ruff, mypy

---

## 2. 디렉토리 계획

```
src/
  orchestrator.py       # Layer 0 — Lead. 7단계 조율 + 에러 정책
  state.py              # Layer 0 — 단계별 산출물 영속화 (재개 가능)
  main.py               # CLI 엔트리포인트 → orchestrator 호출
  config.py             # 화이트리스트, 카테고리, 임계치 등 상수
  collectors/           # Layer 1 — PDF 수집
    pdf_collector.py    #   업로드 검증 + KFCC/CERIK 수집
  extractors/           # Layer 1 — 결정론 추출
    pdf_text.py         #   pdfplumber 텍스트 추출
    article_media.py    #   HTML에서 이미지/표 추출
  dedup/                # Layer 1
    cosine_dedup.py     #   이슈 유사도 dedup
  composers/            # Layer 1
    pptx_builder.py     #   python-pptx 래퍼
  agents/               # Layer 2 — 서브에이전트 spawn 헬퍼
    pdf_issue_extractor.py
    news_researcher.py
    article_summarizer.py
    fact_checker.py
  llm/                  # Layer 3 — 메인 컨텍스트 LLM 호출
    classifier.py       #   Haiku — 카테고리 라벨링
    layout_chooser.py   #   Sonnet — 슬라이드 레이아웃 결정

.claude/skills/         # Layer 4 — 스킬 (구현 후 생성)
  construction-issue-classifier.md
  news-source-whitelist.md
  korean-summarization-rules.md
  fact-check-checklist.md

data/pdfs/              # 수집/업로드 원본 PDF (수정 금지)
data/extracted/         # PDF → JSON
data/articles/          # 뉴스 기사 캐시
data/output/            # 최종 .pptx
templates/              # PPT 템플릿 (수정 금지, 복사 후 사용)
tests/fixtures/         # 샘플 PDF (저작권 OK 자료만)
```

`data/pdfs/`와 `templates/`는 **수정/삭제 금지**.

---

## 3. 명령어

### 개발 (스캐폴딩 후)

```bash
uv sync
pytest tests/test_pdf_collector.py -v
pytest --cov=src --cov-report=term-missing
ruff check src/ tests/
ruff format src/ tests/
mypy src/
```

### 실행 (Orchestrator 구현 후)

```bash
# CLI (1차 전달 형태)
python -m src.main \
  --upload-dir ./uploads \
  --output ./data/output/briefing_$(date +%Y%m%d).pptx

# Claude Code 슬래시 커맨드 (향후 래퍼)
/weekly-briefing
```

---

## 4. 7단계 파이프라인 (메커니즘 명시)

매주 브리핑 생성 시 **반드시 이 순서**. Orchestrator (§5.0)가 각 단계를 호출.

| 단계 | 작업 | 메커니즘 (Layer) | 모델 |
|---|---|---|---|
| [1] PDF 수집 | KFCC/CERIK 다운로드 + 업로드 검증 | Layer 1 (Python) | — |
| [2] 텍스트 추출 | pdfplumber → 필요 시 pypdf/OCR | Layer 1 (Python) | — |
| [3] 이슈 추출 | PDF 본문 → 핵심 이슈 리스트 | Layer 2 (서브에이전트, N 병렬) | Opus |
| [4a] 분류 | 이슈 → 7개 카테고리 라벨 | Layer 3 (메인 LLM 호출) | Haiku |
| [4b] Dedup | 코사인 유사도 0.85 이상 병합 | Layer 1 (Python) | — |
| [5] 뉴스 검색 | 이슈별 화이트리스트 검색 + 메타데이터 | Layer 2 (서브에이전트, N 병렬) | Sonnet |
| [6a] 요약 | 본문 → 200자 요약 | Layer 2 (서브에이전트, N 병렬) | Sonnet |
| [6b] 사실 검증 | 요약 vs 원문 대조 | Layer 2 (서브에이전트, N 병렬) | Sonnet |
| [6c] 이미지 추출 | HTML → 이미지/표 | Layer 1 (Python) | — |
| [7a] 레이아웃 결정 | 슬라이드별 레이아웃 선택 | Layer 3 (메인 LLM 호출) | Sonnet |
| [7b] PPT 조립 | python-pptx + 템플릿 + pptx 스킬 | Layer 1 (Python) + 스킬 | — |
| [7c] 검증 & 출력 | 메타 4종 누락 확인 + 파일 저장 | Layer 0 (Orchestrator) | — |

**각 단계 실패 시 다음 단계로 자동 진행 금지** (CLAUDE.md §3). Orchestrator가 사용자에게 보고 후 결정.

---

## 5. 4-Layer 아키텍처

```
┌─────────────────────────────────────────────────────┐
│ Layer 0 — Orchestrator (Lead, Python)               │
│   src/orchestrator.py  +  src/state.py              │
└──────────────────────┬──────────────────────────────┘
                       │ 위임
       ┌───────────────┼───────────────┐
       ↓               ↓               ↓
┌──────────────┬──────────────┬─────────────────┐
│ Layer 1      │ Layer 2      │ Layer 3         │
│ Python 모듈   │ 서브에이전트  │ 메인 LLM 호출   │
│ (결정론)      │ (격리+병렬)   │ (격리 불필요)   │
└──────┬───────┴──────┬───────┴────────┬────────┘
       │              │ 로드            │ 로드
       └──────────────┴────────┬────────┘
                               ↓
┌─────────────────────────────────────────────────┐
│ Layer 4 — 스킬 (지식 패킷)                       │
└─────────────────────────────────────────────────┘
```

### §5.0 Layer 0 — Orchestrator (Lead)

**파일**: `src/orchestrator.py`, `src/state.py`, `src/main.py`

**책임**:
1. 7단계 순서 제어 — 각 단계 실패 시 자동 진행 금지
2. 병렬 spawn 관리 — `pdf-issue-extractor`, `news-researcher`, `article-summarizer`, `fact-checker`를 N개 `asyncio.gather`
3. 상태 영속화 — 단계별 산출물을 `data/extracted/`, `data/articles/`에 JSON 저장 → 중간 실패 시 재개
4. 에러 정책 — 부분 실패(N개 중 일부 fail) 시 사용자 보고 후 진행 여부 확인
5. 메트릭 — 단계별 시간, 토큰 사용량, 비용 추적
6. 사용자 보고 인터페이스 — 통일 형식

**책임 외**:
- LLM 추론 (Layer 2/3에 위임)
- 결정론 작업 (Layer 1에 위임)

**제약**: Lead는 서브에이전트가 아닌 **Python 모듈**. (SDK 제약: 서브에이전트는 자기 자신의 서브에이전트를 spawn 할 수 없음.)

### §5.1 Layer 1 — 결정론 Python 모듈

| 모듈 | 역할 |
|---|---|
| `collectors/pdf_collector.py` | KFCC/CERIK 다운로드, 업로드 검증 (size, MIME, magic) |
| `extractors/pdf_text.py` | pdfplumber 텍스트 추출 + pypdf/OCR fallback |
| `extractors/article_media.py` | HTML에서 이미지/표 추출 |
| `dedup/cosine_dedup.py` | 코사인 유사도 0.85 이상 dedup |
| `composers/pptx_builder.py` | python-pptx 래퍼 (템플릿 클론 + 슬라이드 추가) |

### §5.2 Layer 2 — 서브에이전트 (격리 + 병렬)

| 에이전트 | 입력 | 출력 | 모델 | 정당화 |
|---|---|---|---|---|
| `pdf-issue-extractor` | PDF 추출 텍스트 (큼) | 이슈 리스트 | Opus | 컨텍스트 큼 |
| `news-researcher` | 이슈 1개 | 기사 메타 + 본문 N개 | Sonnet | HTML 큼 + N 병렬 |
| `article-summarizer` | 기사 본문 | 200자 요약 | Sonnet | 본문 큼 + N 병렬 |
| `fact-checker` | 요약 + 원문 | 검증 결과 (pass/fail + 이유) | Sonnet | 보안 정책 §3 독립 검증 + N 병렬 |

**원칙**:
- 컨텍스트 격리 또는 병렬 spawn이 정당화될 때만 사용
- prompt에 **모든 필요 정보 명시** (파일 경로, URL, 출력 위치)
- 서브에이전트는 자기 자신의 서브에이전트를 spawn 불가

### §5.3 Layer 3 — 메인 LLM 호출

격리 불필요한 짧은 추론. Orchestrator가 직접 SDK 호출.

| 모듈 | 역할 | 모델 |
|---|---|---|
| `llm/classifier.py` | 이슈 → 7카테고리 라벨 매핑 | Haiku |
| `llm/layout_chooser.py` | 기사 데이터 → 슬라이드 레이아웃 선택 | Sonnet |

### §5.4 Layer 4 — 스킬 (지식 패킷)

`.claude/skills/` 하위 마크다운. 위 에이전트 / 메인 LLM 호출이 필요 시 로드.

| 스킬 | 사용처 |
|---|---|
| `construction-issue-classifier.md` | `pdf-issue-extractor`, `llm/classifier.py` |
| `news-source-whitelist.md` | `news-researcher` |
| `korean-summarization-rules.md` | `article-summarizer` |
| `fact-check-checklist.md` | `fact-checker` |
| `/mnt/skills/public/pptx/SKILL.md` | `composers/pptx_builder.py` |

---

## 6. 데이터 흐름

```
[사용자 입력]
   URLs / uploads
        │
        ▼
┌───────────────────────────────────────────────────┐
│ Orchestrator (Layer 0)                            │
│  단계별 호출 + 영속화 + 에러 처리                  │
└─────┬─────────────────────────────────────────────┘
      │
      ├─[1]─→ pdf_collector ──→ data/pdfs/{src}_{date}_*.pdf
      │
      ├─[2]─→ pdf_text ──→ in-memory ExtractedPDF
      │
      ├─[3]─→ pdf-issue-extractor (× N 병렬, Opus)
      │            ↓
      │       data/extracted/{name}.json
      │
      ├─[4a/b]─→ classifier (Haiku) + cosine_dedup ──→ 통합 이슈 리스트
      │
      ├─[5]─→ news-researcher (× N 병렬, Sonnet)
      │            ↓
      │       data/articles/{issue_id}/*.json
      │
      ├─[6a/b/c]─→ article-summarizer + fact-checker + article_media (× N 병렬)
      │
      ├─[7a/b]─→ layout_chooser + pptx_builder (+ pptx 스킬)
      │
      └─[7c]─→ data/output/briefing_YYYYMMDD_v{v}.pptx
                       + 사용자에게 present_files
```

---

## 7. 테스트 정책 (구현 시 적용)

- **PR 머지 전 필수**: `pytest --cov=src` 커버리지 70% 이상.
- **Layer 1 (결정론)**: 단위 테스트로 100% 커버 목표. 외부 의존 mock.
- **Layer 2 (서브에이전트)**: 통합 테스트 1개씩, 실제 샘플 PDF / 고정 응답 사용.
- **Layer 0 (Orchestrator)**: 단계 호출 순서 + 에러 정책 시나리오 테스트.
- **외부 API 호출**: `pytest-httpx`, `respx`로 mock.
- **샘플 데이터**: `tests/fixtures/` 에 KFCC/CERIK 샘플 PDF 1~2개 (저작권 OK 자료만).

---

_본 문서는 코드 작성 진척에 따라 짧아져야 합니다._
_마지막 업데이트: 2026-04-28_
