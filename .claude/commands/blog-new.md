---
description: 키워드로 교육 블로그 글 + 강의 연결 마커 포함 풀 패키지
argument-hint: <키워드>
---

사용자가 "$ARGUMENTS" 키워드로 블로그 글을 만들어달라고 요청했습니다.

> ⚠️ `knowledge/brand-facts.md` placeholder면 `/setup` 먼저.

## 0. 사전 로드
1. `knowledge/brand-facts.md`
2. `knowledge/tone-samples/real-blog-posts.txt` (있을 경우)
3. `knowledge/banned-words.json`
4. `knowledge/course-modules.md` — 강의 매핑용
5. `output/_index.json` (있을 경우)

## 1. 키워드 리서치
```bash
set -a && . ./.env && set +a && node scripts/research.js --keyword "$ARGUMENTS" --output "output/$(date +%Y-%m-%d)_$(echo $ARGUMENTS | tr -d ' ')"
```

## 2. 콘텐츠 생성
- `blog-writer` 서브에이전트
- **교육 글 구조**: 학습목표 → WHY → HOW → WATCH OUT → KEY TAKEAWAY → 강의연결
- 본문 1,500~3,000자
- `[COURSE_LINK: 강의명]` 마커 1개 이상
- `[IMAGE: 설명]` 마커 3~4개

## 3. 이미지 생성 (3장)
```bash
set -a && . ./.env && set +a && node scripts/generate-images.js \
  --title "..." --keyword "$ARGUMENTS" \
  --points "..." --quote "..." --steps "..." \
  --output "output/<폴더>/images"
```
- 썸네일 + 인포그래픽 + 인용 카드

## 4. 품질 검증 + 주장 검증
- 훅 자동 실행
- `claim-verifier` 서브에이전트로 교육 주장 검증

## 5. 최종 패키지
- `metadata.json`, `guide.md`, `_index.json` 갱신

## 완료 후 안내
- "강의와 연결할까요? → `/blog-to-course <폴더>`"
