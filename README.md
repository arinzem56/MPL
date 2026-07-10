-- Data Science Project Portfolio Schema
-- PostgreSQL 14+
-- Tracks GitHub-hosted data science projects: datasets, experiments,
-- models, contributors, and tags.

CREATE EXTENSION IF NOT EXISTS "pgcrypto"; -- for gen_random_uuid()

-- ============================================================
-- CORE ENTITIES
-- ============================================================

CREATE TABLE projects (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    description     TEXT,
    github_url      TEXT UNIQUE,
    category        TEXT,                 -- e.g. 'nlp', 'computer-vision', 'time-series'
    status          TEXT NOT NULL DEFAULT 'active'
                    CHECK (status IN ('active', 'archived', 'in-progress', 'completed')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE datasets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    source          TEXT,                 -- e.g. 'kaggle', 'huggingface', 'internal'
    source_url      TEXT,
    format          TEXT,                 -- e.g. 'csv', 'parquet', 'json'
    size_mb         NUMERIC(12, 2),
    row_count       BIGINT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE experiments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'planned'
                    CHECK (status IN ('planned', 'running', 'completed', 'failed')),
    start_date      DATE,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE models (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    experiment_id   UUID NOT NULL REFERENCES experiments(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    algorithm       TEXT,                 -- e.g. 'random-forest', 'transformer'
    framework       TEXT,                 -- e.g. 'pytorch', 'scikit-learn'
    version         TEXT,
    file_path       TEXT,                 -- local or object-storage path to weights
    metrics         JSONB,                -- flexible metric bag: {"accuracy": 0.94, ...}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE contributors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    github_username TEXT UNIQUE,
    email           TEXT UNIQUE
);

CREATE TABLE tags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL UNIQUE
);

-- ============================================================
-- JUNCTION TABLES (many-to-many)
-- ============================================================

CREATE TABLE project_tags (
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    tag_id          UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (project_id, tag_id)
);

CREATE TABLE project_contributors (
    project_id      UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    contributor_id  UUID NOT NULL REFERENCES contributors(id) ON DELETE CASCADE,
    role            TEXT DEFAULT 'contributor'
                    CHECK (role IN ('owner', 'maintainer', 'contributor')),
    PRIMARY KEY (project_id, contributor_id)
);

-- ============================================================
-- INDEXES
-- ============================================================

CREATE INDEX idx_datasets_project_id      ON datasets(project_id);
CREATE INDEX idx_experiments_project_id   ON experiments(project_id);
CREATE INDEX idx_models_experiment_id     ON models(experiment_id);
CREATE INDEX idx_project_tags_tag_id      ON project_tags(tag_id);
CREATE INDEX idx_project_contrib_contrib  ON project_contributors(contributor_id);
CREATE INDEX idx_models_metrics_gin       ON models USING GIN (metrics);

-- ============================================================
-- AUTO-UPDATE updated_at ON projects
-- ============================================================

CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_projects_updated_at
    BEFORE UPDATE ON projects
    FOR EACH ROW
    EXECUTE FUNCTION set_updated_at();
