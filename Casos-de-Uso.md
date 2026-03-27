# Casos de Uso

---

# UC01 — Buscar Profissional

**Persona:** Camila (cliente em busca de um personal trainer)

**História do usuário:**

> Como **cliente**, quero **buscar personal trainers e fisioterapeutas por especialidade, localização e avaliações** para que eu possa **encontrar um profissional qualificado e adequado aos meus objetivos sem depender de indicações informais.**

**Critérios de aceitação:**

- O cliente deve conseguir filtrar profissionais por especialidade, modalidade de atendimento e localização.
- O sistema deve exibir o perfil, portfólio, valor da sessão e avaliações de cada profissional encontrado.
- O cliente deve conseguir visualizar a agenda de disponibilidade do profissional antes de solicitar uma sessão.

---

# UC02 — Configurar Agenda de Disponibilidade

**Persona:** Ricardo (personal trainer autônomo)

**História do usuário:**

> Como **personal trainer**, quero **configurar minha agenda informando os horários em que estou disponível para atendimento** para que **clientes possam visualizar minha disponibilidade e solicitar sessões sem que eu precise negociar horários manualmente por mensagens.**

**Critérios de aceitação:**

- O profissional deve conseguir criar, editar e remover slots de disponibilidade na sua agenda.
- Cada slot deve ter data, horário de início, horário de fim e status (disponível, ocupado ou bloqueado).
- Ao confirmar uma sessão, o slot correspondente deve ser automaticamente marcado como ocupado.
- O profissional deve conseguir bloquear horários sem associá-los a uma sessão.

---

# UC03 — Agendar Sessão de Treinamento

**Persona:** Camila (cliente em busca de um personal trainer)

| Campo | Descrição |
|---|---|
| **Identificador** | UC03 |
| **Nome** | Agendar Sessão de Treinamento |
| **Ator principal** | Cliente |
| **Atores secundários** | Profissional, Plataforma |
| **Ação que aciona** | Cliente visualiza o perfil de um profissional e seleciona um slot disponível na agenda (UC01 — Buscar Profissional) |
| **Pré-condições** | Cliente autenticado na plataforma; profissional com ao menos um slot disponível na agenda |
| **Pós-condições** | Sessão criada com status AGENDADA; slot marcado como OCUPADO; ambos os atores notificados |
| **Risco** | Conflito de agendamento simultâneo entre dois clientes no mesmo slot; profissional não confirmar dentro do prazo e deixar o cliente sem retorno |

**Fluxo principal:**

1. O cliente acessa a plataforma e busca profissionais por especialidade ou localização.
2. O sistema retorna uma lista de profissionais com perfil, portfólio e avaliações.
3. O cliente seleciona um profissional e visualiza sua agenda de disponibilidade.
4. O cliente seleciona um slot disponível e confirma a solicitação de agendamento.
5. O sistema cria a Sessão com status AGENDADA e notifica o profissional.
6. O profissional acessa a plataforma e confirma o agendamento.
7. O sistema atualiza o slot para OCUPADO e notifica o cliente com a confirmação.

**Fluxos alternativos:**

| Situação | Tratamento |
|---|---|
| Profissional não confirma dentro do prazo | O sistema cancela a solicitação e libera o slot; cliente é notificado |
| Cliente cancela antes da confirmação do profissional | Solicitação removida; slot retorna ao status DISPONIVEL |
| Slot selecionado é ocupado simultaneamente por outro cliente | Sistema informa indisponibilidade e solicita nova seleção |

---

# UC04 — Elaborar Plano de Treino

**Persona:** Ricardo (personal trainer autônomo)

| Campo | Descrição |
|---|---|
| **Identificador** | UC04 |
| **Nome** | Elaborar Plano de Treino |
| **Ator principal** | Profissional |
| **Atores secundários** | Cliente, Plataforma |
| **Ação que aciona** | Sessão confirmada pelo profissional com status AGENDADA (UC03 — Agendar Sessão de Treinamento) |
| **Pré-condições** | Profissional autenticado; sessão com status AGENDADA ou CONFIRMADA associada ao cliente |
| **Pós-condições** | Plano de Treino criado e associado à sessão; cliente notificado e com acesso ao plano |
| **Risco** | Profissional não elaborar o plano antes da sessão, deixando o cliente sem orientação prévia; plano ser descartado caso a sessão seja cancelada após sua criação |

**Fluxo principal:**

1. O profissional acessa a plataforma e seleciona uma sessão agendada.
2. O profissional cria um novo Plano de Treino informando nome e objetivo.
3. O profissional adiciona exercícios ao plano, informando para cada um: nome, grupo muscular, séries, repetições, carga e intervalo de descanso.
4. O profissional salva o plano e o associa à sessão.
5. O sistema vincula o Plano de Treino à sessão e disponibiliza o plano para o cliente.
6. O cliente recebe notificação de que o plano foi elaborado e pode visualizá-lo.

**Fluxos alternativos:**

| Situação | Tratamento |
|---|---|
| Profissional deseja reaproveitar plano de sessão anterior | Sistema permite duplicar um plano existente para edição |
| Sessão é cancelada antes do plano ser concluído | Plano em rascunho é descartado; profissional é notificado do cancelamento |
| Cliente solicita alteração em um exercício do plano | Profissional edita o plano e o sistema notifica o cliente com a versão atualizada |
