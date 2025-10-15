# 콘서트 예약 플랫폼 PRD (Product Requirements Document)

## 제품 개요

### 제품명
**ConcertBooking** - 간편 콘서트 예약 플랫폼

### 제품 비전
회원가입 없이 누구나 쉽게 콘서트를 조회하고 예약할 수 있는 웹 기반 예약 시스템을 제공하여, 사용자의 예약 장벽을 낮추고 빠르고 편리한 공연 티켓 구매 경험을 제공합니다.

### 핵심 가치 제안
- **간편함**: 회원가입 없이 휴대폰 번호만으로 예약 및 조회
- **투명성**: 실시간 좌석 가용성 확인 및 직관적인 좌석 선택
- **신뢰성**: 동시 예약 충돌 방지 및 안전한 결제 처리
- **접근성**: 모바일/데스크톱 모든 환경에서 최적화된 UX

### 타겟 시장
- **1차 시장**: 국내 콘서트/공연 예약 시장
- **타겟 사용자**: 20-40대 공연 관람객, 특히 간편한 예약을 선호하는 사용자

---

## Stakeholders

### 내부 이해관계자
| 역할 | 책임 | 핵심 관심사 |
|------|------|------------|
| **Product Owner** | 제품 비전 및 로드맵 관리 | 사용자 만족도, 예약 전환율 |
| **Engineering Team** | 시스템 개발 및 유지보수 | 기술적 안정성, 확장성 |
| **Design Team** | UI/UX 설계 | 사용자 경험, 직관성 |
| **QA Team** | 품질 보증 및 테스트 | 버그 제로, 성능 보장 |
| **DevOps Team** | 인프라 관리 및 배포 | 가용성 99.9%, 빠른 배포 |

### 외부 이해관계자
| 역할 | 관계 | 핵심 요구사항 |
|------|------|------------|
| **콘서트 주최사** | 파트너 | 예약 데이터 제공, 정산 정확성 |
| **결제 게이트웨이** | 서비스 제공자 | PCI-DSS 준수, 안정적 연동 |
| **최종 사용자** | 고객 | 빠르고 쉬운 예약, 안전한 결제 |
| **고객 지원팀** | 운영 지원 | 예약 조회/취소 편의성 |

---

## 포함 페이지

### 페이지 목록 및 주요 기능

#### 1. 메인 페이지 (`/`)
- **목적**: 콘서트 탐색 및 발견
- **주요 요소**:
  - 헤더 (로고, 예약 조회 버튼)
  - 콘서트 목록 (카드 형식)
  - 검색/필터 (날짜, 장르, 가격대)
  - 정렬 (인기순, 최신순, 가격순)
  - 푸터
- **우선순위**: P0

#### 2. 콘서트 상세 페이지 (`/concert/:id`)
- **목적**: 콘서트 상세 정보 제공
- **주요 요소**:
  - 콘서트 제목, 날짜, 장소
  - 아티스트 정보
  - 좌석 등급별 가격 정보
  - 공연장 위치 및 정보
  - 유의사항 및 환불 정책
  - "예약하기" CTA 버튼
  - 잔여 좌석 실시간 표시
- **우선순위**: P0

#### 3. 좌석 선택 페이지 (`/concert/:id/seats`)
- **목적**: 인터랙티브 좌석 선택
- **주요 요소**:
  - 좌석 배치도 (SVG 또는 Canvas 기반)
  - 좌석 등급별 색상 구분
  - 선택 가능/예약됨/선택됨 상태 표시
  - 선택한 좌석 요약 (좌석 번호, 금액)
  - 타이머 (5-10분)
  - "다음" 버튼
- **우선순위**: P0

#### 4. 예약자 정보 입력 페이지 (`/concert/:id/booking`)
- **목적**: 예약자 정보 수집 및 비밀번호 설정
- **주요 요소**:
  - 이름 입력 필드
  - 휴대폰 번호 입력 필드
  - 이메일 입력 필드
  - 예약 조회용 비밀번호 설정 (4-6자리)
  - 선택 좌석 요약
  - "결제하기" 버튼
- **우선순위**: P0

#### 5. 결제 페이지 (`/concert/:id/payment`)
- **목적**: 안전한 결제 처리
- **주요 요소**:
  - 최종 금액 확인
  - 결제 수단 선택 (외부 게이트웨이 연동)
  - 약관 동의 체크박스
  - "결제하기" 버튼
- **우선순위**: P0

#### 6. 예약 완료 페이지 (`/booking/complete`)
- **목적**: 예약 확인 및 안내
- **주요 요소**:
  - 예약 번호
  - 예약 정보 요약 (콘서트, 좌석, 금액)
  - 예약 조회 방법 안내
  - "메인으로" 버튼
- **우선순위**: P0

#### 7. 예약 조회 페이지 (`/booking/lookup`)
- **목적**: 비회원 예약 조회 인증
- **주요 요소**:
  - 휴대폰 번호 입력 필드
  - 비밀번호 입력 필드
  - "조회" 버튼
  - 비밀번호 분실 안내 (고객센터 연락처)
  - 조회 실패 시 에러 메시지
- **우선순위**: P0

#### 8. 예약 내역 페이지 (`/booking/list`)
- **목적**: 사용자의 모든 예약 표시
- **주요 요소**:
  - 예약 목록 (예약 번호, 콘서트명, 날짜, 상태)
  - 예약 상태별 필터 (예정, 완료, 취소)
  - 각 예약 클릭 시 상세 페이지 이동
- **우선순위**: P0

#### 9. 예약 상세 페이지 (`/booking/:bookingId`)
- **목적**: 예약 상세 정보 및 관리
- **주요 요소**:
  - 예약 번호
  - 콘서트 정보
  - 좌석 정보
  - 예약자 정보
  - 결제 금액
  - 예약 상태
  - 티켓 다운로드 버튼 (P2)
  - 예약 취소 버튼
- **우선순위**: P0

#### 10. 예약 취소 페이지 (`/booking/:bookingId/cancel`)
- **목적**: 예약 취소 처리
- **주요 요소**:
  - 취소 사유 선택
  - 취소 정책 안내
  - 환불 금액 표시
  - "취소 확인" 버튼
- **우선순위**: P0

#### 11. 취소 완료 페이지 (`/booking/cancel/complete`)
- **목적**: 취소 확인 및 안내
- **주요 요소**:
  - 취소 완료 메시지
  - 환불 정보 (처리 기간, 금액)
  - "메인으로" 버튼
- **우선순위**: P0

---

## 사용자 여정 (User Journey)

### 타겟 유저 Segment

#### Segment 1: 공연 애호가 (Concert Enthusiast)
- **특징**: 20-30대, 월 1-2회 공연 관람, 모바일 중심 사용
- **니즈**: 빠른 예약, 좋은 좌석 선택
- **Pain Point**: 복잡한 회원가입, 느린 예약 프로세스

#### Segment 2: 라이트 유저 (Light User)
- **특징**: 30-40대, 분기별 1회 공연 관람, 데스크톱/모바일 혼용
- **니즈**: 간편한 조회, 명확한 안내
- **Pain Point**: 예약 확인 방법 모호, 복잡한 인터페이스

#### Segment 3: 그룹 예약자 (Group Booker)
- **특징**: 전 연령대, 친구/가족 단체 관람
- **니즈**: 여러 좌석 한 번에 선택, 인접 좌석 확보
- **Pain Point**: 좌석 선택 시간 부족, 동시 예약 충돌

---

### Journey 1: 신규 예약 (모든 Segment 공통)

```
[발견] → [탐색] → [선택] → [예약] → [완료]
```

#### 1단계: 발견 (Discovery)
- **페이지**: `/` (메인 페이지)
- **액션**:
  - 콘서트 목록 스크롤
  - 검색/필터 사용 (장르, 날짜, 가격)
  - 정렬 변경 (인기순, 최신순)
- **감정 상태**: 호기심, 기대
- **Pain Point**: 너무 많은 옵션으로 선택 어려움
- **해결책**: 명확한 필터, 인기 공연 하이라이트

#### 2단계: 탐색 (Exploration)
- **페이지**: `/concert/:id` (콘서트 상세)
- **액션**:
  - 공연 정보 확인
  - 좌석 가격 비교
  - 공연장 위치 확인
  - 환불 정책 읽기
- **감정 상태**: 정보 수집, 판단
- **Pain Point**: 정보 과부하
- **해결책**: 구조화된 정보 레이아웃, 명확한 CTA

#### 3단계: 선택 (Selection)
- **페이지**: `/concert/:id/seats` (좌석 선택)
- **액션**:
  - 좌석 배치도 확인
  - 원하는 좌석 클릭 (최대 4석)
  - 선택 좌석 확인
  - 타이머 확인
- **감정 상태**: 집중, 긴장감 (타이머 압박)
- **Pain Point**: 타이머 압박, 좌석 선택 망설임
- **해결책**: 충분한 시간(5-10분), 선택 취소 가능

#### 4단계: 예약 (Booking)
- **페이지**:
  - `/concert/:id/booking` (정보 입력)
  - `/concert/:id/payment` (결제)
- **액션**:
  - 이름, 휴대폰, 이메일 입력
  - 비밀번호 설정 (4-6자리)
  - 최종 금액 확인
  - 결제 진행
- **감정 상태**: 확신, 약간의 불안 (결제)
- **Pain Point**: 개인정보 입력 귀찮음, 결제 불안
- **해결책**: 최소한의 정보 요구, 보안 표시

#### 5단계: 완료 (Completion)
- **페이지**: `/booking/complete` (예약 완료)
- **액션**:
  - 예약 번호 확인
  - 예약 정보 확인
  - 조회 방법 숙지
- **감정 상태**: 만족, 안도
- **Pain Point**: 예약 확인증 저장 방법 모호
- **해결책**: 명확한 조회 방법 안내, 스크린샷 권장

---

### Journey 2: 예약 조회 및 관리

```
[조회 필요] → [인증] → [확인] → [관리]
```

#### 1단계: 조회 필요 (Need to Check)
- **페이지**: `/` (메인 페이지) 또는 직접 접근
- **액션**:
  - 헤더의 "예약 조회" 버튼 클릭
- **감정 상태**: 궁금함, 확인 필요
- **Trigger**: 공연 날짜 임박, 예약 확인 필요

#### 2단계: 인증 (Authentication)
- **페이지**: `/booking/lookup` (예약 조회)
- **액션**:
  - 휴대폰 번호 입력
  - 예약 시 설정한 비밀번호 입력
  - 조회 버튼 클릭
- **감정 상태**: 집중, 약간의 불안 (비밀번호 기억)
- **Pain Point**: 비밀번호 분실
- **해결책**: 고객센터 연락 안내, 휴대폰 인증 대체 고려 (P2)

#### 3단계: 확인 (Review)
- **페이지**: `/booking/list` (예약 내역)
- **액션**:
  - 예약 목록 확인
  - 특정 예약 클릭
- **감정 상태**: 확인, 안심
- **Pain Point**: 여러 예약 구분 어려움
- **해결책**: 날짜순 정렬, 상태별 필터

#### 4단계: 관리 (Management)
- **페이지**:
  - `/booking/:bookingId` (예약 상세)
  - `/booking/:bookingId/cancel` (취소 처리)
- **액션**:
  - 예약 상세 정보 확인
  - 티켓 다운로드 (P2)
  - 예약 취소 (필요시)
- **감정 상태**: 만족 또는 걱정 (취소 시)
- **Pain Point**: 취소 정책 불명확
- **해결책**: 명확한 환불 정책 표시

---

### Journey 3: 예약 실패 및 재시도

```
[좌석 선택] → [시간 초과] → [재선택] → [성공]
```

#### 1단계: 좌석 선택
- **페이지**: `/concert/:id/seats`
- **액션**: 좌석 선택 중 망설임
- **감정 상태**: 고민, 망설임

#### 2단계: 시간 초과
- **페이지**: `/concert/:id/seats`
- **액션**:
  - 타이머 만료 알림 표시
  - 선택 좌석 자동 해제
- **감정 상태**: 당황, 실망
- **Pain Point**: 타이머 만료로 인한 좌절
- **해결책**: 명확한 타이머 표시, 재선택 유도

#### 3단계: 재선택
- **페이지**: `/concert/:id/seats`
- **액션**:
  - 다시 좌석 선택
  - 빠르게 결정
- **감정 상태**: 집중, 긴급함

#### 4단계: 성공
- **페이지**: 예약 프로세스 완료
- **감정 상태**: 안도, 만족

---

### Journey 4: 동시 예약 충돌 처리

```
[좌석 선택] → [결제 진행] → [충돌 발생] → [다른 좌석 선택]
```

#### 1단계: 좌석 선택
- **페이지**: `/concert/:id/seats`
- **액션**: 원하는 좌석 선택
- **감정 상태**: 만족

#### 2단계: 결제 진행
- **페이지**: `/concert/:id/payment`
- **액션**: 결제 시도
- **감정 상태**: 확신

#### 3단계: 충돌 발생
- **페이지**: `/concert/:id/payment` (에러 모달)
- **액션**:
  - "해당 좌석이 이미 예약되었습니다" 알림
  - 좌석 선택 페이지로 리다이렉트
- **감정 상태**: 실망, 짜증
- **Pain Point**: 기대 후 실망
- **해결책**: 즉시 대안 제시, 유사 좌석 추천 (P2)

#### 4단계: 다른 좌석 선택
- **페이지**: `/concert/:id/seats`
- **액션**:
  - 유사한 등급의 좌석 선택
  - 빠르게 결제 진행
- **감정 상태**: 타협, 서두름

---

## 정보 구조 (Information Architecture)

### IA Tree 시각화

```
ConcertBooking Platform
│
├─ 🏠 메인 페이지 (/)
│   ├─ 헤더
│   │   ├─ 로고 (홈 링크)
│   │   └─ 예약 조회 버튼 → /booking/lookup
│   ├─ 검색/필터 섹션
│   │   ├─ 검색 바
│   │   ├─ 날짜 필터
│   │   ├─ 장르 필터
│   │   ├─ 가격대 필터
│   │   └─ 정렬 옵션 (인기순, 최신순, 가격순)
│   ├─ 콘서트 목록 섹션
│   │   └─ 콘서트 카드 (클릭 → /concert/:id)
│   │       ├─ 썸네일 이미지
│   │       ├─ 제목
│   │       ├─ 날짜/장소
│   │       ├─ 가격 범위
│   │       └─ 잔여 좌석
│   └─ 푸터
│       ├─ 고객센터
│       ├─ 이용약관
│       └─ 개인정보처리방침
│
├─ 🎵 콘서트 상세 페이지 (/concert/:id)
│   ├─ 헤더 (공통)
│   ├─ 콘서트 정보 섹션
│   │   ├─ 포스터 이미지
│   │   ├─ 제목
│   │   ├─ 날짜/시간
│   │   ├─ 장소
│   │   └─ 아티스트 정보
│   ├─ 좌석/가격 정보 섹션
│   │   └─ 좌석 등급별 가격표
│   ├─ 공연장 정보 섹션
│   │   ├─ 위치 지도
│   │   └─ 교통 안내
│   ├─ 유의사항 섹션
│   │   ├─ 관람 연령
│   │   ├─ 환불 정책
│   │   └─ 기타 안내
│   ├─ 예약하기 CTA 버튼 → /concert/:id/seats
│   └─ 푸터 (공통)
│
├─ 🪑 좌석 선택 페이지 (/concert/:id/seats)
│   ├─ 헤더 (공통)
│   ├─ 진행 단계 표시 (1. 좌석 선택 → 2. 정보 입력 → 3. 결제)
│   ├─ 타이머 섹션 (5-10분 카운트다운)
│   ├─ 좌석 배치도 섹션
│   │   ├─ 무대 표시
│   │   ├─ 좌석 그리드 (인터랙티브)
│   │   │   ├─ 선택 가능 (회색)
│   │   │   ├─ 선택됨 (파란색)
│   │   │   └─ 예약됨 (빨간색)
│   │   └─ 범례 (좌석 등급별 색상)
│   ├─ 선택 좌석 요약 섹션
│   │   ├─ 좌석 번호 목록
│   │   ├─ 좌석별 가격
│   │   └─ 총 금액
│   ├─ 다음 버튼 → /concert/:id/booking
│   └─ 푸터 (공통)
│
├─ 📝 예약자 정보 입력 페이지 (/concert/:id/booking)
│   ├─ 헤더 (공통)
│   ├─ 진행 단계 표시 (1. 완료 → 2. 정보 입력 → 3. 결제)
│   ├─ 예약자 정보 폼 섹션
│   │   ├─ 이름 입력 필드 *
│   │   ├─ 휴대폰 번호 입력 필드 *
│   │   ├─ 이메일 입력 필드 *
│   │   └─ 예약 비밀번호 설정 필드 (4-6자리) *
│   │       └─ 안내: "예약 조회 시 사용됩니다"
│   ├─ 선택 좌석 요약 섹션 (읽기 전용)
│   │   ├─ 콘서트명
│   │   ├─ 날짜/시간
│   │   ├─ 좌석 정보
│   │   └─ 총 금액
│   ├─ 결제하기 버튼 → /concert/:id/payment
│   └─ 푸터 (공통)
│
├─ 💳 결제 페이지 (/concert/:id/payment)
│   ├─ 헤더 (공통)
│   ├─ 진행 단계 표시 (1. 완료 → 2. 완료 → 3. 결제)
│   ├─ 최종 확인 섹션
│   │   ├─ 예약 정보 요약
│   │   ├─ 예약자 정보
│   │   └─ 총 결제 금액
│   ├─ 결제 수단 섹션 (외부 게이트웨이)
│   │   └─ 결제 위젯 (토스페이먼츠 등)
│   ├─ 약관 동의 섹션
│   │   ├─ 이용약관 동의 *
│   │   └─ 환불 정책 동의 *
│   ├─ 결제하기 버튼 → /booking/complete
│   └─ 푸터 (공통)
│
├─ ✅ 예약 완료 페이지 (/booking/complete)
│   ├─ 헤더 (공통)
│   ├─ 완료 메시지 섹션
│   │   ├─ "예약이 완료되었습니다!" 메시지
│   │   └─ 예약 번호 (강조 표시)
│   ├─ 예약 정보 요약 섹션
│   │   ├─ 콘서트명
│   │   ├─ 날짜/시간
│   │   ├─ 좌석 정보
│   │   ├─ 예약자 정보
│   │   └─ 결제 금액
│   ├─ 예약 조회 안내 섹션
│   │   ├─ 조회 방법: "휴대폰 번호 + 비밀번호"
│   │   └─ 예약 조회 페이지 링크
│   ├─ 메인으로 버튼 → /
│   └─ 푸터 (공통)
│
├─ 🔍 예약 조회 페이지 (/booking/lookup)
│   ├─ 헤더 (공통)
│   ├─ 조회 폼 섹션
│   │   ├─ 제목: "예약 조회"
│   │   ├─ 휴대폰 번호 입력 필드 *
│   │   ├─ 비밀번호 입력 필드 (4-6자리) *
│   │   └─ 조회 버튼 → /booking/list
│   ├─ 안내 섹션
│   │   ├─ 비밀번호 분실 안내
│   │   └─ 고객센터 연락처
│   ├─ 에러 메시지 영역 (조건부)
│   │   └─ "예약을 찾을 수 없습니다" 등
│   └─ 푸터 (공통)
│
├─ 📋 예약 내역 페이지 (/booking/list)
│   ├─ 헤더 (공통)
│   ├─ 필터 섹션
│   │   └─ 상태별 탭 (전체, 예정, 완료, 취소)
│   ├─ 예약 목록 섹션
│   │   └─ 예약 카드 (클릭 → /booking/:bookingId)
│   │       ├─ 예약 번호
│   │       ├─ 콘서트명
│   │       ├─ 날짜/시간
│   │       ├─ 좌석 정보
│   │       ├─ 상태 배지
│   │       └─ 총 금액
│   └─ 푸터 (공통)
│
├─ 📄 예약 상세 페이지 (/booking/:bookingId)
│   ├─ 헤더 (공통)
│   ├─ 예약 정보 섹션
│   │   ├─ 예약 번호
│   │   ├─ 예약 상태
│   │   ├─ 콘서트 정보
│   │   │   ├─ 포스터
│   │   │   ├─ 제목
│   │   │   ├─ 날짜/시간
│   │   │   └─ 장소
│   │   ├─ 좌석 정보
│   │   │   ├─ 좌석 번호
│   │   │   └─ 좌석 등급
│   │   ├─ 예약자 정보
│   │   │   ├─ 이름
│   │   │   ├─ 휴대폰 번호
│   │   │   └─ 이메일
│   │   └─ 결제 정보
│   │       ├─ 결제 금액
│   │       ├─ 결제 방법
│   │       └─ 결제 일시
│   ├─ 액션 섹션
│   │   ├─ 티켓 다운로드 버튼 (P2)
│   │   └─ 예약 취소 버튼 → /booking/:bookingId/cancel
│   └─ 푸터 (공통)
│
├─ ❌ 예약 취소 페이지 (/booking/:bookingId/cancel)
│   ├─ 헤더 (공통)
│   ├─ 취소 정보 확인 섹션
│   │   ├─ 예약 번호
│   │   ├─ 콘서트명
│   │   ├─ 좌석 정보
│   │   └─ 원 결제 금액
│   ├─ 취소 사유 섹션
│   │   └─ 사유 선택 드롭다운
│   ├─ 환불 정보 섹션
│   │   ├─ 취소 정책 안내
│   │   ├─ 취소 수수료
│   │   └─ 환불 예상 금액
│   ├─ 확인 체크박스
│   │   └─ "환불 정책을 확인했습니다" *
│   ├─ 취소 확인 버튼 → /booking/cancel/complete
│   └─ 푸터 (공통)
│
└─ ✅ 취소 완료 페이지 (/booking/cancel/complete)
    ├─ 헤더 (공통)
    ├─ 완료 메시지 섹션
    │   └─ "예약이 취소되었습니다"
    ├─ 환불 정보 섹션
    │   ├─ 환불 금액
    │   ├─ 환불 예정일
    │   └─ 환불 방법
    ├─ 메인으로 버튼 → /
    └─ 푸터 (공통)
```

### 네비게이션 구조

#### 글로벌 네비게이션 (헤더)
- **로고** → `/` (메인 페이지)
- **예약 조회** → `/booking/lookup`

#### 주요 사용자 플로우

**플로우 1: 예약하기**
```
/ → /concert/:id → /concert/:id/seats → /concert/:id/booking → /concert/:id/payment → /booking/complete
```

**플로우 2: 예약 조회**
```
/ → /booking/lookup → /booking/list → /booking/:bookingId
```

**플로우 3: 예약 취소**
```
/booking/:bookingId → /booking/:bookingId/cancel → /booking/cancel/complete
```

---

## 핵심 기능 명세

### 1. 콘서트 조회 및 검색 (P0)

#### 기능 설명
사용자가 예약 가능한 콘서트를 탐색하고 원하는 공연을 찾을 수 있는 기능

#### 세부 요구사항
- 콘서트 목록을 카드 형식으로 표시
- 각 카드에는 다음 정보 포함:
  - 썸네일 이미지 (placeholder: picsum.photos)
  - 콘서트 제목
  - 날짜 및 시간 (YYYY.MM.DD HH:MM 형식)
  - 장소
  - 가격 범위 (최저가-최고가)
  - 잔여 좌석 수 (실시간)
- **검색**: 제목, 아티스트명으로 검색
- **필터링**:
  - 날짜 범위 선택 (datepicker)
  - 장르 선택 (다중 선택 가능)
  - 가격대 선택 (슬라이더)
- **정렬**:
  - 인기순 (예약 건수 기준)
  - 최신순 (등록일 기준)
  - 가격순 (낮은 가격 우선)
- 무한 스크롤 또는 페이지네이션 (성능 고려)

#### 기술 요구사항
- 검색/필터 적용 시 URL 쿼리 파라미터 업데이트 (공유 가능)
- React Query를 사용한 서버 상태 관리
- 필터 변경 시 debounce 적용 (300ms)

---

### 2. 좌석 선택 시스템 (P0)

#### 기능 설명
인터랙티브한 좌석 배치도를 통해 사용자가 원하는 좌석을 선택하는 핵심 기능

#### 세부 요구사항

##### 좌석 배치도
- SVG 또는 Canvas 기반 렌더링
- 무대 위치 명확히 표시
- 좌석 등급별 색상 구분:
  - VIP: 골드(#FFD700)
  - R석: 레드(#FF6B6B)
  - S석: 블루(#4ECDC4)
  - A석: 그린(#95E1D3)
- 좌석 상태별 표시:
  - 선택 가능: 등급별 색상
  - 선택됨: 진한 파란색(#2D3561) + 체크 아이콘
  - 예약됨: 회색(#CCCCCC) + 잠금 아이콘
  - 임시 점유: 연한 회색(#E0E0E0)

##### 좌석 선택 로직
- 최대 4석까지 선택 가능
- 좌석 클릭 시:
  - 선택 가능 → 선택됨 (배열에 추가)
  - 선택됨 → 선택 가능 (배열에서 제거)
- 선택한 좌석 목록 실시간 표시:
  - 좌석 번호 (예: A-12, B-5)
  - 좌석 등급
  - 개별 가격
  - 총 금액 (자동 계산)

##### 타이머 시스템
- 좌석 선택 시작 시 타이머 활성화 (5-10분, 설정 가능)
- 타이머 UI:
  - 상단 고정 배너
  - MM:SS 형식 표시
  - 1분 이하 시 빨간색 경고
- 타이머 만료 시:
  - 모달 알림: "선택 시간이 만료되었습니다"
  - 선택 좌석 자동 해제
  - 임시 점유 해제 (DB 업데이트)

##### 실시간 동기화
- WebSocket 또는 Server-Sent Events (SSE) 사용
- 다른 사용자의 좌석 선택 실시간 반영
- 임시 점유 좌석 표시 (다른 사용자가 선택 중)
- 낙관적 업데이트 (Optimistic Update) 적용

#### 기술 요구사항
- **프론트엔드**:
  - Canvas API 또는 SVG 라이브러리 (react-konva 등)
  - Zustand로 좌석 선택 상태 관리
  - React Query로 좌석 가용성 실시간 조회
- **백엔드**:
  - 좌석 임시 점유 테이블 관리
  - 타이머 만료 시 자동 해제 (cron job 또는 Redis TTL)
  - 낙관적 락 (Optimistic Locking) 적용 (version 컬럼)
  - 동시성 제어 (트랜잭션 격리 수준: SERIALIZABLE)

---

### 3. 예약 및 결제 (P0)

#### 기능 설명
예약자 정보를 수집하고 안전하게 결제를 처리하는 기능

#### 세부 요구사항

##### 예약자 정보 입력
- **이름**: 텍스트 입력, 2-20자, 한글/영문
- **휴대폰 번호**:
  - 형식: 010-XXXX-XXXX
  - 자동 하이픈 삽입
  - 중복 예약 허용 (여러 공연 가능)
- **이메일**:
  - 형식 검증 (RFC 5322)
  - 예약 확인용
- **예약 비밀번호**:
  - 4-6자리 숫자
  - 확인 입력 필드 (불일치 시 에러)
  - 안내 문구: "예약 조회 시 사용되니 기억해주세요"
- 실시간 유효성 검증 (react-hook-form + zod)
- 에러 메시지 명확히 표시

##### 결제 처리
- 외부 결제 게이트웨이 연동 (토스페이먼츠 권장)
- 결제 금액 최종 확인:
  - 좌석별 금액 명세
  - 총 금액
  - 수수료 (있을 경우)
- 약관 동의:
  - 이용약관 (필수)
  - 환불 정책 (필수)
  - 링크 클릭 시 모달로 전문 표시
- 결제 버튼 클릭 시:
  - 좌석 가용성 재확인 (이중 예약 방지)
  - 결제 위젯 호출
  - 결제 성공 시 예약 확정
  - 결제 실패 시 좌석 임시 점유 유지 (재시도 가능)

##### 예약 확정
- 예약 번호 생성 (UUID 또는 순번)
- 예약 데이터 DB 저장:
  - 예약 정보 (콘서트, 좌석, 금액)
  - 예약자 정보 (암호화)
  - 비밀번호 해싱 (bcrypt, salt rounds: 10)
  - 예약 상태: CONFIRMED
- 좌석 상태 업데이트: AVAILABLE → RESERVED
- 임시 점유 해제

#### 기술 요구사항
- **보안**:
  - HTTPS 필수
  - 개인정보 암호화 (AES-256)
  - 비밀번호 해싱 (bcrypt)
  - CSRF 토큰
- **트랜잭션**:
  - ACID 보장
  - 결제 실패 시 롤백
- **외부 연동**:
  - 토스페이먼츠 SDK
  - Webhook으로 결제 상태 수신

---

### 4. 예약 조회 시스템 (P0)

#### 기능 설명
비회원이 휴대폰 번호와 비밀번호로 자신의 예약을 조회하는 기능

#### 세부 요구사항

##### 조회 폼
- **휴대폰 번호**:
  - 형식: 010-XXXX-XXXX
  - 자동 하이픈 삽입
- **비밀번호**:
  - 4-6자리 숫자 입력
  - 마스킹 처리 (●●●●)
- 조회 버튼 클릭 시:
  - 입력 유효성 검증
  - 서버에 조회 요청
  - 일치하는 모든 예약 반환

##### 보안 조치
- **무차별 대입 공격 방지**:
  - IP당 5회/10분 제한
  - 실패 시 대기 시간 증가 (Exponential Backoff)
  - 5회 실패 시 CAPTCHA 요구 (P1)
- **비밀번호 검증**:
  - 서버 측 bcrypt 해싱 비교
  - 타이밍 공격 방지 (constant-time comparison)
- **세션 관리**:
  - 조회 성공 시 임시 세션 생성 (1시간 유효)
  - HttpOnly, Secure 쿠키
  - 세션 만료 시 재조회 요구

##### 예약 내역 표시
- 해당 휴대폰 번호의 모든 예약 목록:
  - 예약 번호
  - 콘서트명
  - 공연 날짜
  - 좌석 정보
  - 예약 상태 (예정, 완료, 취소)
  - 총 금액
- 상태별 필터 탭
- 날짜순 정렬 (최신순)
- 각 예약 클릭 시 상세 페이지 이동

##### 예약 상세
- 전체 예약 정보 표시:
  - 예약 번호
  - 예약 상태
  - 콘서트 정보 (포스터, 제목, 날짜, 장소)
  - 좌석 정보 (번호, 등급)
  - 예약자 정보 (이름, 휴대폰, 이메일)
  - 결제 정보 (금액, 방법, 일시)
- 액션 버튼:
  - 티켓 다운로드 (P2)
  - 예약 취소 (조건부)

##### 비밀번호 분실 처리
- 안내 문구: "비밀번호를 분실하셨나요?"
- 고객센터 연락 안내:
  - 전화번호
  - 운영 시간
- 추후 휴대폰 인증 대체 방안 고려 (P2)

#### 기술 요구사항
- **보안**:
  - Rate Limiting (Redis 기반)
  - bcrypt 비교 (constant-time)
  - 세션 관리 (Redis 또는 JWT)
- **성능**:
  - 휴대폰 번호 인덱싱
  - 조회 쿼리 최적화
- **UX**:
  - 로딩 스피너
  - 명확한 에러 메시지

---

### 5. 예약 취소 (P0)

#### 기능 설명
사용자가 자신의 예약을 취소하고 환불받는 기능

#### 세부 요구사항

##### 취소 가능 조건
- 공연 24시간 전까지만 취소 가능
- 이미 취소된 예약은 재취소 불가
- 공연 완료된 예약은 취소 불가

##### 취소 프로세스
1. **예약 상세 페이지**에서 "예약 취소" 버튼 클릭
2. **취소 페이지**로 이동:
   - 예약 정보 확인
   - 취소 사유 선택 (드롭다운):
     - 일정 변경
     - 중복 예약
     - 단순 변심
     - 기타
   - 취소 정책 표시:
     - 공연 7일 전: 전액 환불
     - 공연 3-6일 전: 10% 수수료
     - 공연 1-2일 전: 20% 수수료
     - 공연 24시간 이내: 취소 불가
   - 환불 금액 계산 및 표시
   - 확인 체크박스: "환불 정책을 확인했습니다"
3. "취소 확인" 버튼 클릭
4. 확인 모달: "정말 취소하시겠습니까?"
5. 취소 처리:
   - 예약 상태: CONFIRMED → CANCELLED
   - 좌석 상태: RESERVED → AVAILABLE
   - 환불 요청 생성
6. **취소 완료 페이지**로 이동:
   - 취소 완료 메시지
   - 환불 정보 (금액, 예정일, 방법)

##### 환불 처리
- 결제 게이트웨이 API 호출 (환불 요청)
- 환불 상태 추적:
  - PENDING: 환불 요청 중
  - APPROVED: 환불 승인
  - COMPLETED: 환불 완료
- 환불 예정일 안내 (영업일 기준 3-5일)

#### 기술 요구사항
- **비즈니스 로직**:
  - 취소 가능 여부 검증 (공연 날짜 체크)
  - 환불 금액 계산 (정책 기반)
- **트랜잭션**:
  - 예약 상태 + 좌석 상태 + 환불 생성 (원자적 처리)
  - 실패 시 롤백
- **외부 연동**:
  - 결제 게이트웨이 환불 API
  - Webhook으로 환불 상태 업데이트

---

## 기술 스택 및 아키텍처

### 프론트엔드
- **프레임워크**: Next.js 14+ (App Router)
- **언어**: TypeScript
- **스타일링**: Tailwind CSS + shadcn-ui
- **상태 관리**:
  - 서버 상태: @tanstack/react-query
  - 클라이언트 상태: Zustand
- **폼 관리**: react-hook-form + zod
- **HTTP 클라이언트**: @/lib/remote/api-client (axios 래핑)
- **아이콘**: lucide-react
- **유틸리티**: es-toolkit, date-fns, ts-pattern, react-use

### 백엔드
- **프레임워크**: Hono (Next.js Route Handler 위임)
- **런타임**: Node.js
- **데이터베이스**: Supabase (PostgreSQL)
- **인증/세션**: Supabase Auth (service-role)
- **스키마 검증**: Zod
- **환경 변수**: Zod 파싱 (`src/backend/config`)

### 인프라
- **호스팅**: Vercel (권장)
- **데이터베이스**: Supabase Cloud
- **결제**: 토스페이먼츠
- **실시간 통신**: Supabase Realtime (WebSocket)

### 보안
- **암호화**: bcrypt (비밀번호), AES-256 (개인정보)
- **프로토콜**: HTTPS
- **Rate Limiting**: Redis (Upstash 권장)
- **보안 헤더**: Helmet.js

---

## 데이터 모델

### 주요 테이블

#### 1. concerts (콘서트)
```sql
CREATE TABLE concerts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(200) NOT NULL,
  artist VARCHAR(100) NOT NULL,
  genre VARCHAR(50),
  description TEXT,
  poster_url VARCHAR(500),
  venue_name VARCHAR(100) NOT NULL,
  venue_address VARCHAR(200),
  performance_date TIMESTAMPTZ NOT NULL,
  price_vip INTEGER,
  price_r INTEGER,
  price_s INTEGER,
  price_a INTEGER,
  total_seats INTEGER NOT NULL,
  available_seats INTEGER NOT NULL,
  status VARCHAR(20) DEFAULT 'ACTIVE', -- ACTIVE, SOLDOUT, CANCELLED
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### 2. seats (좌석)
```sql
CREATE TABLE seats (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  concert_id UUID REFERENCES concerts(id) ON DELETE CASCADE,
  seat_number VARCHAR(10) NOT NULL, -- 예: A-12
  grade VARCHAR(10) NOT NULL, -- VIP, R, S, A
  price INTEGER NOT NULL,
  status VARCHAR(20) DEFAULT 'AVAILABLE', -- AVAILABLE, TEMP_HOLD, RESERVED
  row_number INTEGER,
  seat_position INTEGER,
  version INTEGER DEFAULT 0, -- 낙관적 락
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(concert_id, seat_number)
);
```

#### 3. temp_seat_holds (임시 좌석 점유)
```sql
CREATE TABLE temp_seat_holds (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  seat_id UUID REFERENCES seats(id) ON DELETE CASCADE,
  session_id VARCHAR(100) NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(seat_id)
);
```

#### 4. bookings (예약)
```sql
CREATE TABLE bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_number VARCHAR(20) UNIQUE NOT NULL,
  concert_id UUID REFERENCES concerts(id),
  name_encrypted VARCHAR(200) NOT NULL,
  phone_encrypted VARCHAR(200) NOT NULL,
  email_encrypted VARCHAR(200) NOT NULL,
  password_hash VARCHAR(100) NOT NULL,
  total_amount INTEGER NOT NULL,
  status VARCHAR(20) DEFAULT 'CONFIRMED', -- CONFIRMED, CANCELLED, COMPLETED
  cancelled_at TIMESTAMPTZ,
  cancel_reason VARCHAR(100),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_bookings_phone ON bookings(phone_encrypted);
```

#### 5. booking_seats (예약 좌석)
```sql
CREATE TABLE booking_seats (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID REFERENCES bookings(id) ON DELETE CASCADE,
  seat_id UUID REFERENCES seats(id),
  seat_number VARCHAR(10) NOT NULL,
  grade VARCHAR(10) NOT NULL,
  price INTEGER NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### 6. payments (결제)
```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID REFERENCES bookings(id),
  payment_key VARCHAR(200) UNIQUE NOT NULL, -- 결제 게이트웨이 키
  amount INTEGER NOT NULL,
  method VARCHAR(50), -- CARD, BANK, etc.
  status VARCHAR(20) DEFAULT 'PENDING', -- PENDING, APPROVED, FAILED
  approved_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### 7. refunds (환불)
```sql
CREATE TABLE refunds (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  booking_id UUID REFERENCES bookings(id),
  payment_id UUID REFERENCES payments(id),
  refund_amount INTEGER NOT NULL,
  fee INTEGER DEFAULT 0,
  status VARCHAR(20) DEFAULT 'PENDING', -- PENDING, APPROVED, COMPLETED
  approved_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 비기능적 요구사항

### 성능
- **동시 접속**: 1,000명 이상 처리
- **페이지 로딩**: 3초 이내 (First Contentful Paint)
- **좌석 선택 반응**: 1초 이내
- **예약 처리**: 5초 이내
- **API 응답 시간**: 95th percentile 500ms 이하

### 확장성
- 콘서트 수: 무제한 (페이지네이션)
- 동시 예약 처리: 수평 확장 가능 (Stateless)
- 좌석 레이아웃: JSON 기반 동적 생성

### 가용성
- **목표**: 99.9% (월 43분 이하 다운타임)
- **백업**: 일일 자동 백업 (Supabase)
- **복구**: RPO 1시간, RTO 4시간

### 사용성
- **예약 완료**: 3단계 이내 (좌석 선택 → 정보 입력 → 결제)
- **모바일 최적화**: 터치 인터페이스, 반응형 디자인
- **접근성**: WCAG 2.1 AA 준수 (P1)
- **브라우저 지원**: Chrome, Safari, Firefox 최신 2개 버전

### 보안
- **개인정보 보호**: GDPR, 개인정보보호법 준수
- **PCI-DSS**: 결제 정보 처리 (게이트웨이 위임)
- **취약점 점검**: OWASP Top 10 대응
- **암호화**: 전송 중(TLS 1.3), 저장 시(AES-256)

---

## 우선순위 및 로드맵

### Phase 1: MVP (P0 - 4주)
- ✅ 콘서트 목록 조회
- ✅ 콘서트 상세 페이지
- ✅ 좌석 선택 시스템 (기본)
- ✅ 예약 및 결제
- ✅ 예약 조회 (휴대폰 + 비밀번호)
- ✅ 예약 취소

### Phase 2: Enhancement (P1 - 2주)
- ⬜ 검색 및 필터링
- ⬜ 타이머 고급 기능 (연장 옵션)
- ⬜ 좌석 충돌 처리 개선
- ⬜ CAPTCHA 추가
- ⬜ 접근성 개선

### Phase 3: Nice-to-Have (P2 - 추후)
- ⬜ 티켓 다운로드/출력
- ⬜ 소셜 공유
- ⬜ FAQ 및 챗봇
- ⬜ 휴대폰 인증 (비밀번호 분실 시)
- ⬜ 예약 확인 이메일/SMS

---

## 제약사항

### 기술적 제약
- 결제는 토스페이먼츠 단일 게이트웨이
- 실시간 통신은 Supabase Realtime 사용
- 모바일 앱 없음 (웹 우선)

### 비즈니스 제약
- 국내 시장만 지원 (한국어)
- 회원 시스템 없음 (비회원 전용)
- 취소는 공연 24시간 전까지

### 운영 제약
- 고객 지원: 이메일/전화만 (라이브 챗 없음)
- 비밀번호 분실 시 고객센터 수동 처리

---

## 성공 지표 (KPI)

### 사용자 지표
- **예약 전환율**: 30% 이상 (방문자 → 예약 완료)
- **예약 완료 시간**: 평균 5분 이내
- **예약 취소율**: 5% 이하

### 기술 지표
- **페이지 로딩 속도**: 평균 2초 이하
- **에러율**: 0.1% 이하
- **좌석 충돌 발생률**: 1% 이하

### 비즈니스 지표
- **월 예약 건수**: 1,000건 이상 (6개월 목표)
- **결제 성공률**: 95% 이상
- **고객 만족도**: 4.5/5.0 이상

---

## 위험 관리

### 주요 위험 및 대응

| 위험 | 영향도 | 확률 | 대응 방안 |
|------|--------|------|----------|
| **동시 예약 충돌** | 높음 | 중간 | 낙관적 락, 트랜잭션 격리 |
| **결제 게이트웨이 장애** | 높음 | 낮음 | 재시도 로직, 에러 핸들링 |
| **좌석 임시 점유 누수** | 중간 | 중간 | 자동 해제 배치 작업 |
| **비밀번호 분실** | 중간 | 높음 | 고객센터 프로세스 정립 |
| **DDoS 공격** | 높음 | 낮음 | Cloudflare, Rate Limiting |
| **개인정보 유출** | 높음 | 낮음 | 암호화, 보안 감사 |

---

## 부록

### A. 용어 정의
- **임시 점유**: 사용자가 좌석 선택 시 다른 사용자가 선택하지 못하도록 일시적으로 잠금
- **낙관적 락**: 충돌이 드물다고 가정하고 버전 관리로 충돌 감지
- **예약 번호**: 예약을 고유하게 식별하는 번호 (UUID 또는 순번)
- **비밀번호**: 예약 조회용 4-6자리 숫자 (계정 비밀번호 아님)

### B. 참고 문서
- [Supabase 공식 문서](https://supabase.com/docs)
- [Hono 공식 문서](https://hono.dev/)
- [토스페이먼츠 개발자 가이드](https://docs.tosspayments.com/)
- [shadcn-ui 컴포넌트](https://ui.shadcn.com/)

### C. 연락처
- **Product Owner**: [이름] ([이메일])
- **Tech Lead**: [이름] ([이메일])
- **고객 지원**: support@concertbooking.com

---

**문서 버전**: 1.0
**작성일**: 2025-10-15
**최종 수정일**: 2025-10-15
**작성자**: AI Assistant (Senior Developer)
