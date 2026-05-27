# 🏗️ Arquitetura do Sistema

## Visão Geral

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (React/TypeScript)               │
│  Inbox │ CRM │ Kanban │ Agentes IA │ Settings │ Admin       │
│  + Chat Global sempre visível + Workspace Dinâmico          │
└─────────────────────────────────────────────────────────────┘
                              │
                    WebSocket + REST API
                              │
┌─────────────────────────────────────────────────────────────┐
│                    API GATEWAY / BFF                         │
│              Auth JWT │ Rate Limit │ RBAC                   │
└─────────────────────────────────────────────────────────────┘
         │           │           │           │
   ┌─────┴─┐   ┌─────┴─┐  ┌─────┴─┐  ┌─────┴──────┐
   │ Auth  │   │  CRM  │  │  AI   │  │  Channel   │
   │Service│   │Service│  │Engine │  │  Manager   │
   └───────┘   └───────┘  └───────┘  └────────────┘
       │           │           │           │
       └───────────┴───────────┴───────────┘
                              │
              ┌───────────────┴───────────────┐
              │         PostgreSQL             │
              │    (+ pgvector extension)      │
              └───────────────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │            Redis               │
              │   (cache, sessões, filas)      │
              └───────────────────────────────┘
```

## Layout da Interface

```
┌────────────────────────────────────────────────────────────────────────┐
│  NAVBAR TOP — Logo │ Busca global │ Notificações │ Avatar              │
├──────────┬─────────────────────────────────────┬───────────────────────┤
│          │                                     │                       │
│ SIDEBAR  │        WORKSPACE DINÂMICO           │   CHAT GLOBAL         │
│ NAV      │   (renderiza qualquer conteúdo)     │   (sempre visível)    │
│          │                                     │                       │
│ • Inbox  │  ┌─────────────────────────────┐   │  ┌─────────────────┐  │
│ • CRM    │  │  Dashboard / Kanban /       │   │  │ 🤖 Agente: Olá! │  │
│ • Kanban │  │  Relatório / iFrame webapp  │   │  │                 │  │
│ • Agentes│  │                             │   │  │ 👤 Você: Crie   │  │
│ • Config │  │  [conteúdo gerado pelo      │   │  │ um pipeline     │  │
│          │  │   agente ou navegação]      │   │  │                 │  │
│          │  └─────────────────────────────┘   │  │ 🤖 Criado! ✅   │  │
│          │                                     │  └─────────────────┘  │
│          │  [ Tabs fixas de webapps/iframes ]  │  [ _ Minimizar ]      │
└──────────┴─────────────────────────────────────┴───────────────────────┘
```

## Multi-Agent System

```
┌────────────────────────────────────────────────────────────┐
│                   AGENT ORCHESTRATOR                       │
│                  (LangGraph — Python)                      │
│                                                            │
│  Intent Classifier → Permission Guard → Task Planner       │
│                           → Agent Router                   │
│                                                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │CRM Agent │ │Pipeline  │ │Dashboard │ │ Workspace   │  │
│  │          │ │Agent     │ │Agent     │ │ Agent       │  │
│  └──────────┘ └──────────┘ └──────────┘ └─────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │Report    │ │Inbox     │ │Config    │ │ Analytics   │  │
│  │Agent     │ │Agent     │ │Agent     │ │ Agent       │  │
│  └──────────┘ └──────────┘ └──────────┘ └─────────────┘  │
└────────────────────────────────────────────────────────────┘
```

## Fluxo de Mensagem no Chat Global

```
1. Usuário digita no chat
2. WebSocket envia para Agent Gateway
3. Router Agent classifica intenção (LLM call)
4. Permission Guard valida acesso
5. Task Planner decompõe em sub-tarefas
6. Agentes especializados executam as tarefas
7. Cada agente usa tools da Internal API
8. Workspace Agent emite evento de renderização
9. Frontend renderiza conteúdo no workspace
10. Chat exibe confirmação com ações contextuais
```

## Fluxo de Mensagem Omnichannel

```
Canal (WhatsApp/Instagram/etc)
    │
    ▼
Channel Manager (webhook receiver)
    │
    ▼
Message Queue (BullMQ/Redis)
    │
    ▼
Message Processor
    ├── Salva no banco (conversations/messages)
    ├── Notifica frontend via WebSocket
    ├── Verifica se há agente IA vinculado
    │       │
    │       ▼
    │   AI Engine (se agente ativo)
    │       ├── Processa com LangGraph
    │       ├── Executa tools necessárias
    │       └── Envia resposta ou faz handoff
    │
    └── Notifica atendentes disponíveis
```
