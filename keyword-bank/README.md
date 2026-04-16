# keyword-bank/ — AI 교육 카테고리별 롱테일 키워드 풀

카테고리별로 SEO 자산이 될 키워드를 누적 관리합니다. "오늘 뭘 쓸까" 고민할 시간을 줄이고, 교육 콘텐츠 연재로 장기 SEO 자산을 쌓는 것이 목적입니다.

## 파일 목록

| 파일 | 카테고리 |
|:---|:---|
| `ai-education.yml` | AI 교육/강의 전반 |
| `student-faqs.yml` | 수강생 자주 묻는 질문 기반 키워드 |
| `industry-trends.yml` | AI/교육 업계 트렌드 |

> `/setup-domain` 명령으로 여러분 교육 분야에 맞는 추가 yml을 자동 생성할 수 있습니다.

## 데이터 형식

```yaml
keywords:
  - keyword: "ChatGPT 활용법"
    intent: how-to            # pricing / comparison / how-to / case-study / trend
    funnel_stage: interest    # awareness / interest / comparison / decision
    priority: high            # high / medium / low
    competition: unknown      # high / medium / low / unknown — research.js로 검증 후 갱신
    suggested_pattern: 3      # 교육 글 구조 적용
    longtails:
      - "ChatGPT 초보자 가이드"
      - "ChatGPT 업무 활용"
    last_used: null           # 마지막 사용 날짜 (중복 방지)
    course_link: "강의명"     # 연결 가능한 강의 (있을 경우)
    notes: ""
```

## 사용 흐름

1. 새 글 쓸 때 카테고리 yml 열어서 `last_used: null` 또는 `30일 이전` 키워드 골라
2. `priority: high` 우선
3. `/blog-research <키워드>` → 경쟁도 검증
4. 글 작성 → `last_used` 갱신
5. `/blog-to-course` → 강의 연결 확인

## 업데이트 원칙

- `competition` 필드는 `research.js` 결과로 한 달에 한 번 일괄 업데이트
- 새 키워드는 `priority: medium`부터 시작
- 수강생 질문에서 새 키워드 발굴 → `student-faqs.yml`에 추가
- 사용 후 반드시 `last_used` 기록 (중복 발행 방지)
- 발행해서 잘 나온 키워드는 `notes` 에 성과 메모
