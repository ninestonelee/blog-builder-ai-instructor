---
description: 블로그 글과 강의 모듈 연결 + 랜딩페이지/뉴스레터 문구 생성
argument-hint: <output 폴더 경로>
---

# /blog-to-course — 블로그 → 강의 연결

`$ARGUMENTS` 폴더의 블로그 글을 강의 모듈과 연결합니다.

## 사전 조건
- `$ARGUMENTS/post.md` 존재
- `knowledge/course-modules.md` 존재

## 실행

`course-linker` 서브에이전트를 호출하여:

### 1. 강의 모듈 매칭
- `course-modules.md`와 글 주제 자동 매핑
- `[COURSE_LINK: 강의명]` 마커를 자연스러운 문구로 치환
- 하드셀 금지: "더 깊이 배우고 싶다면" / "실습까지 다루는" 식

### 2. 강의 랜딩페이지 도입 문구
- 블로그 글 기반으로 랜딩페이지 상단 카피 생성
- 구조: 문제 제기 → 이 강의에서 배우는 것 → CTA
- 300~500자
- 저장: `course/landing-copy.md`

### 3. 이메일 뉴스레터 티저
- 블로그 핵심 내용 요약 + 강의 연결
- 300자 이내
- 저장: `course/newsletter-teaser.md`

### 4. 매핑표 업데이트
- `knowledge/course-modules.md`의 "블로그 글 수" 컬럼 갱신

## 출력 구조
```
output/<폴더>/course/
├── landing-copy.md
└── newsletter-teaser.md
```
