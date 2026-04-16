---
description: AI 강사용 셋업 (5분 인터뷰 8질문 → 자격/강의 정보 포함)
argument-hint: (인자 없음)
---

# /setup — 5분 셋업 인터뷰

## 실행 절차
1. `setup-interviewer` 서브에이전트 호출 (Q1~Q8)
2. 8개 질문 완료 후:
   - `knowledge/brand-facts.md` 생성 (자격/강의 정보 포함)
   - `knowledge/banned-words.json` 활성화 (교육업 금칙어)
   - `knowledge/course-modules.md` 초기 생성
3. 다음 단계 추천

## 시작 멘트
```
안녕하세요! AI 강사용 블로그 자동화 셋업을 시작합니다.

8개 질문에 답하시면, 블로그 글이 자동으로 강의와 연결되는 시스템이 만들어집니다.
5분이면 끝나요!

특히 Q5(자격/경력)와 Q8(강의 목록)이 중요합니다.
```

## 사전 조건
- brand-facts.md 기존재 시 덮어쓰기 확인
