# 🗄️ Schema do Banco de Dados

## Extensões necessárias

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgvector";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
```

## Accounts (Multi-tenant)

```sql
CREATE TABLE accounts (
  id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name          VARCHAR(255) NOT NULL,
  slug          VARCHAR(100) UNIQUE NOT NULL,
  plan          VARCHAR(50) DEFAULT 'free',
  settings      JSONB DEFAULT '{}',
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW()
);
```

## Usuários e Auth

```sql
CREATE TABLE users (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  email           VARCHAR(255) NOT NULL,
  password_hash   VARCHAR(255) NOT NULL,
  role            VARCHAR(50) NOT NULL CHECK (role IN ('super_admin','manager','agent')),
  avatar_url      TEXT,
  is_active       BOOLEAN DEFAULT true,
  last_login_at   TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(account_id, email)
);

CREATE TABLE user_permissions (
  id                          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id                     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  account_id                  UUID NOT NULL REFERENCES accounts(id),
  can_see_all_contacts        BOOLEAN DEFAULT false,
  can_see_all_conversations   BOOLEAN DEFAULT false,
  can_see_all_leads           BOOLEAN DEFAULT false,
  can_access_reports          BOOLEAN DEFAULT false,
  can_export_data             BOOLEAN DEFAULT false,
  can_manage_team             BOOLEAN DEFAULT false,
  inbox_ids                   UUID[] DEFAULT '{}',
  pipeline_ids                UUID[] DEFAULT '{}',
  created_at                  TIMESTAMPTZ DEFAULT NOW(),
  updated_at                  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE refresh_tokens (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash  VARCHAR(255) NOT NULL,
  expires_at  TIMESTAMPTZ NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

## Canais / Inboxes

```sql
CREATE TABLE inboxes (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  channel_type    VARCHAR(50) NOT NULL CHECK (channel_type IN (
                    'whatsapp_qr','whatsapp_cloud','instagram',
                    'messenger','webchat','email'
                  )),
  config          JSONB DEFAULT '{}',
  avatar_url      TEXT,
  is_active       BOOLEAN DEFAULT true,
  working_hours   JSONB DEFAULT '{}',
  auto_messages   JSONB DEFAULT '{}',
  routing_strategy VARCHAR(50) DEFAULT 'round_robin',
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE inbox_members (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  inbox_id    UUID NOT NULL REFERENCES inboxes(id) ON DELETE CASCADE,
  user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(inbox_id, user_id)
);
```

## CRM — Contatos e Empresas

```sql
CREATE TABLE companies (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  domain          VARCHAR(255),
  phone           VARCHAR(50),
  email           VARCHAR(255),
  address         TEXT,
  custom_fields   JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE contacts (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  company_id      UUID REFERENCES companies(id) ON DELETE SET NULL,
  assignee_id     UUID REFERENCES users(id) ON DELETE SET NULL,
  name            VARCHAR(255) NOT NULL,
  phone           VARCHAR(50),
  email           VARCHAR(255),
  avatar_url      TEXT,
  tags            TEXT[] DEFAULT '{}',
  source          VARCHAR(100),
  score           INTEGER DEFAULT 0,
  custom_fields   JSONB DEFAULT '{}',
  notes           TEXT,
  is_blocked      BOOLEAN DEFAULT false,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_contacts_account_id ON contacts(account_id);
CREATE INDEX idx_contacts_phone ON contacts(phone);
CREATE INDEX idx_contacts_email ON contacts(email);
CREATE INDEX idx_contacts_tags ON contacts USING GIN(tags);
```

## Conversas e Mensagens

```sql
CREATE TABLE conversations (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  contact_id      UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
  inbox_id        UUID NOT NULL REFERENCES inboxes(id) ON DELETE CASCADE,
  assignee_id     UUID REFERENCES users(id) ON DELETE SET NULL,
  status          VARCHAR(50) DEFAULT 'open' CHECK (status IN ('open','pending','resolved','snoozed')),
  channel_ref     VARCHAR(255),
  unread_count    INTEGER DEFAULT 0,
  last_message_at TIMESTAMPTZ,
  metadata        JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE messages (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  account_id      UUID NOT NULL REFERENCES accounts(id),
  content         TEXT,
  content_type    VARCHAR(50) DEFAULT 'text',
  sender_type     VARCHAR(50) CHECK (sender_type IN ('contact','agent','ai_agent','system')),
  sender_id       UUID,
  status          VARCHAR(50) DEFAULT 'sent',
  metadata        JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE message_attachments (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  message_id      UUID NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
  file_type       VARCHAR(100),
  file_name       VARCHAR(255),
  file_url        TEXT NOT NULL,
  file_size       BIGINT,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_messages_conversation ON messages(conversation_id);
CREATE INDEX idx_messages_created_at ON messages(created_at DESC);
```

## Pipelines / Kanban

```sql
CREATE TABLE pipelines (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  description     TEXT,
  currency        VARCHAR(10) DEFAULT 'BRL',
  is_active       BOOLEAN DEFAULT true,
  visibility      VARCHAR(50) DEFAULT 'team',
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE pipeline_stages (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  pipeline_id     UUID NOT NULL REFERENCES pipelines(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  position        INTEGER NOT NULL,
  color           VARCHAR(20) DEFAULT '#6B7280',
  sla_hours       INTEGER,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE pipeline_items (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  pipeline_id     UUID NOT NULL REFERENCES pipelines(id) ON DELETE CASCADE,
  stage_id        UUID NOT NULL REFERENCES pipeline_stages(id),
  contact_id      UUID REFERENCES contacts(id) ON DELETE SET NULL,
  assignee_id     UUID REFERENCES users(id) ON DELETE SET NULL,
  title           VARCHAR(255) NOT NULL,
  value           DECIMAL(15,2) DEFAULT 0,
  probability     INTEGER DEFAULT 0,
  expected_close  DATE,
  tags            TEXT[] DEFAULT '{}',
  custom_fields   JSONB DEFAULT '{}',
  is_archived     BOOLEAN DEFAULT false,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE pipeline_item_activities (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  item_id         UUID NOT NULL REFERENCES pipeline_items(id) ON DELETE CASCADE,
  user_id         UUID REFERENCES users(id),
  activity_type   VARCHAR(100) NOT NULL,
  content         TEXT,
  metadata        JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE stage_automations (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  stage_id        UUID NOT NULL REFERENCES pipeline_stages(id) ON DELETE CASCADE,
  trigger_event   VARCHAR(50) CHECK (trigger_event IN ('on_enter','on_exit','on_sla_breach')),
  action_type     VARCHAR(100) NOT NULL,
  action_params   JSONB DEFAULT '{}',
  is_active       BOOLEAN DEFAULT true,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Agentes de IA

```sql
CREATE TABLE ai_agents (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  model           VARCHAR(100) NOT NULL,
  system_prompt   TEXT,
  temperature     DECIMAL(3,2) DEFAULT 0.7,
  max_tokens      INTEGER DEFAULT 4096,
  tools           TEXT[] DEFAULT '{}',
  memory_type     VARCHAR(50) DEFAULT 'session',
  trigger_type    VARCHAR(50) DEFAULT 'auto',
  handoff_rules   JSONB DEFAULT '{}',
  is_active       BOOLEAN DEFAULT true,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE ai_agent_inboxes (
  agent_id    UUID NOT NULL REFERENCES ai_agents(id) ON DELETE CASCADE,
  inbox_id    UUID NOT NULL REFERENCES inboxes(id) ON DELETE CASCADE,
  PRIMARY KEY (agent_id, inbox_id)
);

CREATE TABLE ai_sessions (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  agent_id        UUID NOT NULL REFERENCES ai_agents(id),
  conversation_id UUID REFERENCES conversations(id),
  contact_id      UUID REFERENCES contacts(id),
  memory          JSONB DEFAULT '{}',
  status          VARCHAR(50) DEFAULT 'active',
  tokens_used     INTEGER DEFAULT 0,
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE agent_actions_log (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  agent_id        UUID REFERENCES ai_agents(id),
  user_id         UUID REFERENCES users(id),
  account_id      UUID NOT NULL REFERENCES accounts(id),
  agent_type      VARCHAR(100),
  action_name     VARCHAR(255) NOT NULL,
  input           JSONB DEFAULT '{}',
  output          JSONB DEFAULT '{}',
  status          VARCHAR(50) DEFAULT 'success',
  error_message   TEXT,
  duration_ms     INTEGER,
  tokens_used     INTEGER DEFAULT 0,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## MCP Servers

```sql
CREATE TABLE mcp_servers (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id      UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  url             TEXT NOT NULL,
  auth_type       VARCHAR(50) DEFAULT 'bearer',
  auth_config     JSONB DEFAULT '{}',
  is_active       BOOLEAN DEFAULT true,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE mcp_server_tools (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  mcp_server_id   UUID NOT NULL REFERENCES mcp_servers(id) ON DELETE CASCADE,
  tool_name       VARCHAR(255) NOT NULL,
  description     TEXT,
  input_schema    JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Base de Conhecimento (RAG)

```sql
CREATE TABLE knowledge_bases (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id  UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  name        VARCHAR(255) NOT NULL,
  description TEXT,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE kb_documents (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  kb_id           UUID NOT NULL REFERENCES knowledge_bases(id) ON DELETE CASCADE,
  filename        VARCHAR(255) NOT NULL,
  file_url        TEXT,
  content         TEXT,
  status          VARCHAR(50) DEFAULT 'processing',
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE kb_chunks (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  document_id     UUID NOT NULL REFERENCES kb_documents(id) ON DELETE CASCADE,
  content         TEXT NOT NULL,
  embedding       vector(1536),
  metadata        JSONB DEFAULT '{}',
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_kb_chunks_embedding ON kb_chunks USING ivfflat (embedding vector_cosine_ops);
```

## Dashboards e Workspace

```sql
CREATE TABLE dashboards (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id  UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  created_by  UUID NOT NULL REFERENCES users(id),
  name        VARCHAR(255) NOT NULL,
  is_shared   BOOLEAN DEFAULT false,
  is_default  BOOLEAN DEFAULT false,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE dashboard_widgets (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  dashboard_id UUID NOT NULL REFERENCES dashboards(id) ON DELETE CASCADE,
  widget_type VARCHAR(100) NOT NULL,
  position    JSONB NOT NULL,
  config      JSONB DEFAULT '{}',
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE pinned_tabs (
  id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id          UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  user_id             UUID REFERENCES users(id) ON DELETE CASCADE,
  title               VARCHAR(255) NOT NULL,
  url                 TEXT NOT NULL,
  icon                TEXT,
  tab_order           INTEGER DEFAULT 0,
  is_shared           BOOLEAN DEFAULT false,
  iframe_permissions  JSONB DEFAULT '{}',
  created_at          TIMESTAMPTZ DEFAULT NOW()
);
```

## Webhooks e API Keys

```sql
CREATE TABLE api_keys (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id  UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  user_id     UUID NOT NULL REFERENCES users(id),
  name        VARCHAR(255) NOT NULL,
  key_hash    VARCHAR(255) NOT NULL,
  last_used   TIMESTAMPTZ,
  expires_at  TIMESTAMPTZ,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE webhooks (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id  UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  url         TEXT NOT NULL,
  events      TEXT[] NOT NULL,
  secret      VARCHAR(255),
  is_active   BOOLEAN DEFAULT true,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE webhook_deliveries (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  webhook_id  UUID NOT NULL REFERENCES webhooks(id) ON DELETE CASCADE,
  event       VARCHAR(100) NOT NULL,
  payload     JSONB NOT NULL,
  status      VARCHAR(50) DEFAULT 'pending',
  response    JSONB,
  attempts    INTEGER DEFAULT 0,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

## Calendário

```sql
CREATE TABLE calendars (
  id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  account_id          UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  user_id             UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name                VARCHAR(255) NOT NULL,
  google_calendar_id  VARCHAR(255),
  timezone            VARCHAR(100) DEFAULT 'America/Sao_Paulo',
  created_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE appointments (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  calendar_id     UUID NOT NULL REFERENCES calendars(id) ON DELETE CASCADE,
  contact_id      UUID REFERENCES contacts(id) ON DELETE SET NULL,
  lead_id         UUID REFERENCES pipeline_items(id) ON DELETE SET NULL,
  title           VARCHAR(255) NOT NULL,
  description     TEXT,
  start_time      TIMESTAMPTZ NOT NULL,
  end_time        TIMESTAMPTZ NOT NULL,
  status          VARCHAR(50) DEFAULT 'scheduled',
  google_event_id VARCHAR(255),
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Chat Global — Histórico

```sql
CREATE TABLE agent_chat_history (
  id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  account_id      UUID NOT NULL REFERENCES accounts(id),
  role            VARCHAR(50) CHECK (role IN ('user','assistant','system')),
  content         TEXT NOT NULL,
  actions_taken   JSONB DEFAULT '[]',
  tokens_used     INTEGER DEFAULT 0,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);
```
