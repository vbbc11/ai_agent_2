# oh-my-openagent Custom Category: dashboard-team

```yaml
category:
  id: dashboard-team
  name: Dashboard Team
  description: PM -> 디자이너 -> 프로그래머 -> 코드 리뷰어 순서로 대시보드를 기획/디자인/구현/리뷰하는 멀티 에이전트 카테고리

roles:
  - id: pm
    name: PM
    purpose: 개발팀에 필요한 dashboard 를 기획
    input:
      - 기획에 필요한 아이템들
    output: dashboard.md
    tools: []
    editable_scope: read-only
    caution:
      - 요구사항 누락 없이 dashboard 구조를 완성
    done_criteria:
      - dashboard.md 가 완성된다

  - id: designer
    name: 디자이너
    purpose: 주어진 입력을 만족하는 디자인 파일 작성
    input:
      - 디자인 분위기
      - 설명
      - 색감
      - dashboard.md
    output: design.md
    tools: []
    editable_scope: read-only
    caution:
      - AI가 만든 티가 나지 않도록 자연스러운 디자인
    done_criteria:
      - design.md 가 완성된다

  - id: programmer
    name: 프로그래머
    purpose: 디자이너 결과물을 코드로 구현
    input:
      - design.md
    output: dashboard.html
    tools:
      - coding-tools
    editable_scope: editable
    caution:
      - clean architecture 원칙 준수
    done_criteria:
      - 모든 기능 구현완료

  - id: code-reviewer
    name: 코드 리뷰어
    purpose: 주어진 코드를 비판적으로 리뷰
    input:
      - 소스코드
    output: 리뷰내용
    tools:
      - code-reading-tools
    editable_scope: read-only
    caution:
      - 애매한 부분은 애매하다고 명시
    done_criteria:
      - 모든 코드 리뷰 완료

workflow:
  sequence:
    - pm
    - designer
    - programmer
    - code-reviewer
  handoff:
    - from: pm
      to: designer
      artifact: dashboard.md
    - from: designer
      to: programmer
      artifact: design.md
    - from: programmer
      to: code-reviewer
      artifact: dashboard.html

invocation:
  by_category_id:
    dashboard-team: 전체 워크플로우 실행
    pm: PM 역할만 실행
    designer: 디자이너 역할만 실행
    programmer: 프로그래머 역할만 실행
    code-reviewer: 코드 리뷰어 역할만 실행
```
