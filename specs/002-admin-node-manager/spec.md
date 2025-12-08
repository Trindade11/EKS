# TRG-SPC-048 – Admin Node Manager (Gestão de Nodes)

> **Status**: Draft  
> **Prioridade**: P1 Core  
> **Criado**: 2025-12-07  
> **Relacionado**: TRG-SPC-028 (Knowledge Pipeline), TRG-SPC-034 (Memory Decision)

---

## 1. Resumo Executivo

O **Admin Node Manager** é a funcionalidade que permite ao administrador do sistema (CVC, Procure.AI, CoCreateAI) cadastrar e gerenciar os **nós base** do grafo de conhecimento:

- **Organizações**: CVC, CoCreateAI, startups participantes, parceiros (Procure.AI).
- **Áreas / Programas / Trilhas**: categorias de atuação, programas de aceleração, trilhas de mentoria.

Esses cadastros alimentam:
- As opções de **startup/contexto** no onboarding do Usuário Operacional.
- Os **nós raiz** do grafo Neo4j usados pelos agentes.

---

## 2. Problema / Necessidade

### 2.1 Situação Atual

- Não existe fluxo de cadastro de organizações/áreas.
- Usuário operacional não tem como escolher seu contexto (startup) porque não há dados base.
- Grafo começa vazio, sem estrutura organizacional.

### 2.2 Consequência

- Onboarding do usuário fica incompleto ("qual é sua startup?" → lista vazia).
- Agentes não têm contexto organizacional para trabalhar.
- Impossível separar conhecimento por organização/área.

---

## 3. Solução Proposta

### 3.1 Persona: Admin de Gestão de Nodes

| Campo | Descrição |
|-------|-----------|
| **Quem** | Administrador do CVC Hub (funcionário CVC, Procure.AI ou CoCreateAI) |
| **Acesso** | Área administrativa separada (não passa pelo onboarding padrão) |
| **Função principal** | Cadastrar e gerenciar nós base do grafo |

### 3.2 Entidades Gerenciadas

```mermaid
erDiagram
    ORGANIZATION {
        string id PK
        string name
        string type "cvc | startup | partner | mentor_org"
        string description
        datetime created_at
        string created_by
    }
    
    AREA {
        string id PK
        string name
        string type "program | track | category"
        string description
        datetime created_at
    }
    
    ORGANIZATION ||--o{ AREA : "has_area"
    ORGANIZATION ||--o{ ORGANIZATION : "partner_of"
```

### 3.3 Tipos de Organização

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `cvc` | Corporate Venture Capital | CVC Corp |
| `startup` | Startup participante do programa | Startup Alpha |
| `partner` | Parceiro de mentoria/serviços | Procure.AI |
| `mentor_org` | Organização que fornece mentores | CoCreateAI |

### 3.4 Tipos de Área

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `program` | Programa de aceleração | Programa 2025 |
| `track` | Trilha de atuação | Trilha IA Generativa |
| `category` | Categoria temática | Pitch, Produto, Go-to-Market |

---

## 4. Fluxo de Uso

### 4.1 Diagrama Geral

```mermaid
flowchart TD
    A[Admin acessa área administrativa] --> B{O que fazer?}
    
    B -->|Organizações| C[Listar Organizações]
    C --> C1[+ Nova Organização]
    C --> C2[Editar Organização]
    C --> C3[Desativar Organização]
    
    B -->|Áreas| D[Listar Áreas]
    D --> D1[+ Nova Área]
    D --> D2[Editar Área]
    D --> D3[Vincular Área a Organização]
    
    B -->|Usuários| E[Gerenciar Usuários]
    E --> E1[Vincular usuário a Organização]
    E --> E2[Definir papel do usuário]
```

### 4.2 Cadastro de Organização

1. Admin clica em "+ Nova Organização".
2. Preenche:
   - Nome (obrigatório)
   - Tipo (cvc / startup / partner / mentor_org)
   - Descrição (opcional)
3. Sistema cria o nó no grafo Neo4j.
4. Organização fica disponível para:
   - Seleção no onboarding do usuário.
   - Associação de áreas.
   - Vinculação de usuários.

### 4.3 Cadastro de Área

1. Admin clica em "+ Nova Área".
2. Preenche:
   - Nome (obrigatório)
   - Tipo (program / track / category)
   - Descrição (opcional)
   - Organização pai (opcional, pode ser global)
3. Sistema cria o nó no grafo Neo4j.
4. Área fica disponível para:
   - Filtragem de conhecimento.
   - Contexto de tarefas.

---

## 5. Integração com Onboarding

### 5.1 Fluxo do Usuário Operacional

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant API as Backend
    participant G as Neo4j
    
    U->>F: Primeiro acesso
    F->>API: GET /organizations?type=startup
    API->>G: MATCH (o:Organization {type: 'startup'})
    G-->>API: Lista de startups
    API-->>F: [{id, name}, ...]
    F->>U: Mostra lista no Step 2 do onboarding
    U->>F: Seleciona "Startup Alpha"
    F->>API: POST /users/{id}/organization
    API->>G: CREATE (u)-[:BELONGS_TO]->(o)
```

### 5.2 Impacto no Grafo

Quando Admin cadastra uma organização/área:
- Cria-se um **nó raiz** no grafo.
- Esse nó pode receber relações de:
  - Usuários (`BELONGS_TO`)
  - Tarefas (`CONTEXT_OF`)
  - Conhecimento (`RELATED_TO`)

---

## 6. Requisitos Funcionais

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-001 | Admin pode listar todas as organizações | P1 |
| RF-002 | Admin pode criar nova organização com nome, tipo e descrição | P1 |
| RF-003 | Admin pode editar organização existente | P1 |
| RF-004 | Admin pode desativar (soft delete) organização | P2 |
| RF-005 | Admin pode listar todas as áreas | P1 |
| RF-006 | Admin pode criar nova área com nome, tipo e organização pai | P1 |
| RF-007 | Admin pode vincular usuário a uma organização | P1 |
| RF-008 | Organizações do tipo "startup" aparecem no onboarding | P1 |

---

## 7. Requisitos Não Funcionais

| ID | Requisito |
|----|-----------|
| RNF-001 | Operações de CRUD devem completar em < 500ms |
| RNF-002 | Área administrativa requer autenticação com papel "admin" |
| RNF-003 | Todas as operações devem ser auditadas (quem, quando, o quê) |

---

## 8. Critérios de Aceite

- [ ] Admin consegue cadastrar uma nova organização do tipo "startup".
- [ ] Organização cadastrada aparece na lista do Step 2 do onboarding.
- [ ] Usuário operacional consegue se vincular à organização no onboarding.
- [ ] Nó da organização existe no Neo4j com as propriedades corretas.
- [ ] Admin consegue cadastrar uma área e vincular a uma organização.

---

## 9. Dependências

| Dependência | Status | Impacto |
|-------------|--------|---------|
| Neo4j Aura configurado | ✅ Pronto | Armazenamento do grafo |
| API de autenticação | ⬜ Pendente | Controle de acesso admin vs user |
| Backend Node.js | ⬜ Pendente | Endpoints CRUD |

---

## 10. Próximos Passos

1. **Plan**: Definir arquitetura técnica (endpoints, queries Cypher).
2. **Tasks**: Quebrar em tarefas de implementação.
3. **Implement**: Criar telas admin no frontend + endpoints no backend.
