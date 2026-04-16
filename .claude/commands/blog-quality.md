---
description: 품질 재검사 (7항목 + 교육 구조 체크)
argument-hint: <output 폴더 경로>
---

# /blog-quality

```bash
node scripts/quality-check.js --file "$ARGUMENTS/post.md" --keyword "<키워드>"
node scripts/duplicate-check.js --file "$ARGUMENTS/post.md"
```

## AI 강사 기준 (10항목)

| # | 항목 | 기준 |
|---|------|------|
| 1 | 글자수 | ≥ 1,500자 |
| 2 | 키워드 밀도 | 5~12회 |
| 3 | 어미 반복 | 3회 연속 금지 |
| 4 | 접속사 비율 | ≤ 5% |
| 5 | 이미지 마커 | ≥ 3개 |
| 6 | 외부 링크 | 0건 |
| 7 | 금칙어 | 0건 |
| 8 | 학습 목표 존재 | 글 상단에 1줄 |
| 9 | KEY TAKEAWAY 존재 | 글 하단에 요약 |
| 10 | COURSE_LINK 마커 | ≥ 1개 |
