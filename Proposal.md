# Quno – 소프트웨어 엔지니어링 지식 기반 Q&A 플랫폼 기획서

## 🧬 Quno 핵심 철학: “질문 카드는 살아있어야 한다”

> **질문은 던져지고 끝나는 것이 아니라,
> 지속적으로 변하고 진화하고 연결되는 ‘살아있는 지식체’이다.**

기존 Q&A 서비스는 질문이 올라온 그 순간부터 **정지된 문서**가 되고, 답변이 달리면 사실상 끝나버린다.

하지만 Quno의 질문은 **살아있는 오브젝트(Living Knowledge Object)**이며, 시간이 흐르면서 계속 **움직이고, 자라고, 합쳐지고, 조각나고, 버전업**된다.

---

## 0. **서비스 핵심 컨셉 정의**

Quno는 기존 Q&A 서비스(SO), 기술 블로그, GitHub 이슈, Jira, 커뮤니티 기능을 하나로 통합한
 **“지식의 생성–협업–진화 플랫폼”**이다.

핵심은 4가지:

1. **Question Pull Request(QPR)**
   → 질문/답변을 GitHub PR 구조처럼 리비전·리뷰·승인 과정으로 관리
2. **Knowledge Graph 기반 지능형 추천·분류·진화**
   → 질문/에러/아키텍처/버전/사용자/조직이 모두 지식 그래프 노드로 연결
3. **Super Answer + Version Branching**
   → 여러 질문이 모여 클러스터가 되고, 그 클러스터에 대표 해결책(SA)이 자동 생성·개정
4. **Daily Dashboard + Flow(Tech Reels) + Personalization**
   → 개발자가 매일 들어와야 할 “기술 뉴스·트렌드·Spike 감지”를 제공하는 홈 화면

---

## 1. **핵심 기능 요약**

| 구분        | 핵심 기능                                                    |
| ----------- | ------------------------------------------------------------ |
| 질문 관리   | QPR(Question Pull Request), 리비전, 리뷰 요청, 추가정보 요청 |
| 답변 구조   | 버전별 답변, 리뷰, 채택, regression test                     |
| 지식 구조   | knowledge graph, cluster, topic, tag, error code index       |
| 개인화      | 태그/토픽/사용자 팔로우, 조직 기반 전문가 추천               |
| 알림        | QunoBot(지식 업데이트 알림), Watch(와드), Direct Ask         |
| UI          | 신문형 대시보드, Quno Flows(지식 릴스), 혼합형 피드          |
| 전문가 기능 | Direct Ask, QPR reviewer, 조직 기반 전문가 추천              |
| 조직 기능   | 회사·학교 기반 사용자 연결, 내부 트렌드 인사이트             |

---

## 2. **질문(Q) 작성 및 관리 – QPR (Question Pull Request)**

### 2.1. 질문 생성(QPR Open)

필수 정보:

- 제목
- 본문
- 환경(언어/프레임워크 버전)
- 실행 로그/에러 메시지
- 상황 설명
- 아키텍처 캔버스(선택)

질문이 생성되면 **QPR #번호가 부여**되고 상태는:

> **OPEN**

타임라인 시작:

- Qv1(질문 버전 1) 생성 기록

---

### 2.2. 답변자의 “추가 정보 요청”(Review)

답변자가 단순 댓글 대신 **리뷰 요청** 형태로 추가 요구 가능.

요구 유형:

- 환경 정보
- 전체 로그
- 아키텍처 다이어그램
- 재현 단계
- 스크린샷/영상
- 설정 파일

질문 상태:

> **NEEDS_INFO**

리뷰 요청은 QPR 타임라인에 기록됨.

---

### 2.3. 질문자 수정 → 새로운 버전 생성 (Qv2, Qv3…)

질문은 덮어쓰지 않고 **새 버전 생성** 방식.

작업 흐름:

1. "질문 업데이트(새 버전)" 클릭
2. 기존 Qv1 자동 로드
3. 정보 추가
4. Commit + diff 생성
5. `READY_FOR_REVIEW` 상태로 변경

리뷰 요청 체크리스트가 자동으로 반영됨.

---

### 2.4. 답변 작성 → 버전 기반 연결

답변은 특정 질문 버전에 매핑됨:

```
answer.target_question_version_id = Qv2
```

추후 Qv3가 생기면 Qv2 기반 답변은:

- “이전 버전 기준 답변” 표시
- 필요시 regression 표시

------

## 2.5. 질문 상태 흐름

```
OPEN
 → NEEDS_INFO
 → READY_FOR_REVIEW
 → IN_REVIEW
 → ANSWERED
 → RESOLVED / CLOSED
```

## 3. **지식 구조 – Knowledge Graph & Cluster**

Quno의 모든 객체는 그래프 노드가 된다.

### 3.1. 노드 종류

- Question
- Question Version
- Answer
- User
- Organization(회사/학교)
- Tag/Topic
- Error code
- Concept node
- Super Answer
- Architecture Component

### 3.2. Cluster 구조

유사 질문들이 자동으로 묶여 cluster 생성.

Cluster 기준:

- 에러 코드
- stacktrace fingerprint
- 아키텍처 패턴
- 태그/토픽
- 기술 버전

Cluster는 Super Answer 생성의 토대가 된다.

---

## 4. **Super Answer – 집단지성 대표 해결책**

여러 질문 + 답변 조각 → 하나의 대표 해결책 문서.

### 4.1. Super Answer 생성 트리거

- cluster 크기 증가
- 유사 해결책 다수 등장
- 전문가 Upvote
- QunoBot가 “통합 가능” 판단

### 4.2. Super Answer 특징

- versioning(v1 → v2 → v3…)
- diff 제공
- 관련 질문 모두 연결
- AI와 전문가 공동 편집

### 4.3. 질문 페이지에서 노출

> “이 문제는 Super Answer로 정리되어 있습니다.”

---

## 5. **지식 검색 – Error Code / 버전 기반 검색**

사용자가 붙여넣은 에러를 분석해 자동 구조화:

입력 예:

```
ORA-12154: TNS:could not resolve the connect identifier specified
```

분석 결과:

- error_code: ORA-12154
- category: Oracle DB
- similarity match cluster
- 관련 Super Answer 추천

---

## 6. **아키텍처 캔버스 – 장애/병목 질문 전용 기능**

장애 분석 질문에 필수 제공되는 시각 도구.

### 6.1. 입력 방식

1. 이미지 업로드(OCR/객체 추출)
2. 드래그형 다이어그램 에디터 제공
3. IaC(Terraform/K8s YAML) → 자동 다이어그램 생성

### 6.2. 그래프 통합

모든 노드는 지식 그래프에 반영되어
 유사 아키텍처 문제 탐색 가능.

---

## 7. **개인화 시스템 – Follow, Tags, Topics**

사용자는 3가지 단위를 팔로우할 수 있다:

### 1) 사람

전문가/선배 개발자/동료

### 2) 태그(언어/프레임워크/에러)

예: #Kotlin, #Spring, #ORA-12154

### 3) 토픽(cluster 단위)

“Kotlin Concurrency”, “React SSR”

이 팔로우 데이터는:

- 피드 추천
- Direct Ask 추천
- 대시보드 헤드라인
  에 모두 반영됨.

---

## 8. **조직 기반 기능 – 회사·학교·커뮤니티 네트워크**

사용자가 소속된 조직 정보를 선택적으로 공개.

기능:

- 같은 회사/학교/커뮤니티 전문가 우선 추천
- Direct Ask 자동 할인 또는 무료 제공
- “우리 회사/학교에서 많이 발생한 문제” 인사이트 노출

이 관계는 graph의 신뢰 노드로 사용됨.

---

## 9. **알림 시스템 – QunoBot + Watch(Ward)**

### 9.1. Watch(와드)

질문을 구독하는 기능.

이벤트 종류:

- 새 답변
- 답변 리비전
- 질문 리비전
- Super Answer 업데이트
- regression/outdated 발생
- cluster 변화

### 9.2. QunoBot

Dependabot의 지식 버전.

알림 트리거:

- 기술 버전 업데이트
- cluster spike
- Super Answer 개정
- 답변 outdated 판정
- 유사 사례 발견

---

## 10. **Direct Ask – 프리미엄 전문가 요청 기능**

### 흐름:

1. 질문에서 “Direct Ask” 선택
2. 추천 전문가(기술 기반 + 조직 기반) 제시
3. 수락 시 질문 상태: `IN_PROGRESS_BY_EXPERT`
4. QPR 플로우로 진행
5. 해결 시 전문가 평판 상승 + 보상

조직 기반 Direct Ask는 무료 or 할인 적용 가능.

---

## 11. **Daily Dashboard – 신문형 홈 화면**

매일 갱신되는 기술 뉴스.

**섹션 구성:**

### 1) 오늘의 기술 헤드라인(Top News)

문제 spike 기반 주요 토픽 1~3개

### 2) Sub Headlines

내 스택/업종 기반 추천 3개

### 3) Graphic Story

- cluster 증가 그래프
- 아키텍처 병목 지도
- error trend map

### 4) Personalized Column

- My Radar
- My Learning
- My Cluster Trend

### 5) QunoBot Updates

- regression
- Super Answer v업데이트
- Direct Ask 진행 상황

---

## 12. **Quno Flow(Tech Reels) – 스와이프로 보는 기술 인사이트**

릴스 형태의 카드형 콘텐츠:

카드 종류:

- 에러 spike 카드
- 내 스택 핫이슈
- 기술 팁
- 아키텍처 병목
- Super Answer 요약
- Direct Ask 업데이트
- 조직 기반 인사이트

**UX**

- 위/아래 스와이프 → 다음 인사이트
- 좋아요/저장/와드 버튼
- 카드 펼치면 관련 질문 페이지로 이동

---

## 13. **피드 – 질문 + Flow + Super Answer가 섞인 종합 콘텐츠 스트림**

피드에는 다음이 모두 등장:

- 질문(Q)
- 간단 QPR 진행 상황
- Flow 카드
- Super Answer
- 조직 기반 추천
- Direct Ask 관련

사용자 스택 + 팔로우 기반으로 순서가 재구성됨.

---

## 14. **데이터 모델 개념 스케치**

### 주요 테이블/노드:

- question
- question_version
- answer
- requested_info
- review_request
- user
- organization
- tag
- topic_cluster
- super_answer
- ward(watch)
- direct_ask_request
- architecture_node / edge
- event_log(QunoBot)

지식 그래프는 Neo4j-like 구조 또는 내부 그래프 인덱스 사용.

---

## 15. **수익 모델 요약**

### 프리미엄(Premium)

- Direct Ask 크레딧
- 고급 대시보드 인사이트
- 질문/답변 리비전 diff 상세 보기
- Flow 고급 필터
- Watch+ 기능

### 기업(Teams)

- 조직 기반 전문가 추천
- 사내 문제 인사이트
- Private QPR 공간
- Direct Ask 무료

