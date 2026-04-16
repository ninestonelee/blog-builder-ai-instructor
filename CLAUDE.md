# 블로그 빌더 — AI 강사 버전

AI 강사/온라인 교육 크리에이터를 위한 네이버 블로그 자동화 도구입니다.
블로그 글이 자동으로 강의 모듈과 연결되어, 콘텐츠 마케팅 → 수강 유입 파이프라인을 구축합니다.

---

## 처음 사용한다면 — `/setup` 부터

```
/setup
```

5분 인터뷰(8질문)로 시스템 설정. **Q5(자격)와 Q8(강의 목록)이 특히 중요합니다.**

이후:
- `/blog-new "키워드"` → 교육 구조 블로그 글
- `/blog-to-course <폴더>` → 강의 연결 + 랜딩카피 + 뉴스레터

**Phase 1 (5분, 필수)** → `/setup`
**Phase 2 (10분, 권장)** → `/setup-tone` (교육적 문체 학습)
**Phase 3 (15분, 선택)** → `/setup-domain` (교육 분야별 키워드뱅크)

---

## 프로젝트 구조

```
ai-instructor/
├── CLAUDE.md
├── knowledge/          # 브랜드 정보 + 강의 모듈 매핑
├── scripts/            # 리서치·이미지·품질검사
├── templates/          # 이미지 HTML 템플릿
├── keyword-bank/       # 교육·FAQ·트렌드 키워드
├── output/             # 생성 결과물 (blog + course/)
└── .claude/
    ├── commands/       # 9개 (원본 8 + /blog-to-course)
    └── agents/         # 6개 (원본 4 + course-linker + claim-verifier)
```

---

## 사용법

```
/blog-new "프롬프트 엔지니어링"
/blog-to-course output/2026-04-16_프롬프트엔지니어링
```

---

## 실행 파이프라인

### STEP 1: 키워드 리서치
네이버 API + 수강생 FAQ 매칭 + 강의 모듈 연관 분석.

### STEP 2: 콘텐츠 생성

**사전 로드:**
1. `knowledge/brand-facts.md` — SSoT (자격/경력/수강생 수치)
2. `knowledge/tone-samples/real-blog-posts.txt`
3. `knowledge/banned-words.json` — 교육업 금칙어 포함
4. `knowledge/course-modules.md` — 강의 매핑

**교육 글 구조:**
- 도입부 4줄: 문제 → "나도 그랬다" → 자격 → 얻을 것
- 본문 5단계:
  1. **학습 목표** — "이 글을 읽으면 ~할 수 있습니다"
  2. **WHY** — 왜 중요한지
  3. **HOW** — 단계별 가이드
  4. **WATCH OUT** — 초보자 함정
  5. **KEY TAKEAWAY** — 핵심 3줄 요약
- 1,500~3,000자, 키워드 5~12회
- `[IMAGE: 설명]` 마커 3~4개
- `[COURSE_LINK: 강의명]` 마커 1개 이상
- 톤: 친근한 선생님 (~거든요 + 가끔 ~합니다)
- 표 1개 이상

### STEP 3: 이미지 생성 (3장)
썸네일 + 인포그래픽 + 인용 카드

### STEP 4: 품질 검증 + 주장 검증
7항목 기본 검사 + 학습목표/TAKEAWAY/COURSE_LINK 존재 확인.
`claim-verifier` 에이전트가 교육 과장 주장 탐지:
- "취업 보장", "연봉 N천", "전원 합격" → FAIL
- brand-facts.md 검증 수치 → PASS

### STEP 4.5: 강의 연결 (`/blog-to-course`)
- 강의 모듈 자동 매칭
- `[COURSE_LINK]` → 자연스러운 연결 문구로 치환
- 랜딩페이지 카피 생성 (300~500자)
- 뉴스레터 티저 생성 (300자)

### STEP 5: 발행 어시스턴트
```bash
node scripts/preview.js --folder "output/폴더"
```

---

## 환경 설정

`.env` 파일:
```
GEMINI_API_KEY=your_gemini_api_key
NAVER_CLIENT_ID=your_client_id
NAVER_CLIENT_SECRET=your_client_secret
BRAND_NAME=YOUR NAME
BRAND_BG_COLOR=#F7F6F2
BRAND_FG_COLOR=#1A1A1A
BRAND_ACCENT=#D97A3A
```

---

## 주의사항

- 생성된 글은 **반드시 사람이 검토 후 발행**
- 교육 효과 과장 표현 절대 금지 (claim-verifier가 검사)
- 강의 연결은 하드셀 금지 (자연스러운 유도만)
- 주 1편 발행 + 강의 모듈별 체계적 콘텐츠 구축
- brand-facts.md에 없는 수치/자격 사용 금지
