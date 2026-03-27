# Casos de Uso

## Diagrama de Casos de Uso

```mermaid
C4Context
    title Diagrama de Casos de Uso - Plataforma Personal Trainer
    
    Person(Cliente, "Cliente")
    Person(Profissional, "Profissional")
    
    System_Boundary(sistema, "Sistema Plataforma Personal Trainer") {
        Component(UC01, "UC01: Buscar Profissional")
        Component(UC02, "UC02: Gerenciar Agenda") 
        Component(UC03, "UC03: Agendar Sessão")
        Component(UC04, "UC04: Elaborar Plano de Treino")
    }
    
    Rel(Cliente, UC01, "utiliza")
    Rel(Cliente, UC03, "utiliza")
    Rel(Profissional, UC02, "utiliza")
    Rel(Profissional, UC03, "participa")
    Rel(Profissional, UC04, "utiliza")
    
    Rel(UC01, UC03, "estende", "dotted")
    Rel(UC03, UC04, "estende", "dotted")
```

---

# UC01 — Buscar Profissional

**Persona:** Camila (cliente em busca de um personal trainer)

| Campo | Descrição |
|---|---|
| **Identificador** | UC01 |
| **Nome** | Buscar Profissional |
| **Ator principal** | Cliente |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Cliente acessa a plataforma com intenção de encontrar um profissional |
| **Pré-condições** | Cliente autenticado na plataforma |
| **Pós-condições** | Cliente visualiza lista de profissionais filtrada e pode acessar perfil, portfólio e agenda |
| **Risco** | Resultados irrelevantes por filtros mal definidos; profissional com perfil incompleto aparecer nos resultados e frustrar a expectativa do cliente |

**Fluxo principal:**

1. Cliente acessa a área de busca da plataforma.
2. Cliente aplica filtros de especialidade, localização e modalidade de atendimento.
3. Sistema retorna lista de profissionais com perfil, avaliações e valor da sessão.
4. Cliente seleciona um profissional e visualiza seu perfil completo, portfólio e agenda de disponibilidade.

**Fluxos alternativos:**

| Situação | Tratamento |
|---|---|
| Nenhum profissional encontrado com os filtros aplicados | Sistema sugere ampliar os critérios de busca ou exibe profissionais próximos |
| Profissional encontrado não possui agenda configurada | Sistema indica indisponibilidade e sugere outros profissionais |

```mermaid
flowchart TD
    A([Cliente acessa busca]) --> B[Aplica filtros\nespecialidade / localização / modalidade]
    B --> C{Resultados\nencontrados?}
    C -- Não --> D[Sistema sugere ampliar filtros]
    D --> B
    C -- Sim --> E[Exibe lista de profissionais\ncom perfil e avaliações]
    E --> F[Cliente seleciona profissional]
    F --> G{Agenda\nconfigurada?}
    G -- Não --> H[Sistema indica indisponibilidade\ne sugere outros]
    H --> E
    G -- Sim --> I([Cliente visualiza perfil,\nportfólio e disponibilidade])
```

---

# UC02 — Configurar Agenda de Disponibilidade

**Persona:** Ricardo (personal trainer autônomo)

| Campo | Descrição |
|---|---|
| **Identificador** | UC02 |
| **Nome** | Configurar Agenda de Disponibilidade |
| **Ator principal** | Profissional |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Profissional acessa a plataforma após cadastro para definir sua disponibilidade |
| **Pré-condições** | Profissional autenticado com perfil criado na plataforma |
| **Pós-condições** | Slots de disponibilidade criados e visíveis para clientes na busca |
| **Risco** | Profissional não atualizar a agenda e clientes solicitarem sessões em horários já indisponíveis; conflito entre slots criados manualmente |

**Fluxo principal:**

1. Profissional acessa a área de agenda na plataforma.
2. Profissional cria slots informando data, horário de início e horário de fim.
3. Sistema registra os slots com status DISPONIVEL.
4. Profissional salva a configuração e os slots ficam visíveis para clientes.

**Fluxos alternativos:**

| Situação | Tratamento |
|---|---|
| Profissional tenta criar slot em horário conflitante | Sistema alerta sobre o conflito e bloqueia a criação |
| Profissional deseja bloquear horário sem associá-lo a uma sessão | Sistema permite criar slot com status BLOQUEADO |
| Profissional edita ou remove slot já existente | Sistema atualiza o slot; se houver sessão vinculada, notifica o cliente |

```mermaid
flowchart TD
    A([Profissional acessa agenda]) --> B[Define data, horário início e fim do slot]
    B --> C{Conflito de\nhorário?}
    C -- Sim --> D[Sistema alerta e bloqueia criação]
    D --> B
    C -- Não --> E{Tipo de slot?}
    E -- Disponível --> F[Registra slot como DISPONIVEL]
    E -- Bloqueado --> G[Registra slot como BLOQUEADO]
    F --> H([Slot visível para clientes na busca])
    G --> I([Slot indisponível para agendamento])
```

---

# UC03 — Agendar Sessão de Treinamento

**Persona:** Camila (cliente em busca de um personal trainer)

| Campo | Descrição |
|---|---|
| **Identificador** | UC03 |
| **Nome** | Agendar Sessão de Treinamento |
| **Ator principal** | Cliente |
| **Atores secundários** | Profissional, Plataforma |
| **Ação que aciona** | Cliente visualiza perfil e disponibilidade de um profissional (UC01 — Buscar Profissional) |
| **Pré-condições** | Cliente autenticado; profissional com ao menos um slot disponível na agenda |
| **Pós-condições** | Sessão criada com status AGENDADA; slot marcado como OCUPADO; ambos os atores notificados |
| **Risco** | Conflito de agendamento simultâneo de dois clientes no mesmo slot; profissional não confirmar dentro do prazo e deixar o cliente sem retorno |

**Fluxo principal:**

1. Cliente seleciona um slot disponível na agenda do profissional.
2. Cliente confirma a solicitação de agendamento.
3. Sistema cria a Sessão com status AGENDADA e notifica o profissional.
4. Profissional confirma o agendamento na plataforma.
5. Sistema atualiza o slot para OCUPADO e notifica o cliente.

**Fluxos alternativos:**

| Situação | Tratamento |
|---|---|
| Profissional não confirma dentro do prazo | Sistema cancela a solicitação, libera o slot e notifica o cliente |
| Cliente cancela antes da confirmação | Solicitação removida; slot retorna ao status DISPONIVEL |
| Slot ocupado simultaneamente por outro cliente | Sistema informa indisponibilidade e solicita nova seleção |

```mermaid
flowchart TD
    A([Cliente seleciona slot disponível]) --> B[Confirma solicitação de agendamento]
    B --> C{Slot ainda\ndisponível?}
    C -- Não --> D[Sistema informa conflito\nSolicita nova seleção]
    D --> A
    C -- Sim --> E[Sistema cria Sessão\nstatus: AGENDADA]
    E --> F[Notifica profissional]
    F --> G{Profissional\nconfirma?}
    G -- Não / Prazo expirado --> H[Sistema cancela solicitação\nLibera slot\nNotifica cliente]
    G -- Sim --> I[Sistema atualiza slot para OCUPADO]
    I --> J[Notifica cliente com confirmação]
    J --> K([Sessão confirmada])
```

---

# UC04 — Elaborar Plano de Treino

**Persona:** Ricardo (personal trainer autônomo)

| Campo | Descrição |
|---|---|
| **Identificador** | UC04 |
| **Nome** | Elaborar Plano de Treino |
| **Ator principal** | Profissional |
| **Atores secundários** | Cliente, Plataforma |
| **Ação que aciona** | Sessão confirmada com status AGENDADA (UC03 — Agendar Sessão de Treinamento) |
| **Pré-condições** | Profissional autenticado; sessão com status AGENDADA ou CONFIRMADA associada ao cliente |
| **Pós-condições** | Plano de Treino criado e associado à sessão; cliente notificado e com acesso ao plano |
| **Risco** | Profissional não elaborar o plano antes da sessão, deixando o cliente sem orientação prévia; plano ser descartado caso a sessão seja cancelada após sua criação |

**Fluxo principal:**

1. Profissional acessa a sessão agendada na plataforma.
2. Profissional cria um Plano de Treino informando nome e objetivo.
3. Profissional adiciona exercícios ao plano (grupo muscular, séries, repetições, carga, descanso).
4. Profissional salva e associa o plano à sessão.
5. Sistema disponibiliza o plano para o cliente e o notifica.

**Fluxos alternativos:**

| Situação | Tratamento |
|---|---|
| Profissional deseja reaproveitar plano anterior | Sistema permite duplicar um plano existente para edição |
| Sessão é cancelada antes do plano ser concluído | Plano em rascunho é descartado; profissional é notificado |
| Cliente solicita alteração em um exercício | Profissional edita o plano; sistema notifica o cliente com a versão atualizada |

```mermaid
flowchart TD
    A([Profissional acessa sessão agendada]) --> B{Reaproveitar\nplano anterior?}
    B -- Sim --> C[Duplica plano existente para edição]
    B -- Não --> D[Cria novo Plano de Treino\nnome e objetivo]
    C --> E
    D --> E[Adiciona exercícios\ngrupo muscular, séries, reps, carga, descanso]
    E --> F{Sessão ainda\nativa?}
    F -- Não / Cancelada --> G[Plano descartado\nProfissional notificado]
    F -- Sim --> H[Salva e associa plano à sessão]
    H --> I[Sistema disponibiliza plano ao cliente]
    I --> J([Cliente notificado e com acesso ao plano])
```
