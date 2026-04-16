---
description: 블로그 URL에서 교육적 문체 학습 (Phase 2)
argument-hint: (인자 없음)
---

# /setup-tone — 교육 톤 학습

## 사전 조건
- `/setup` 완료

## AI 강사 특화
- 교육적 글쓰기 패턴 추출 (학습 목표, 단계별 설명, 요약)
- "선생님 톤" vs "동료 톤" 분류
- 전문 용어 사용 수준 파악

## 실행 절차
1. 블로그 URL 3~5개 요청
2. `node scripts/setup-tone-fetch.js` 실행
3. 교육적 시그니처 패턴 5개 추출
4. 사용자 확인 후 완료
