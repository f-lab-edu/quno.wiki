# Domain Design

> 기준:
>
> * 핵심 철학: “질문카드는 살아있어야 한다(버전업/뭉치기/움직임)”
> * MVP 우선: 질문·리비전·답변·태그·와드 + 나중에 확장 가능한 구조

<img width="1536" height="1024" alt="quno-domain-diagram" src="https://github.com/user-attachments/assets/a0e57db4-a597-4108-9f8c-87987d517077" />

---

## 1. 먼저 큰 덩어리부터 – Bounded Context 나누기

일단 도메인을 너무 한 덩어리로 시작하면 바로 지옥이라,
역할별로 이렇게 나눠보자:

1. **Questioning Context**

   * 질문 카드(QPR), 버전, 상태, 태그, 와드(Watch)
2. **Answering Context**

   * 답변, 답변 평가(좋아요, 채택)
3. **Knowledge Context** (2단계 이후 확장)

   * 클러스터(유사 질문 묶음), Super Answer, 그래프
4. **Engagement Context**

   * 팔로우(사람/태그/토픽), 개인화용 preference
5. **Identity Context**

   * 사용자, 조직(회사/학교), 권한/역할
6. **Notification Context**

   * 와드 알림, QunoBot 이벤트, 푸시/이메일 설정

MVP 기준으로는 **1 + 2 + 5 + (조금의 4 + 6)** 정도만 제대로 잡으면 됨.

---

## 2. Questioning Context – 이게 코어 도메인

### 2.1 Aggregate: `QuestionCard` (질문 카드 = QPR 루트)

**역할**

* “살아있는 질문”의 뿌리.
* 버전들, 상태, 태그, 와드, 메타데이터를 품고 있는 Aggregate Root.

**핵심 필드 예시**

* `QuestionCard`

  * `id: QuestionId`
  * `authorId: UserId`
  * `currentVersionId: QuestionVersionId`
  * `status: QuestionStatus`

    * OPEN / RESOLVED / CLOSED / ARCHIVED / OUTDATED …
  * `tags: Set<TagId>`
  * `createdAt`
  * `updatedAt`

**행위 예시**

* `addVersion(QuestionVersionDraft)`
* `changeStatus(newStatus)`
* `addTag(tagId)` / `removeTag(tagId)`

---

### 2.2 Entity: `QuestionVersion`

**역할**

* Qv1, Qv2, Qv3… 각각을 표현
* 수정 이력(diff) 기반의 실제 “텍스트/내용” 보관 위치

**필드**

* `id: QuestionVersionId`
* `questionId: QuestionId`
* `title: String`
* `body: String`
* `environment: EnvironmentInfo` (언어/프레임워크/버전 등)
* `errorSnapshot: ErrorSnapshot?` (에러 메시지/코드)
* `attachments: List<AttachmentId>` (이미지/로그 파일 등)
* `createdAt`
* `createdBy: UserId`

**Value Object 예:**

* `EnvironmentInfo`

  * `language: String?` (Kotlin/TypeScript…)
  * `framework: String?` (Spring Boot/React…)
  * `runtimeVersion: String?` (JDK 17, Node 18)

* `ErrorSnapshot`

  * `errorCode: String?` (ORA-12154, HTTP 401 등)
  * `errorType: String?` (NullPointerException, TimeoutException 등)
  * `rawMessage: String`

---

### 2.3 Entity: `QuestionWatch` (와드)

질문 하나에 수많은 사람이 와드를 박을 수 있으니,
`QuestionCard`와 분리하는 게 낫다 (읽기/쓰기 부하 측면에서도).

* `id: QuestionWatchId`
* `questionId: QuestionId`
* `userId: UserId`
* `createdAt`

행위:

* `watch(questionId, userId)`
* `unwatch(questionId, userId)`

이벤트:

* `QuestionUpdated`
* `AnswerAdded`
* `QuestionResolved`
  → Notification Context에서 와드 유저에게 알림.

---

### 2.4 Entity: `Tag`

* `id: TagId`
* `name: String` (kotlin, spring-boot, coroutine-cancel …)
* `type: TagType` (TECH, CONCEPT, ERROR, DOMAIN …)
* `description: String?`

QuestionCard에서 `Set<TagId>`로 참조.

---

## 3. Answering Context – 답변 & 평가

질문과 답변은 지금 단계에서는 같은 컨텍스트에 둬도 되는데,
개념상 분리해서 보는 게 깔끔하니까 따로 쓸게.

### 3.1 Aggregate: `Answer`

* `id: AnswerId`
* `questionId: QuestionId`
* `targetVersionId: QuestionVersionId` (어느 질문 버전에 대한 답변인지)
* `authorId: UserId`
* `body: String`
* `createdAt`
* `updatedAt`
* `isAccepted: Boolean`
* `upvoteCount: Int` (MVP에선 집계 필드로 두어도 됨)

행위:

* `edit(body)` (MVP에선 답변 리비전까지는 안 가도 됨)
* `accept()` / `unaccept()`
* `upvote()` / `downvote()`

---

### 3.2 Entity: `AnswerVote` (필요 시)

* `answerId: AnswerId`
* `userId: UserId`
* `value: +1/-1`

MVP에서는 단순 집계만 해도 되지만, 나중에 신뢰도, 추천 로직 위해선 테이블 필요.

---

## 4. Identity Context – User & Organization

### 4.1 Aggregate: `User`

* `id: UserId`
* `displayName: String`
* `email: Email`
* `profile: UserProfile`
* `organizations: Set<OrgMembership>`
* `roles: Set<UserRole>` (NORMAL, EXPERT, ADMIN 등)

`UserProfile` 예:

* `headline: String?`
* `bio: String?`
* `techStack: List<String>`

`OrgMembership`:

* `organizationId: OrganizationId`
* `type: OrgType` (COMPANY / SCHOOL / COMMUNITY)
* `displayName: String?` (예: 팀 이름)

---

### 4.2 Aggregate: `Organization`

* `id: OrganizationId`
* `name: String`
* `type: OrgType`
* `domain: String?` (회사 이메일 도메인 등)

나중에 “같은 회사/학교 선배에게 Direct Ask” 같은 기능 붙일 수 있음.

---

## 5. Engagement Context – 팔로우 & 개인화 최소 단위

MVP에서 완전 풀스펙 개인화까지는 아니어도,
**Follow 개념은 도메인에 미리 잡아두는 게 좋음.**

### 5.1 Entity: `UserFollow`

* `followerId: UserId`
* `targetUserId: UserId`
* `createdAt`

### 5.2 Entity: `TagFollow`

* `userId: UserId`
* `tagId: TagId`
* `createdAt`

나중에 `TopicFollow` (cluster 기반) 추가 가능.

---

## 6. Notification Context – 와드 + 기본 알림

MVP에선 “완전한 QunoBot” 말고,
**“이벤트 → 알림 생성 → 전달” 수준**만 있어도 충분.

### 6.1 Entity: `Notification`

* `id: NotificationId`
* `recipientId: UserId`
* `type: NotificationType`

  * QUESTION_UPDATED
  * NEW_ANSWER
  * ANSWER_ACCEPTED
  * QUESTION_RESOLVED
* `payload: Map<String, Any>` (questionId, answerId 등)
* `isRead: Boolean`
* `createdAt`

와드/팔로우/자기 질문/자기 답변 등에서 이벤트 발생 시 생성.

---

## 7. Knowledge Context – 이후 확장용(지금 구조만 잡아두기)

MVP에서 구현은 안 해도, 도메인 관점에서 자리만 잡아두자.

### 7.1 Aggregate: `QuestionCluster`

* `id: ClusterId`
* `topicKey: String` (예: “kotlin-coroutine-cancel”)
* `questionIds: Set<QuestionId>`
* `mainTags: Set<TagId>`
* `metrics: ClusterMetrics` (질문 수, 해결률 등)

### 7.2 Aggregate: `SuperAnswer` (나중)

* `id: SuperAnswerId`
* `clusterId: ClusterId`
* `version: Int`
* `body: String`
* `createdFromAnswerIds: Set<AnswerId>`
* `createdAt`
* `updatedAt`

---

## 8. 간단한 클래스 스케치 (Kotlin 느낌으로)

MVP 기준 핵심만 대충 스케치해보면:

```kotlin
data class QuestionCard(
    val id: QuestionId,
    val authorId: UserId,
    var currentVersionId: QuestionVersionId,
    var status: QuestionStatus,
    val tags: MutableSet<TagId>,
    val createdAt: Instant,
    var updatedAt: Instant,
)

data class QuestionVersion(
    val id: QuestionVersionId,
    val questionId: QuestionId,
    val title: String,
    val body: String,
    val environment: EnvironmentInfo?,
    val errorSnapshot: ErrorSnapshot?,
    val attachments: List<AttachmentId>,
    val createdBy: UserId,
    val createdAt: Instant,
)

data class Answer(
    val id: AnswerId,
    val questionId: QuestionId,
    val targetVersionId: QuestionVersionId,
    val authorId: UserId,
    var body: String,
    var isAccepted: Boolean,
    var upvoteCount: Int,
    val createdAt: Instant,
    var updatedAt: Instant,
)

data class QuestionWatch(
    val id: QuestionWatchId,
    val questionId: QuestionId,
    val userId: UserId,
    val createdAt: Instant,
)

data class Tag(
    val id: TagId,
    val name: String,
    val type: TagType,
    val description: String?,
)
```

이 정도면 **MVP 도메인 코드 뼈대**는 바로 짤 수 있을 거고,
추가로 QPR 리뷰, Super Answer, 클러스터, 조직 기반 Direct Ask 등은
여기에 자연스럽게 확장되는 구조야.

---

## 9. 정리

* **Aggregate Root 기준**

  * `QuestionCard`
  * `Answer`
  * `User`
  * (미래) `QuestionCluster`, `SuperAnswer`

* **핵심 Value Object**

  * `EnvironmentInfo`, `ErrorSnapshot`

* **관계**

  * QuestionCard ↔ QuestionVersion (1:N)
  * QuestionCard ↔ Answer (1:N)
  * QuestionCard ↔ Tag (N:M)
  * QuestionCard ↔ QuestionWatch (1:N)
  * User ↔ Question / Answer / Watch / Follow
