# Design Spec

## 디자인 컨셉
- 작은 모델과 소규모 작업에 맞는 경량 운영 대시보드
- 정보 밀도는 높되 시각적 장식은 최소화

## 레이아웃 그리드
- 전체 폭: 1200px max
- 데스크톱: 12컬럼 느낌의 2열 구조
  - 좌측 2/3: 에이전트 + 태스크
  - 우측 1/3: 로그 + 전략 체크리스트
- 간격: 16px 기본, 카드 내부 12px

## 컬러 토큰
- bg: #0f172a
- surface: #111827
- surface-2: #1f2937
- text: #e5e7eb
- muted: #94a3b8
- border: #334155
- primary: #60a5fa
- success: #22c55e
- warning: #f59e0b
- danger: #ef4444

## 타이포 스케일
- page title: 24px/1.2, 700
- section title: 16px/1.3, 700
- body: 14px/1.5, 400
- meta: 12px/1.4, 500

## 컴포넌트 스타일
- 카드: 배경 surface, 1px border, 12px radius
- 상태 배지: 소문자 짧은 레이블, 색상은 상태별 1개씩
- 테이블형 리스트: 행 높이 44px 이상
- 버튼: 36px 높이, 명확한 포커스 링
- 체크리스트: 항목 간격 8px, 체크 시 텍스트 대비 유지

## 상태 규칙
- pending: muted 배지
- in progress: primary 배지
- blocked: danger 배지
- done: success 배지

## 인터랙션
- 태스크 상태 select 변경 시 즉시 반영
- 로그 입력 후 Add Memo 버튼으로 추가
- 체크리스트는 클릭/스페이스로 토글
- 모든 컨트롤은 focus ring 2px 이상

## 접근성
- 의미 있는 시맨틱 요소 사용: header, main, section, aside, ul, li
- 모든 폼 요소에 label 제공
- 색상만으로 상태를 구분하지 않음
- 대비는 최소 WCAG AA 수준을 목표로 함

## 반응형
- 960px 이상: 2열
- 959px 이하: 단일 열
- 640px 이하: 카드와 테이블 행 패딩 축소, 텍스트 줄바꿈 허용

## 구현 메모
- 데이터는 JS 배열로 관리하고 DOM을 렌더링한다.
- 초기 화면은 샘플 데이터로 시작한다.
