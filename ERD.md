# Quno ERD

## ERD

<img width="1000" height="1800" alt="quno-erd" src="https://github.com/user-attachments/assets/54e92332-8b08-4ca0-9b6f-6a192a1271e2" />

## DDL

```sql
-- 1) users
CREATE TABLE users (
    id              BIGSERIAL PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    nickname        VARCHAR(50) NOT NULL,
    avatar_url      TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
    -- 실제로는 유저 삭제보단 is_active=false + 익명화가 많음
);

-- 2) tags
CREATE TABLE tags (
    id            BIGSERIAL PRIMARY KEY,
    name          VARCHAR(50) NOT NULL,
    slug          VARCHAR(50) NOT NULL,
    description   TEXT,
    deleted_at    TIMESTAMP NULL,              -- soft delete
    created_at    TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX uq_tags_name ON tags(name) WHERE deleted_at IS NULL;
CREATE UNIQUE INDEX uq_tags_slug ON tags(slug) WHERE deleted_at IS NULL;


-- 3) questions (질문 뼈대 + soft delete)
CREATE TABLE questions (
    id                  BIGSERIAL PRIMARY KEY,
    author_id           BIGINT NOT NULL,
    title               VARCHAR(255) NOT NULL,   -- 최신 버전 제목 캐시
    status              VARCHAR(20) NOT NULL DEFAULT 'OPEN',
    latest_version_id   BIGINT,                  -- FK → question_versions(id) (뒤에서 추가)
    accepted_answer_id  BIGINT,                  -- FK → answers(id) (뒤에서 추가)
    deleted_at          TIMESTAMP NULL,          -- soft delete
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    CONSTRAINT fk_questions_author
        FOREIGN KEY (author_id) REFERENCES users(id) -- ON DELETE NO ACTION (기본)
);

CREATE INDEX idx_questions_author_id ON questions(author_id);
CREATE INDEX idx_questions_status ON questions(status);
CREATE INDEX idx_questions_not_deleted ON questions(id) WHERE deleted_at IS NULL;


-- 4) question_versions (버전은 삭제 거의 안하지만, 혹시 몰라 soft delete)
CREATE TABLE question_versions (
    id              BIGSERIAL PRIMARY KEY,
    question_id     BIGINT NOT NULL,
    version_number  INT NOT NULL,          -- 1, 2, 3 ...
    title           VARCHAR(255) NOT NULL,
    body_markdown   TEXT NOT NULL,
    environment     TEXT,
    logs            TEXT,
    created_by      BIGINT NOT NULL,
    deleted_at      TIMESTAMP NULL,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    CONSTRAINT fk_qv_question
        FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE RESTRICT,
    CONSTRAINT fk_qv_created_by
        FOREIGN KEY (created_by) REFERENCES users(id) ON DELETE RESTRICT
);

CREATE UNIQUE INDEX uq_question_versions_qid_version
  ON question_versions(question_id, version_number);

CREATE INDEX idx_question_versions_qid ON question_versions(question_id);
CREATE INDEX idx_question_versions_not_deleted
  ON question_versions(id) WHERE deleted_at IS NULL;


-- 5) answers (답변도 soft delete)
CREATE TABLE answers (
    id              BIGSERIAL PRIMARY KEY,
    question_id     BIGINT NOT NULL,
    author_id       BIGINT NOT NULL,
    body_markdown   TEXT NOT NULL,
    is_accepted     BOOLEAN NOT NULL DEFAULT FALSE,
    deleted_at      TIMESTAMP NULL,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    CONSTRAINT fk_answers_question
        FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE RESTRICT,
    CONSTRAINT fk_answers_author
        FOREIGN KEY (author_id) REFERENCES users(id) ON DELETE RESTRICT
);

CREATE INDEX idx_answers_question_id ON answers(question_id);
CREATE INDEX idx_answers_author_id ON answers(author_id);
CREATE INDEX idx_answers_not_deleted ON answers(id) WHERE deleted_at IS NULL;


-- 6) question_tags (조인 테이블 → 여기엔 ON DELETE CASCADE 써도 됨)
CREATE TABLE question_tags (
    question_id  BIGINT NOT NULL,
    tag_id       BIGINT NOT NULL,
    PRIMARY KEY (question_id, tag_id),
    CONSTRAINT fk_question_tags_question
        FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE CASCADE,
    CONSTRAINT fk_question_tags_tag
        FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

CREATE INDEX idx_question_tags_tag_id ON question_tags(tag_id);


-- 7) user_tag_follows (조인 테이블, hard delete)
CREATE TABLE user_tag_follows (
    user_id      BIGINT NOT NULL,
    tag_id       BIGINT NOT NULL,
    created_at   TIMESTAMP NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, tag_id),
    CONSTRAINT fk_user_tag_follows_user
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_user_tag_follows_tag
        FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

CREATE INDEX idx_user_tag_follows_tag_id ON user_tag_follows(tag_id);


-- 8) watches (와드, 조인 테이블, hard delete)
CREATE TABLE watches (
    user_id      BIGINT NOT NULL,
    question_id  BIGINT NOT NULL,
    created_at   TIMESTAMP NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, question_id),
    CONSTRAINT fk_watches_user
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_watches_question
        FOREIGN KEY (question_id) REFERENCES questions(id) ON DELETE CASCADE
);

CREATE INDEX idx_watches_question_id ON watches(question_id);


-- 9) notifications (실무에서 FK를 빼는 것도 자주 하는 편)
CREATE TABLE notifications (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT NOT NULL,
    type            VARCHAR(50) NOT NULL,      -- 'QUESTION_REVISION', 'NEW_ANSWER', 'ANSWER_ACCEPTED', ...
    question_id     BIGINT,
    answer_id       BIGINT,
    payload_json    JSONB,
    is_read         BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    -- FK는 user 쪽만 강제하고, question/answer는 옵션
    CONSTRAINT fk_notifications_user
        FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
    -- question_id, answer_id는 FK 없이 운영해도 됨 (옵션)
);

CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_is_read ON notifications(user_id, is_read);

-- questions.latest_version_id → question_versions(id)
ALTER TABLE questions
    ADD CONSTRAINT fk_questions_latest_version
    FOREIGN KEY (latest_version_id) REFERENCES question_versions(id)
    ON DELETE SET NULL;

-- questions.accepted_answer_id → answers(id)
ALTER TABLE questions
    ADD CONSTRAINT fk_questions_accepted_answer
    FOREIGN KEY (accepted_answer_id) REFERENCES answers(id)
    ON DELETE SET NULL;

```

