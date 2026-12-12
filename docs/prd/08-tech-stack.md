# 08. 기술 스택

| 제품 | 버전 | 최종 수정 | 관련 가설 |
|---|---|---|---|
| 퀵용병 (QuickSub) | 0.1 | 2026-12-12 | 전체 |

선택 원칙: ① 2주 내 첫 사용자 도달 ② 분석 이벤트 심기 쉬움 ③ Feature Flag 가능 ④ 팀이 이미 아는 것 ⑤ 무료/종량제 시작

## 1. 아키텍처 개요

```mermaid
flowchart LR
  U[팀 주장 / 대기 용병<br/>모바일 웹 PWA] --> FE[Next.js App Router<br/>Vercel 호스팅]
  FE --> SB[(Supabase<br/>Postgres + Auth)]
  FE --> NOTI[카카오톡 오픈채팅 /<br/>Solapi 알림톡 API]
  FE -. 이벤트 · Flag .-> PH[PostHog Cloud<br/>분석 + Feature Flag]
  GH[GitHub Actions<br/>일일 지표 배치] --> PH
  GH --> IS[GitHub Issue<br/>임계값 미달 자동 알림]
```

## 2. 계층별 스택

| 계층 | 선택 | 선택 근거 (MVP 관점) | 검토한 대안 | 월 비용 (예상) | 리스크 / 전환 조건 |
|---|---|---|---|---|---|
| 프론트엔드 | Next.js 14 (React + TypeScript) + Tailwind CSS + shadcn/ui | 원칙 ①·④: 개발자가 이미 익숙한 React 생태계로 랜딩 페이지와 신청 폼을 단일 저장소에서 5일 내 구축 가능하며 카톡 인앱 브라우저 반응형 대응이 빠름 | Bubble / Softr (노코드로 빠르지만 커스텀 PostHog 이벤트 속성 삽입과 세밀한 모바일 UX 제어에 제약이 있어 기각) | $0 (오픈소스 무료, https://nextjs.org/ 2026-12-12 확인) | 복잡도 증가 시에도 유지하되, 네이티브 푸시가 필수화되면 MS3 이후 React Native(Expo) 래핑 검토 |
| 백엔드 / API | Next.js Route Handlers + Supabase Edge Functions (MS1까지는 운영자 수동 Wizard of Oz 병행) | 원칙 ①·⑤: 별도 백엔드 서버(Spring/FastAPI) 구축·운영 인력(0.5 FTE) 없이 서버리스 함수만으로 폼 접수와 상태 조회 API를 즉시 제공 | FastAPI / Spring Boot 자체 구축 (정교한 매칭 알고리즘에 유리하나 초기 세팅과 서버 관리 비용이 과도해 MS2까지 연기) | $0 (Supabase Free Tier 월 50만 Edge Function 호출 포함, https://supabase.com/pricing 2026-12-12 확인) | 동시 급구 요청이 일 50건을 초과하거나 실시간 거리·매칭 스코어링 연산이 길어지면 MS2에서 FastAPI 서버 분리 |
| 데이터 | Supabase PostgreSQL | 원칙 ②·⑤: 급구 요청, 대기 용병, 매칭 수락 시간차(30분·15분 이내 여부)를 SQL 쿼리로 정확히 집계하고 코호트 분석하기에 관계형 DB가 필수적임 | Firebase Firestore (실시간 동기화는 편하나 시간차 통계 및 다중 조건 필터링 쿼리가 불리하여 기각) | $0 (Free Tier 500MB DB 스토리지 포함, https://supabase.com/pricing 2026-12-12 확인) | DB 용량 500MB 초과 또는 일일 활성 연결 수 한도 도달 시 Supabase Pro($25/월)로 전환 |
| 인증 | 비밀번호 없는 연락처/일회용 매직 링크 토큰 (Supabase Auth 기반) | 원칙 ①: 경기 3시간 전 급박한 팀 주장이 회원가입·비밀번호 설정 단계에서 이탈하지 않도록 고유 요청 토큰 URL 방식으로 마찰 최소화 | 카카오 소셜 로그인 단독 (비즈니스 앱 검수 및 동의항목 심사 기간 3~5일이 소요되어 2주 MVP 일정에 불리하여 후순위 배치) | $0 (Free Tier MAU 50,000명까지 무료, https://supabase.com/pricing 2026-12-12 확인) | 용병 노쇼 방지 및 실명 신뢰도 검증이 핵심 병목으로 확인되면 MS2에서 카카오 싱크 소셜 로그인 도입 |
| 호스팅 / 배포 | Vercel (Hobby 플랜) | 원칙 ①·⑤: GitHub main 브랜치 푸시 시 1분 내 자동 배포되며 PR별 Preview URL을 생성해 지인·주장 테스트 링크 공유에 최적 | AWS EC2 / Lightsail (인프라 설정 및 HTTPS 인증서 갱신에 시간이 걸리고 고정비가 발생해 기각) | $0 (Hobby 개인/비상업 프로토타입 무료, https://vercel.com/pricing 2026-12-12 확인) | 유료 수익 모델(M5) 상용화 전환 시 Vercel Pro($20/월) 또는 Cloudflare Pages로 이전 |
| 분석 · 실험 | PostHog Cloud + GitHub Actions 메트릭 스크립트 | 원칙 ②·③·⑤: 이벤트 퍼널(M1~M3), 주간 리텐션(M4), Feature Flag(인센티브 문구 A/B 테스트)를 무료 한도 내에서 단일 SDK로 모두 해결 가능 | Google Analytics 4 (페이지뷰 위주라 Feature Flag 기능이 없고 코호트·시간차 커스텀 분석이 불편하여 기각) | $0 (월 100만 이벤트 및 100만 Feature Flag 요청 무료, https://posthog.com/pricing 2026-12-12 확인) | 월 이벤트 100만 건 초과 시 샘플링 적용 또는 오픈소스 셀프호스팅 전환 |
| CI/CD | GitHub Actions + `validate_prd.py` | 원칙 ②·④: 코드 테스트·빌드와 더불어 PRD 문서 정합성 검증 및 일일 지표 임계값 체크 워크플로우를 추가 비용 없이 자동화 | Jenkins / CircleCI (별도 서버 유지비와 설정 공수가 불필요하게 큼) | $0 (Public 저장소 무료 / Private 월 2,000분 무료, https://github.com/pricing 2026-12-12 확인) | 빌드 시간이 월 무료 한도를 넘길 경우 워크플로우 캐싱 적용 |

### ADR-1: 백엔드 자동 매칭 엔진 대신 MS0~MS1 동안 Wizard of Oz + Supabase 구성 채택
- 상황: 1인 개발자(주 20시간)가 2주 내에 첫 실제 급구 매칭 15건을 성사시켜 가장 위험한 가설(H1, H2)을 검증해야 하며, 별도 백엔드 인력이 없음.
- 결정: 복잡한 거리 계산·자동 푸시 엔진을 개발하지 않고, Next.js + Supabase로 접수·수락 기록만 남기며 실제 용병 탐색과 카톡 전달은 운영자가 수동(Wizard of Oz)으로 처리한다.
- 결과: 개발 기간을 14일에서 5일로 단축하고 인프라 비용 $0으로 즉각 시장 검증에 착수 가능. 단, 동시 요청 10건 이상 폭주 시 운영자 수동 처리 피로도가 발생함.
- 되돌릴 조건: 주간 급구 요청이 20건을 돌파하거나 운영자 수동 전달 지연으로 30분 내 성사율(M2)이 10%p 이상 하락하는 경우 즉시 MS2 자동 알림톡 파이프라인으로 전환.

## 3. 분석 · 실험 · Feature Flag

- 이벤트 수집: PostHog JS SDK — `04-requirements.md` §3 이벤트 표의 4개 이벤트(`urgent_request_submitted`, `sub_waitlist_registered`, `sub_offer_accepted`, `captain_link_shared`)를 표준 스키마로 전송
- Feature Flag: PostHog Feature Flag(`sub_incentive_copy_v2`) — 대기 용병 제안 카드에서 '참가비 50% 할인' vs '당일 급구 무료 참가' 문구를 50:50 비율로 분기 노출하여 M3 수락률 차이 검증
- 일일 지표 수집: GitHub Actions `.github/workflows/metrics.yml` — 매일 09:00 KST에 PostHog API에서 전일 M1~M3 수치를 조회하고, 실패 임계값(M2 < 35% 또는 M3 < 20%) 미달 시 `pivot-alert` 라벨이 붙은 GitHub Issue를 자동 생성
- 코호트: 첫 급구 요청 주차(Weekly Cohort) 기준 D7 / D14 / D30 재요청 리텐션 추적

## 4. 지금 하지 않을 것

| 하지 않을 것 | 다시 검토할 조건 |
|---|---|
| 네이티브 iOS / Android 앱 개발 및 앱스토어 출시 | 모바일 웹(PWA)에서 D30 재요청 리텐션 30% 이상이 검증되고 주간 활성 팀이 100팀을 돌파할 때 |
| 실시간 GPS 기반 자동 용병 매칭 추천 알고리즘 | MS1에서 수동(Wizard of Oz) 매칭으로 H1·H2가 검증되고 주간 요청이 20건을 넘어 수동 처리가 병목이 될 때 |
| 인앱 결제(PG 연동) 및 예치금/정산 에스크로 시스템 | MS3에서 유료 수수료 결제 의향(M5) 설문 및 수동 계좌이체 테스트로 지불 의사가 40% 이상 확인된 후 |
| 자체 회원 인증 서버 및 복잡한 팀 관리(전술판·출석부) 기능 | 단일 급구 매칭 PMF 달성 후 팀 단위 정기 구독(P3) 모델로 확장할 때 |