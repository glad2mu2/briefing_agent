# ROADMAP.md — 미해결 결정사항 & TODO

본 문서는 진행 전 PM / 사용자 확인이 필요한 결정사항과 향후 작업 항목을 추적합니다.
결정되면 해당 항목은 `CLAUDE.md` / `DESIGN.md`로 이전 후 본 문서에서 제거.

---

## A. 시급 — 구현 시작 전 결정 필요

### A1. 제품 전달 모델: Web SaaS vs Claude Code 에이전트 (지연 결정)
**결정 (2026-04-28)**: 옵션 (c) **백엔드 우선** — Web/Claude Code 어느 옵션에서도 동일하게 필요한 7단계 파이프라인 백엔드를 먼저 구현. 전달 모델 결정은 백엔드 검증 후로 미룸.

영향:
- 명세서 §4 (UI), §5 (편집) 구현 보류
- KPI "MAU 500명" 측정 방법 결정 보류
- 1차 인터페이스: CLI (`python -m src.main`)
- 향후 후보: Claude Code 슬래시 커맨드 래퍼 / Web UI 래퍼

### A2. 유저플로우 재정의
**상태**: 기존 파일 2026-04-28 삭제. A1 본격 결정 후 재작성.

---

## B. 명세서 보완 필요 (기능명세서 기준)

명세서에서 다음 사항이 정의되지 않음:

- [ ] **데이터 보존 기간 정책** — PDF / 기사 캐시 / 생성 PPT의 retention. (CLAUDE.md는 30일 잠정)
- [ ] **사용자 권한 모델** — 현재 단일 `User`만 정의. 팀 공유 / 관리자 권한?
- [ ] **영문 기사 검색 포함 여부** — 포함 시 번역 정책 (DeepL? Claude?)
- [ ] **슬라이드 총 개수 상한** — 현재 "1기사=1슬라이드"만 정의. 10~15장 권장의 강제 여부?
- [ ] **시각 자료 자동 생성 기준** — 어떤 데이터에 어떤 차트? (matplotlib 차트 종류 매핑)
- [ ] **사용자 피드백 수집 메커니즘** — KPI "만족도 4점" 측정 방법
- [ ] **PDF 수집 실패 시 폴백** — KFCC/CERIK 사이트 다운 시 알림 / 수동 업로드 유도?
- [ ] **과거 브리핑 보관 / 비교 기능** — 주간 PPT 누적 보관? 전 주 대비 diff?

---

## C. 기술 결정 (구현하면서 결정)

- [ ] **이슈 dedup 임계치**: 코사인 유사도 0.85 잠정. 첫 운영 후 튜닝.
- [ ] **모델 라우팅**: stage 단위 (Opus/Sonnet/Haiku) 하드코딩 계획. 동적 라우팅 필요시 검토.
- [ ] **OCR 적용 기준**: 어떤 페이지에 pytesseract 돌릴지. 텍스트 추출 실패 임계치?
- [ ] **Playwright 헤드리스 환경**: CI/Linux 배포 시 의존성 (`playwright install --with-deps`).
- [ ] **PPT 템플릿 2개 확보**: 명세서 §3.1 요구. 어디서 확보? 직접 디자인?
- [ ] **한글 폰트 임베딩 절차**: `Pretendard` 또는 `Noto Sans KR`. 라이선스 확인 필요.

---

## D. 구현 우선순위 (옵션 c — 백엔드 우선)

DESIGN.md §5 4-Layer 아키텍처에 따라:

1. **Layer 1 — 결정론 모듈 (진행 중)**:
   - `collectors/pdf_collector.py` — 업로드 검증 ✅, KFCC/CERIK 수집 TODO
   - `extractors/pdf_text.py` — pdfplumber 기본 ✅, pypdf/OCR fallback TODO
2. **Layer 0 — Orchestrator (다음)**:
   - `orchestrator.py`, `state.py`, `main.py` 골격
   - 단계 조율 + 영속화 + 에러 정책 + CLI 엔트리
3. **Layer 2 — 서브에이전트** (가장 핵심):
   - `pdf-issue-extractor` (Opus)
   - `news-researcher`, `article-summarizer`, `fact-checker` (Sonnet, 병렬)
4. **Layer 3 — 메인 LLM 호출**:
   - `llm/classifier.py` (Haiku — 카테고리 라벨링)
   - `llm/layout_chooser.py` (Sonnet — 슬라이드 레이아웃)
5. **Layer 4 — 스킬**:
   - `construction-issue-classifier`, `news-source-whitelist`, `korean-summarization-rules`, `fact-check-checklist`
6. **나머지 Layer 1**: `dedup/cosine_dedup.py`, `composers/pptx_builder.py`, `extractors/article_media.py`
7. **검증 / 출력 / CLI 완성** (Orchestrator [7])
8. **(선택) 래퍼**: Claude Code 슬래시 커맨드 / Web UI — A1 결정 후

---

_업데이트 정책: 항목이 결정되면 `CLAUDE.md` / `DESIGN.md`로 이전 후 본 문서에서 제거._
_마지막 업데이트: 2026-04-28_
