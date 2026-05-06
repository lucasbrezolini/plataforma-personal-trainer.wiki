# Plataforma Digital para Contratação de Personal Trainers e Fisioterapeutas 

Este documento apresenta o planejamento de um sistema de software voltado para a contratação de prestadores de serviço da área de saúde e atividade física, como personal trainers e fisioterapeutas, para a realização de aulas ou sessões particulares.

O objetivo da plataforma é facilitar a conexão entre prestadores de serviço qualificados e pessoas interessadas em melhorar sua saúde, condicionamento físico ou realizar tratamentos fisioterapêuticos.

---

# 1 Objetivo

O objetivo deste projeto é desenvolver o planejamento de uma plataforma digital que permita a contratação de personal trainers e fisioterapeutas para aulas ou atendimentos particulares.

O sistema pretende oferecer um ambiente estruturado onde prestadores de serviço possam divulgar seus serviços e clientes possam encontrar especialistas de forma simples, segura e transparente.

A solução também busca organizar o processo de agendamento de sessões, registro de atendimentos e avaliações dos prestadores de serviço, criando um ambiente confiável para ambos os lados.

Além disso, a plataforma pode gerar receita por meio da cobrança de taxas de intermediação entre clientes e prestadores de serviço.

---

# 1.1 Necessidade de Negócio

Nos últimos anos, houve um crescimento significativo na busca por serviços relacionados à saúde, bem-estar e atividade física.

Cada vez mais pessoas procuram prestadores de serviço como personal trainers e fisioterapeutas para melhorar sua qualidade de vida, prevenir lesões ou realizar tratamentos físicos.

Apesar desse crescimento, o processo de contratação desses prestadores de serviço ainda ocorre de forma pouco estruturada.

Entre os principais problemas encontrados no modelo atual estão:

### Falta de visibilidade prestador de serviço

Muitos prestadores de serviço possuem dificuldade em divulgar seus serviços e alcançar novos clientes fora de seu círculo de contatos.

### Dificuldade de encontrar prestadores de serviço confiáveis

Clientes frequentemente não possuem acesso a informações confiáveis sobre a experiência ou qualificação do prestador de serviço.

### Falta de organização de agenda

Agendamentos são realizados por meio de conversas informais em aplicativos de mensagens, o que pode gerar conflitos de horário ou esquecimentos.

### Ausência de histórico de atendimento

Sem um sistema centralizado, não existe um registro organizado das sessões realizadas, avaliações ou feedbacks.

Diante dessas necessidades, surge a oportunidade de desenvolver uma plataforma digital que facilite a contratação e organização desses serviços.

---

# 1.2 Visão Atual do Negócio (As Is)

Atualmente, a contratação de personal trainers e fisioterapeutas ocorre principalmente por meios informais.

O processo normalmente acontece da seguinte maneira:

1. O cliente busca recomendações com amigos, familiares ou colegas de academia.

2. O contato inicial com o prestador de serviço ocorre por meio de redes sociais ou aplicativos de mensagens.

3. O prestador de serviço informa seus serviços, valores e horários disponíveis.

4. A negociação de datas e horários acontece por mensagens.

5. O agendamento não é registrado em um sistema estruturado.

6. Após a realização da aula ou atendimento, não há um registro formal do serviço prestado.

Esse modelo dificulta tanto a visibilidade dos personal trainers, quanto aos clientes de acharem treinadores aos quais gostem.

---

## Personas

### Camila — Cliente em busca de um personal trainer

Camila tem 31 anos, trabalha em período integral e quer retomar a prática de exercícios após um longo período sedentário. Ela não tem indicações de confiança e sente dificuldade em encontrar um prestador de serviço qualificado.

**Dores:**
- Não sabe por onde começar a buscar um prestador de serviço confiável.
- Tem receio de contratar alguém sem verificar qualificações ou experiência.
- Perde tempo trocando mensagens para alinhar horários e valores antes de confirmar qualquer coisa.
- Já marcou sessões que foram canceladas de última hora sem aviso formal.

**Jornada atual (sem sistema):**

1. Sente a necessidade de contratar um personal trainer.
2. Pergunta a amigos, familiares e colegas de academia por indicações.
3. Busca perfis no Instagram e TikTok sem critério objetivo de qualificação.
4. Envia mensagem no WhatsApp ou Direct para dois ou três prestadores de serviço.
5. Aguarda retorno — pode demorar horas ou não receber resposta.
6. Negocia valores e horários por mensagens, sem formalização.
7. Combina o primeiro treino sem contrato ou confirmação formal.
8. Realiza o pagamento por PIX ou dinheiro, sem recibo.
9. Remarca ou cancela sessões por mensagem, sem registro.
10. Não tem visão do histórico de treinos realizados nem de sua evolução.

---

### Ricardo — Personal trainer autônomo

Ricardo tem 28 anos e atua como personal trainer há quatro anos. Ele depende quase exclusivamente de indicações para conseguir novos alunos e sente que sua presença digital é insuficiente.

**Dores:**
- Dificuldade em atrair clientes fora de sua rede de contatos próxima.
- Gerencia sua agenda de forma manual, o que gera conflitos de horário com frequência.
- Não possui histórico organizado das sessões realizadas nem dos pagamentos recebidos.
- Não tem uma forma estruturada de coletar avaliações que aumentem sua credibilidade.

**Jornada atual (sem sistema):**

1. Divulga seus serviços no Instagram com posts e stories esporádicos.
2. Recebe contatos por Direct ou WhatsApp e negocia individualmente com cada interessado.
3. Anota agendamentos em caderno, planilha ou app de notas pessoal.
4. Lembra os alunos das sessões por mensagens manuais no WhatsApp.
5. Monta planos de treino em papel ou documento avulso, sem padronização.
6. Recebe pagamentos por PIX ou dinheiro sem controle financeiro centralizado.
7. Não tem histórico formal da evolução dos alunos nem dos exercícios realizados.
8. Perde alunos por falta de organização ou por não conseguir demonstrar seu portfólio e especialidades de forma convincente.

---

### Fernanda — Paciente em busca de fisioterapia

Fernanda tem 45 anos e precisa de fisioterapia para recuperação pós-cirúrgica. Ela não tem referências de prestadores de serviço na sua região e sente insegurança ao tentar contratar alguém por redes sociais.

**Dores:**
- Não consegue comparar prestadores de serviço de forma objetiva (preço, especialidade, avaliações).
- Tem dificuldade em encontrar horários compatíveis com sua rotina sem longas trocas de mensagens.
- Não há registro formal das sessões realizadas para acompanhar sua evolução.
- Sente falta de transparência sobre os valores cobrados antes de iniciar o tratamento.

**Jornada atual (sem sistema):**

1. Recebe alta hospitalar com orientação para iniciar fisioterapia.
2. Pede indicações ao médico e a conhecidos.
3. Busca clínicas e prestadores de serviço autônomos no Google Maps e grupos de WhatsApp.
4. Liga ou envia mensagem para verificar disponibilidade e especialidade.
5. Agenda uma sessão sem clareza sobre o currículo do prestador de serviço.
6. Vai ao atendimento sem saber com exatidão o valor cobrado.
7. Não tem acesso ao histórico de sessões anteriores nem ao plano de tratamento.
8. Avalia o prestador de serviço de forma verbal ou por grupos de WhatsApp, sem canal formal.

---

# 2 Contexto de Negócio e Processos

O sistema proposto está inserido no mercado de serviços de saúde e atividade física, que envolve prestadores de serviço autônomos como personal trainers e fisioterapeutas.
    
Esses prestadores de serviço geralmente trabalham de forma independente e dependem de redes sociais ou indicações para conquistar novos clientes.

Ao mesmo tempo, clientes interessados em melhorar sua saúde ou realizar tratamentos enfrentam dificuldades para encontrar prestadores de serviço confiáveis e disponíveis em sua região.

A plataforma proposta busca resolver esse problema criando um ambiente digital onde prestadores de serviço possam divulgar seus serviços e clientes possam contratar atendimentos de forma organizada.

O sistema atuará como um intermediador entre prestadores de serviço e clientes, oferecendo ferramentas para:

- criação de perfil prestador de serviço
- busca por prestadores de serviço
- agendamento de sessões
- registro de pagamentos
- avaliação dos serviços prestados

---

# 2.1 Modelo de Negócio Proposto (To Be)

No modelo proposto, a plataforma funcionará como um marketplace digital para serviços de saúde e atividade física.

O processo ocorrerá da seguinte forma:

**Cadastro do prestador de serviço:**

1. O prestador de serviço cria um perfil na plataforma.
2. O prestador de serviço cadastra suas especialidades (ex.: musculação, reabilitação, pilates).
3. O prestador de serviço monta seu portfólio com experiências, certificações e fotos.
4. O prestador de serviço define o valor da sessão e a modalidade de atendimento (presencial ou online).
5. O prestador de serviço configura sua agenda de disponibilidade, informando os slots de horário livres para booking.

**Contratação pelo cliente:**

6. O cliente cria uma conta na plataforma.
7. O cliente busca prestadores de serviço utilizando filtros como localização, especialidade e avaliações.
8. O cliente visualiza o perfil, portfólio e disponibilidade do prestador de serviço.
9. O cliente seleciona um slot disponível na agenda e solicita o agendamento de uma sessão de treinamento.
10. O prestador de serviço recebe a solicitação e confirma o atendimento.
11. O cliente realiza o pagamento da sessão; o sistema confirma o pagamento e marca o slot como ocupado. Ambas as partes são notificadas.

**Realização e acompanhamento:**

12. O prestador de serviço elabora ou atualiza o plano de treino do cliente, definindo os exercícios da sessão.
13. A sessão é realizada e registrada no histórico do cliente e do prestador de serviço.
14. Após a sessão, o cliente pode avaliar o prestador de serviço com nota e comentário.

Esse modelo permite maior organização, transparência e confiança na contratação dos serviços.

## Diagrama de Processo 

<img width="792" height="1164" alt="diagramas-projeto drawio" src="https://github.com/user-attachments/assets/61acf3ca-052f-426d-ad6a-0bdcb65c2ef7" />

---

# 2.2 Diagrama de Classes de Domínio

```mermaid
classDiagram
    class Usuario {
        +Long id
        +String nome
        +String email
        +String senha
        +String telefone
        +String localizacao
        +String fotoPerfil
    }

    class Cliente {
        +String objetivos
    }

    class Profissional {
        +String tipoProfissional
        +String registroProfissional
        +String descricaoProfissional
        +Decimal valorSessao
        +String modalidadeAtendimento
    }

    class Especialidade {
        +Long id
        +String nome
        +String descricao
    }

    class Portfolio {
        +Long id
        +String titulo
        +String descricao
        +String tipo
        +String midiaUrl
        +Date dataPublicacao
    }

    class Agenda {
        +Long id
    }

    class SlotDisponivel {
        +Long id
        +DateTime dataHoraInicio
        +DateTime dataHoraFim
        +String status
    }

    class Sessao {
        +Long id
        +Date data
        +Time horario
        +Integer duracao
        +String status
        +Decimal valor
        +String modalidade
        +String observacoes
    }

    class PlanoTreino {
        +Long id
        +String nome
        +String objetivo
        +Date dataInicio
        +Date dataFim
        +String observacoes
    }

    class Exercicio {
        +Long id
        +String nome
        +String descricao
        +String grupoMuscular
        +Integer series
        +Integer repeticoes
        +Decimal carga
        +Integer intervaloDescanso
        +String videoReferenciaUrl
    }

    class Pagamento {
        +Long id
        +Decimal valor
        +String metodoPagamento
        +String statusPagamento
        +DateTime dataPagamento
    }

    class Avaliacao {
        +Long id
        +Integer nota
        +String comentario
        +DateTime dataAvaliacao
    }

    Usuario <|-- Cliente
    Usuario <|-- Profissional

    Profissional "1" --> "1..*" Especialidade : possui
    Profissional "1" --> "0..*" Portfolio : possui
    Profissional "1" --> "1" Agenda : possui
    Agenda "1" --> "0..*" SlotDisponivel : contém

    Cliente "1" --> "0..*" Sessao : solicita
    Profissional "1" --> "0..*" Sessao : realiza
    Sessao "1" --> "1" SlotDisponivel : referencia

    Sessao "1" --> "0..1" PlanoTreino : possui
    PlanoTreino "1" --> "1..*" Exercicio : contém

    Sessao "1" --> "1" Pagamento : gera
    Sessao "1" --> "0..1" Avaliacao : recebe
```

---
    
## Classes

### Usuário

Classe base. Representa qualquer pessoa cadastrada no sistema.

Atributos: id, nome, email, senha, telefone, localizacao, fotoPerfil

### Cliente

Especialização de Usuário que contrata serviços.

Atributos: objetivos, historicoSessoes (derivado de Sessao)

### Prestador de Serviço

Especialização de Usuário que oferece serviços.

Atributos: tipoPrestador de Serviço (PERSONAL_TRAINER / FISIOTERAPEUTA), registroPrestador de Serviço (CREF/CREFITO), descricaoPrestador de Serviço, valorSessao, modalidadeAtendimento (PRESENCIAL / ONLINE / AMBOS)

### Especialidade

Área de atuação do prestador de serviço (ex.: musculação, pilates, reabilitação).

Atributos: id, nome, descricao

### Portfolio

Item do portfólio do prestador de serviço (certificação, foto, caso de sucesso).

Atributos: id, titulo, descricao, tipo (CERTIFICACAO / FOTO / VIDEO / EXPERIENCIA), midiaUrl, dataPublicacao

### Agenda

Agenda de disponibilidade e ocupação do prestador de serviço para booking.

Atributos: id

### SlotDisponivel

Intervalo de tempo na agenda do prestador de serviço.

Atributos: id, dataHoraInicio, dataHoraFim, status (DISPONIVEL / OCUPADO / BLOQUEADO)

### Sessao

Sessão de treinamento ou atendimento agendado.

Atributos: id, data, horario, duracao, status (AGENDADA / AGUARDANDO_PAGAMENTO / CONFIRMADA / REALIZADA / CANCELADA), valor, modalidade, observacoes

### PlanoTreino

Plano de treino elaborado pelo prestador de serviço para uma sessão ou período.

Atributos: id, nome, objetivo, dataInicio, dataFim, observacoes

### Exercicio

Exercício incluído em um plano de treino.

Atributos: id, nome, descricao, grupoMuscular, series, repeticoes, carga, intervaloDescanso, videoReferenciaUrl

### Pagamento

Transação financeira associada a uma sessão.

Atributos: id, valor, metodoPagamento (PIX / CARTAO_CREDITO / CARTAO_DEBITO), statusPagamento (PENDENTE / PAGO / ESTORNADO / ESTORNO_PENDENTE), dataPagamento

### Avaliacao

Feedback do cliente após a realização da sessão.

Atributos: id, nota (1 a 5), comentario, dataAvaliacao

---

# 3 Casos de Uso e Requisitos

## 3.1 Diagrama de Casos de Uso
### Diagrama de Caso de Uso

![Diagrama de Casos de Uso](https://www.plantuml.com/plantuml/png/TLJDRjim3BxhAOXUrXvQRFb7KGGTiWpOBK2wco-CpMH4PIgWv673i8SPTjY3vCKcENNgQDd5XZvzFo95-z47rD3KrXXBsm31WVBkIu2AbSh0Jen_PjcZOWrxB9znH-lmtHAaRPIT9MEm34xXQc6P950XrmidGJ5k1xgv0lJmijKnL-gsx7rqHzkZL-x8xcztaa_Y0uU63tyElrqX7rbGIcB5Ll6wDEPqi9XZe-lMQOrG4NGnhKK2LgG-PS2J8ajS04Mdc1j8SKzDG7y5Fum1Q3oLwAFZvyNRTuKib55RlsDyGZFMe91Lix5SHcBCsN8ij5zNfnjakc5qTxBbNQEeXNnWltV26xPSOKMTQfYfHeMioLAPhFLoq2YJZDkWjY4AQ_8-DgNZZZFk979JV-s_r4b6dHQojBXnckgsAF6kOgUVb5XEcccccHNo_YjQ_j_HPsTNiFHn88vbuWxhE5UTyN9bp4zZtfp6xUKDjxVpunrbm2W7nZamoO5PyZyRqFxYDUaIEhY83Y-YauleDAMVVGgzqOVhsA96giClPNTZKZzQNV_ZYFBbjq1ItGErVNJWIgTAK3gfk1qWMxS5KtqyHth0tRpjBzp3mmEr1lEvCO_ndVuTVm40)


### Atores

| Ator | Tipo | Papel no Sistema |
|---|---|---|
| Cliente (Contratante) | Primário | Busca, contrata e avalia prestadores de serviço de saúde e atividade física |
| Prestador de Serviço (Contratado) | Primário | Publica perfil, gerencia disponibilidade e atende clientes na plataforma |
| Instituição Financeira | Externo | Gateway de pagamento que processa e valida as transações financeiras — viabiliza o pagamento em UC05 (Contratar Sessão) |

### Casos de Uso

| UC | Nome | Ator Principal |
|---|---|---|
| UC01 | Criar Conta | Cliente / Prestador de Serviço |
| UC02 | Publicar Perfil do Prestador de Serviço | Prestador de Serviço |
| UC03 | Configurar Disponibilidade | Prestador de Serviço |
| UC04 | Buscar Prestador de Serviço | Cliente |
| UC05 | Contratar Sessão | Cliente |
| UC06 | Cancelar Sessão | Cliente / Prestador de Serviço |
| UC07 | Elaborar Plano de Treino | Prestador de Serviço |
| UC08 | Avaliar Prestador de Serviço | Cliente |

---

## 3.2 Especificação do Cenário de Caso de Uso

Os quatro casos de uso de negócio selecionados para especificação detalhada são:

| UC | Nome | Formato |
|---|---|---|
| UC01 | Criar Conta | Estória de Usuário |
| UC04 | Buscar Prestador de Serviço | Estória de Usuário |
| UC05 | Contratar Sessão | Especificação Detalhada |
| UC06 | Cancelar Sessão | Especificação Detalhada |

---

### UC01 — Criar Conta

| Campo | Descrição |
|---|---|
| **Identificador** | UC01 |
| **Nome** | Criar Conta |
| **Ator principal** | Cliente / Prestador de Serviço |
| **Atores secundários** | Serviço de validação de contato (e-mail / SMS) |
| **Meta do ator** | Registrar-se na plataforma para acessar seus serviços como Contratante ou Contratado |
| **Ação que aciona** | Usuário seleciona "Criar conta" na tela inicial |
| **Pré-condições** | Usuário não possui cadastro ativo; usuário tem acesso ao e-mail ou telefone que irá informar |
| **Pós-condições** | Conta ativa criada; tipo de perfil definido (Contratante ou Contratado); usuário pode acessar a plataforma |

**Estória de Usuário**

*Como **novo usuário**, quero criar uma conta na plataforma, para acessá-la como **Contratante** (buscar e contratar serviços) ou como **Contratado** (publicar perfil e receber sessões).*

**Critérios de aceite:**

1. O sistema solicita o e-mail ou número de telefone como **primeiro passo** — antes de qualquer outro dado pessoal.
2. O sistema envia um código de verificação ao contato informado; o usuário deve digitar o código correto para comprovar a posse do contato. O código expira em 15 minutos.
3. Somente após a validação do contato, o sistema apresenta os **Termos de Uso e Política de Privacidade**. O usuário deve aceitar explicitamente para prosseguir; a recusa encerra o fluxo sem criação de conta.
4. Após aceitar os termos, o sistema solicita os **dados comuns**: nome completo, senha (mínimo 8 caracteres) e localização.
5. O sistema solicita ao usuário que selecione o **tipo de perfil**: Contratante ou Contratado.
6. Se **Contratante**: o sistema solicita opcionalmente os objetivos pessoais (ex.: emagrecimento, reabilitação, condicionamento) e conclui o cadastro.
7. Se **Contratado**: o sistema solicita adicionalmente tipo de prestador de serviço (Personal Trainer ou Fisioterapeuta), número de registro (CREF ou CREFITO), especialidades e modalidade de atendimento (presencial, online ou ambos). O sistema conclui o cadastro direcionando o prestador de serviço para completar seu perfil público.
8. Caso o e-mail ou telefone já esteja cadastrado, o sistema informa o usuário e oferece o link de recuperação de acesso, sem revelar dados da conta existente.

---

### UC04 — Buscar Prestador de Serviço

| Campo | Descrição |
|---|---|
| **Identificador** | UC04 |
| **Nome** | Buscar Prestador de Serviço |
| **Ator principal** | Cliente (Contratante) |
| **Atores secundários** | — |
| **Meta do ator** | Encontrar um prestador de serviço qualificado e disponível para contratar uma sessão |
| **Ação que aciona** | Cliente acessa a área de busca da plataforma |
| **Pré-condições** | Cliente com conta ativa na plataforma |
| **Pós-condições** | Cliente identifica prestador de serviço adequado e pode iniciar UC05 — Contratar Sessão |

**Estória de Usuário**

*Como **Cliente**, quero buscar prestadores de serviço por tipo, especialidade, localização e avaliação, para encontrar um profissional adequado e iniciar a contratação de uma sessão.*

**Critérios de aceite:**

1. O sistema oferece os filtros de busca: tipo de serviço (Personal Trainer ou Fisioterapeuta), especialidade, localização (cidade ou raio de distância em km) e modalidade de atendimento (presencial ou online).
2. Cada resultado exibe: nome, foto de perfil, especialidades, avaliação média (1 a 5), quantidade de sessões realizadas, valor da sessão e modalidade.
3. Ao selecionar um prestador de serviço, o cliente visualiza o perfil completo com portfólio (certificações, fotos, vídeos), registro prestador de serviço e agenda de disponibilidade.
4. Quando nenhum resultado é encontrado com os filtros aplicados, o sistema informa o cliente e sugere ampliar o raio de distância, remover filtros ou explorar modalidade online.
5. Os resultados são ordenados por relevância (avaliação e volume de sessões realizadas) como padrão; o cliente pode reordenar por menor preço ou maior proximidade.
6. O cliente pode acionar "Agendar Sessão" diretamente no perfil do prestador de serviço, iniciando UC05.

---

### UC05 — Contratar Sessão

| Campo | Descrição |
|---|---|
| **Identificador** | UC05 |
| **Nome** | Contratar Sessão |
| **Ator principal** | Cliente (Contratante) |
| **Atores secundários** | Prestador de Serviço (Contratado), Instituição Financeira |
| **Meta do ator** | Reservar e confirmar uma sessão com o prestador de serviço escolhido, realizando o pagamento de forma segura pela plataforma |
| **Ação que aciona** | Cliente visualiza perfil de prestador de serviço e seleciona "Agendar Sessão" (resultado de UC04) |
| **Pré-condições** | Cliente autenticado; prestador de serviço com ao menos um slot disponível na agenda |
| **Pós-condições** | Sessão com status CONFIRMADA; pagamento com status PAGO; slot marcado como OCUPADO; ambas as partes notificadas |
| **Risco** | Conflito de agendamento simultâneo no mesmo slot; prestador de serviço não confirmar dentro do prazo; pagamento recusado pela Instituição Financeira |

**Fluxo principal:**

| # | Ação do Ator | Resposta do Sistema |
|---|---|---|
| 1 | Cliente seleciona "Agendar Sessão" no perfil do prestador de serviço | Sistema exibe a agenda do prestador de serviço com slots disponíveis organizados por data |
| 2 | Cliente seleciona data e horário desejados | Sistema realiza reserva temporária do slot (bloqueio de concorrência por até 10 minutos) e exibe resumo: prestador de serviço, data, horário, duração e valor total |
| 3 | Cliente confirma a solicitação de agendamento | Sistema registra sessão com status AGENDADA e envia notificação ao prestador de serviço |
| 4 | Prestador de Serviço acessa a solicitação e confirma o atendimento | Sistema atualiza sessão para status AGUARDANDO_PAGAMENTO e solicita ao cliente que realize o pagamento |
| 5 | Cliente seleciona método de pagamento (PIX, cartão de crédito ou débito) e confirma | Sistema envia a transação à Instituição Financeira com valor, método e identificação da sessão |
| 6 | Instituição Financeira aprova o pagamento | Sistema registra Pagamento com status PAGO, atualiza sessão para CONFIRMADA, marca slot como OCUPADO e envia notificação com detalhes a ambas as partes |

**Fluxos alternativos:**

| FA | Situação | Comportamento do Sistema |
|---|---|---|
| FA1 | Prestador de Serviço não responde dentro do prazo | Sistema cancela a solicitação, libera o slot e notifica o cliente com orientação para escolher outro prestador de serviço ou horário |
| FA2 | Prestador de Serviço recusa o agendamento | Sistema libera o slot e notifica o cliente com o motivo informado pelo prestador de serviço |
| FA3 | Pagamento recusado pela Instituição Financeira | Sistema notifica o cliente e solicita nova forma de pagamento; sessão permanece em AGUARDANDO_PAGAMENTO por tempo limitado antes de ser cancelada |
| FA4 | Slot ocupado por outro cliente durante a reserva temporária | Sistema informa o conflito ao cliente e retorna à agenda do prestador de serviço para nova seleção |

---

### UC06 — Cancelar Sessão

| Campo | Descrição |
|---|---|
| **Identificador** | UC06 |
| **Nome** | Cancelar Sessão |
| **Ator principal** | Cliente (Contratante) / Prestador de Serviço (Contratado) |
| **Atores secundários** | Instituição Financeira (quando estorno é aplicável) |
| **Meta do ator** | Cancelar uma sessão agendada ou confirmada, liberando o horário e sendo informado sobre as condições de reembolso |
| **Ação que aciona** | Usuário seleciona uma sessão com status AGENDADA ou CONFIRMADA e aciona "Cancelar Sessão" |
| **Pré-condições** | Usuário autenticado; existe ao menos uma sessão com status AGENDADA ou CONFIRMADA associada ao usuário |
| **Pós-condições** | Sessão com status CANCELADA; slot liberado na agenda do prestador de serviço; outra parte notificada; estorno processado quando aplicável |
| **Risco** | Cancelamentos tardios prejudicando o prestador de serviço; falha no processamento do estorno pela Instituição Financeira |

**Fluxo principal:**

| # | Ação do Ator | Resposta do Sistema |
|---|---|---|
| 1 | Usuário acessa a lista de sessões agendadas ou confirmadas | Sistema exibe as sessões com: data, horário, nome da outra parte e status atual |
| 2 | Usuário seleciona a sessão que deseja cancelar | Sistema exibe a política de cancelamento: prazo para reembolso e eventuais taxas aplicáveis |
| 3 | Usuário confirma o cancelamento | Sistema atualiza sessão para status CANCELADA e libera o slot na agenda do prestador de serviço |
| 4 | — | Sistema notifica a outra parte (notificação na plataforma e e-mail) informando o cancelamento e o horário liberado |
| 5 | — | Se o pagamento já foi processado e o cancelamento está dentro do prazo de reembolso, o sistema envia solicitação de estorno à Instituição Financeira |
| 6 | Instituição Financeira confirma o estorno | Sistema atualiza Pagamento para status ESTORNADO e notifica o cliente confirmando o reembolso |

**Fluxos alternativos:**

| FA | Situação | Comportamento do Sistema |
|---|---|---|
| FA1 | Cancelamento fora do prazo de reembolso | Sistema informa que não há reembolso aplicável; sessão é cancelada sem estorno; outra parte é notificada |
| FA2 | Falha no processamento do estorno | Sistema registra a falha, mantém o pagamento com status ESTORNO_PENDENTE e abre protocolo de suporte para resolução manual |

---

## 3.3 Diagrama de Estados

### Sessão de Treino

A entidade `Sessão` representa o objeto de negócio central da plataforma. Seu ciclo de vida reflete todas as etapas do processo de contratação, da solicitação inicial até a conclusão ou cancelamento do atendimento.

```mermaid
stateDiagram-v2
    [*] --> AGENDADA : Cliente solicita agendamento (UC05)

    AGENDADA --> AGUARDANDO_PAGAMENTO : Prestador de Serviço confirma
    AGENDADA --> CANCELADA : Cliente cancela antes da confirmação (UC06)
    AGENDADA --> CANCELADA : Prazo de confirmação do prestador de serviço expirado

    AGUARDANDO_PAGAMENTO --> CONFIRMADA : Pagamento aprovado pela Instituição Financeira
    AGUARDANDO_PAGAMENTO --> CANCELADA : Prazo de pagamento expirado

    CONFIRMADA --> REALIZADA : Sessão é realizada
    CONFIRMADA --> CANCELADA : Cliente ou Prestador de Serviço cancela (UC06)

    REALIZADA --> [*]
    CANCELADA --> [*]
```

---

## 3.4 Protótipo
Link Protótipo:
 https://www.figma.com/make/kPV4neL5enMEayADwq80Vn/Dating-app-card-stack?t=QKCgD5dFrir13HDa-1&preview-route=%2Flogin%3Ftype%3Dclient

### 3.4.1 Visão Login
<img width="456" height="816" alt="image" src="https://github.com/user-attachments/assets/9fc493c7-c5f3-4a99-8631-a55ce1379020" />

### 3.4.2 Tela Inicial 
<img width="455" height="848" alt="image" src="https://github.com/user-attachments/assets/07211ebb-7a23-4c28-b78a-37edb5432358" />

### 3.4.3 Tela Agendamento de Serviço
<img width="461" height="830" alt="image" src="https://github.com/user-attachments/assets/74c880a8-95a8-4333-945a-20935d0c6846" />
<img width="457" height="837" alt="image" src="https://github.com/user-attachments/assets/5ee24bed-fc39-402f-adb9-3c1e21f2f638" />

### 3.4.4 Tela Pagamento
<img width="466" height="839" alt="image" src="https://github.com/user-attachments/assets/9b039fe5-7136-441b-821a-cd61a3a23412" />
 
### 3.4.5 Tela Sessões Agendadas
<img width="455" height="853" alt="image" src="https://github.com/user-attachments/assets/2b4707d2-cdea-490f-9f55-2f9ab6811039" />

### 3.4.6 Tela Historico 
<img width="477" height="850" alt="image" src="https://github.com/user-attachments/assets/9d9ec8a5-d13b-421d-a0ff-dd579f59e171" />

---

## 3.5 Requisitos Funcionais

A tabela abaixo mapeia cada requisito funcional ao respectivo caso de uso do sistema.

### Tabela 1 — Requisitos Funcionais por Caso de Uso

| ID | Requisito Funcional | Caso de Uso | Prioridade |
|---|---|---|---|
| RF01 | O sistema solicita e-mail ou telefone como primeiro passo do cadastro, antes de qualquer dado pessoal | UC01 | Alta |
| RF02 | O sistema envia código de verificação ao contato informado e valida a posse do contato; código expira em 15 minutos | UC01 | Alta |
| RF03 | O sistema exibe Termos de Uso e Política de Privacidade e registra o aceite explícito antes de prosseguir com o cadastro | UC01 | Alta |
| RF04 | O sistema permite criar perfil do tipo Contratante com campos: nome, senha, localização e objetivos pessoais | UC01 | Alta |
| RF05 | O sistema permite criar perfil do tipo Contratado com campos adicionais: tipo de prestador de serviço, registro (CREF/CREFITO), especialidades e modalidade de atendimento | UC01 | Alta |
| RF06 | O sistema impede cadastro com e-mail ou telefone já registrado e redireciona para recuperação de acesso sem expor dados da conta existente | UC01 | Alta |
| RF07 | O prestador de serviço pode preencher e atualizar dados do perfil público: descrição, registro prestador de serviço, valor da sessão e modalidade | UC02 | Alta |
| RF08 | O prestador de serviço pode adicionar e remover especialidades do perfil | UC02 | Alta |
| RF09 | O prestador de serviço pode gerenciar portfólio com certificações, fotos e vídeos (upload ou URL externa validada) | UC02 | Média |
| RF10 | O prestador de serviço pode criar slots de disponibilidade informando data, horário de início e fim | UC03 | Alta |
| RF11 | O sistema bloqueia criação de slots com conflito de horário e alerta o prestador de serviço | UC03 | Alta |
| RF12 | O prestador de serviço pode marcar slots como BLOQUEADO e editar ou remover slots existentes | UC03 | Média |
| RF13 | O sistema oferece filtros de busca por: tipo de serviço, especialidade, localização (cidade ou raio em km) e modalidade de atendimento | UC04 | Alta |
| RF14 | Os resultados de busca exibem: nome, foto, especialidades, avaliação média, quantidade de sessões realizadas, valor e modalidade | UC04 | Alta |
| RF15 | Ao selecionar um prestador de serviço, o sistema exibe perfil completo com portfólio e agenda de disponibilidade | UC04 | Alta |
| RF16 | Quando nenhum resultado é encontrado, o sistema informa o cliente e sugere ampliar raio, remover filtros ou explorar modalidade online | UC04 | Média |
| RF17 | O sistema ordena resultados por relevância (avaliação e volume de sessões) por padrão, com opção de reordenar por preço ou proximidade | UC04 | Média |
| RF18 | O sistema exibe a agenda do prestador de serviço com slots disponíveis organizados por data ao iniciar o agendamento | UC05 | Alta |
| RF19 | O sistema realiza reserva temporária do slot selecionado (bloqueio de concorrência por até 10 minutos) para evitar conflito de agendamento simultâneo | UC05 | Alta |
| RF20 | O sistema registra a sessão com status AGENDADA e notifica o prestador de serviço ao confirmar a solicitação | UC05 | Alta |
| RF21 | O sistema permite ao prestador de serviço confirmar ou recusar solicitações de agendamento pendentes | UC05 | Alta |
| RF22 | O sistema solicita pagamento ao cliente após confirmação do prestador de serviço | UC05 | Alta |
| RF23 | O sistema suporta os métodos de pagamento: PIX, cartão de crédito e cartão de débito | UC05 | Alta |
| RF24 | O sistema integra-se à Instituição Financeira (gateway externo) para processamento das transações; dados de cartão não são armazenados pela plataforma | UC05 | Alta |
| RF25 | O sistema atualiza sessão para CONFIRMADA, slot para OCUPADO e registra pagamento como PAGO após aprovação da Instituição Financeira | UC05 | Alta |
| RF26 | O sistema notifica ambas as partes com detalhes da sessão após conclusão do agendamento | UC05 | Alta |
| RF27 | O sistema cancela automaticamente a solicitação, libera o slot e notifica o cliente se o prestador de serviço não responder dentro do prazo | UC05 | Alta |
| RF28 | O sistema lista sessões com status AGENDADA ou CONFIRMADA para o usuário autenticado | UC06 | Alta |
| RF29 | O sistema exibe a política de cancelamento (prazo e condições de reembolso) antes de confirmar o cancelamento | UC06 | Alta |
| RF30 | O sistema atualiza sessão para CANCELADA e libera o slot na agenda do prestador de serviço ao confirmar o cancelamento | UC06 | Alta |
| RF31 | O sistema notifica a outra parte (notificação na plataforma e e-mail) ao ocorrer um cancelamento | UC06 | Alta |
| RF32 | O sistema solicita estorno à Instituição Financeira quando o pagamento foi processado e o cancelamento está dentro do prazo de reembolso | UC06 | Alta |
| RF33 | O sistema registra o pagamento como ESTORNADO após confirmação do estorno e notifica o cliente | UC06 | Alta |
| RF34 | O prestador de serviço pode criar plano de treino associado à sessão, com exercícios detalhados: grupo muscular, séries, repetições, carga, descanso e vídeo de demonstração | UC07 | Alta |
| RF35 | O sistema disponibiliza o plano de treino ao cliente e o notifica assim que for salvo pelo prestador de serviço | UC07 | Alta |
| RF36 | O cliente pode avaliar o prestador de serviço com nota de 1 a 5 e comentário após sessão realizada | UC08 | Média |
| RF37 | A avaliação é publicada no perfil público do prestador de serviço e impacta sua posição nos resultados de busca | UC08 | Média |

---

## 3.6 Requisitos Não Funcionais

**Nota sobre PCI-DSS:** A norma PCI-DSS (Payment Card Industry Data Security Standard) regula o processamento e armazenamento de dados de cartão de pagamento. A plataforma **não armazena dados de cartão** — essa responsabilidade é da **Instituição Financeira** (gateway externo). O RNF da plataforma é integrar-se exclusivamente a um gateway certificado PCI-DSS; a certificação PCI-DSS em si é requisito do Ator Instituição Financeira, não do sistema.

### Tabela 2 — Requisitos Não Funcionais por Caso de Uso

| ID | Requisito Não Funcional | Categoria | Caso(s) de Uso | Prioridade |
|---|---|---|---|---|
| RNF01 | A busca de prestadores de serviço deve retornar resultados em até 2 segundos | Desempenho | UC04 | Alta |
| RNF02 | A reserva temporária de slot deve expirar automaticamente em no máximo 10 minutos sem confirmação de pagamento | Desempenho | UC05 | Alta |
| RNF03 | O processamento da transação de pagamento deve ser concluído em até 5 segundos após o envio à Instituição Financeira | Desempenho | UC05 | Alta |
| RNF04 | Notificações de confirmação e cancelamento devem ser entregues com latência máxima de 5 segundos | Desempenho | UC05, UC06 | Alta |
| RNF05 | O código de verificação de contato deve expirar em no máximo 15 minutos | Segurança | UC01 | Alta |
| RNF06 | Senhas devem ser armazenadas com hash seguro (bcrypt, custo mínimo 10) | Segurança | UC01 | Alta |
| RNF07 | Toda comunicação entre cliente e servidor deve ser criptografada via HTTPS/TLS | Segurança | Todos | Alta |
| RNF08 | A plataforma deve integrar-se exclusivamente a gateways de pagamento certificados PCI-DSS e não armazenar dados de cartão | Segurança | UC05 | Alta |
| RNF09 | O sistema deve estar em conformidade com a LGPD: coleta de dados pessoais condicionada ao aceite explícito de termos; dados devem poder ser excluídos sob solicitação do titular | Segurança / Legal | UC01, Todos | Alta |
| RNF10 | A interface deve ser responsiva com suporte a dispositivos móveis e desktop | Usabilidade | Todos | Alta |
| RNF11 | O fluxo de contratação (UC05) não deve exigir mais de 5 interações do cliente da seleção do slot até a confirmação do pagamento | Usabilidade | UC05 | Média |
| RNF12 | O fluxo de criação de conta (UC01) deve ser segmentado em etapas claras: validação de contato → aceite de termos → dados de cadastro → tipo de perfil | Usabilidade | UC01 | Média |
| RNF13 | O sistema deve ter disponibilidade mínima de 99,9% (downtime máximo de ~8,7 horas/ano) | Disponibilidade | Todos | Alta |
| RNF14 | Vídeos enviados por upload devem ter tamanho máximo de 500 MB e suportar os formatos MP4 e MOV | Armazenamento | UC02, UC07 | Alta |
| RNF15 | Vídeos devem ser armazenados em serviço de object storage externo (ex.: AWS S3, Google Cloud Storage) e não no servidor da aplicação | Armazenamento | UC02, UC07 | Alta |
| RNF16 | A reprodução de vídeos deve ser feita via streaming, sem necessidade de download completo pelo cliente | Desempenho | UC02, UC07 | Alta |
| RNF17 | URLs externas de vídeos devem ser validadas antes de salvar para evitar links inválidos ou inacessíveis | Confiabilidade | UC02, UC07 | Média |
| RNF18 | A arquitetura deve suportar crescimento da base de usuários via escalabilidade horizontal, sem redesign da solução | Escalabilidade | Todos | Alta |
| RNF19 | O sistema deve ser modular para incorporar novos tipos de prestadores de serviço sem grandes refatorações | Manutenibilidade | Todos | Média |

---

# 4 Modelos de Projeto

Para os quatro casos de uso principais especificados na seção 3.2, os diagramas de sequência abaixo foram estruturados com aplicação dos padrões GRASP, evidenciando a responsabilidade distribuída entre objetos de `Fronteira`, `Controller` e `Entidade`.

## Figura 4.1 – Diagrama de Sequência do Caso de Uso UC01 Criar Conta

![Diagrama de Sequência do Caso de Uso UC01 Criar Conta](https://www.plantuml.com/plantuml/png/bLN1Rjim3BthAuIUCY31jkk03HsStWkiwMaNHg8x3h8OI7BGxUidsaASHgddd19Jxpq-yLdoVKmGKjyvbIWvrBlcqsUzqKqW2BfXdq0fC8c3lciSeKzufo5gC_vNU-wzXV17tpsXWmOin1HuWAIpWZ9PAR3B8gNIZ0M7OTIhoYhhKyh2kzX3e55JQXOibje9CrcRCALsmZm6RYb6OW_k3V1yuOJ-WU58Xf_1POo1mHYaqKMyM5EgZ4DllhtPjlwIiGwDI8TXf8FCweCwHmchtd_caYSZdBAMQJNiMajscPTAioIy6OFaMmxT1COEo7tC86pPuqAdHnd5IMDByS2UZkXMPgoyv_mYJr72G2sPazR3AyKarYUfIzBcFLVcqivr5rMUcOh-EAHbwOMdpXLmfhKm7qJ5yisn2VUv3CB0uW2BMVbPc9jXtr9DNZgd4dn5ltLE0bmw9dobFOKd31t7BUxYVwO31Yb1mIyzU05VA1SXV1Sstdpmjc0vDjprFYx9hX1MdZjSwuZ-5wn_UiS67FsL-QrreWC_OcZ9BTn2xFST9YnM2c9bvIax0fVE9FLNFN0XWLoOMiyVrdAnIdhJbJOehpNlVsEYepJH5M7-e3Q1yff25_6wDyiprkgh_Ag_aYpd-M8ye25m0p4lTMpBG_5UAIxSWBVgbbUvcQ36zMJbXRxF8l9D_WS0)


## Figura 4.2 – Diagrama de Sequência do Caso de Uso UC04 Buscar Prestador de Serviço
![Diagrama de Sequência do Caso de Uso UC04 Buscar Prestador de Serviço](https://www.plantuml.com/plantuml/png/ZLHFZne_3BtdKqISPgL5-Xr-fnwgfPJUggBItde96RFhoXEFd0ng--dhJ83vispXWepzdXtdlSnJJ4vIrv19c0Ziz_L__zkb_T15xyHk1RHUizWQx0xaY9wDSJvfPh4cX91WOLsqliHcprsedVosYsz0hkzowG6nXwPpmNWEIPZiOefRbpI1zFXzBWuvetCmwO2jy05ZH0wEUc0xIbnGczY2HqTOkxeS5SQP2svrr8ppZdkCE_yRwi-WYvLY7nfpsjaktmyxsNVMUOZHIV-tUZ13IN6pNHID0JqEw1bWtXj-uHxb4vBMuqUCBGSy0aPbldKS30UMnfr9LSAM7t-4oIqyMcAlyP-yygDjk3uL5CXIGyZvMwkKZ8pahWvbvhMr9cefkOSgM-KNJ2388_eOgzofX4hclJ8cIkSRcQAMhsV2X36VCfX0eTwHxyZ9PwZHRLODnoHPhm5pfN-JmITZyQi1L--GCARnYp76KR8QT9GpqKBm6PzZO-rTTlbwON_fjTIWcizvq6Pl62W2WKSE8sahh2znPjumHWt9qSi_-3VjKHJUWgWbrjoq18ddJURobMUQjUFGNu2S7imUY-ALiiweA-f5uZH-Omg-Gy1sSiPx9IgRgVdJWGbvKxusrRIPEfeYs03XfMi6JzoQCNm2Tj0CNjZikcSGbDNFBgRoNa9jdlIdQyZy1G00)

```plantuml
```

## Figura 4.3 – Diagrama de Sequência do Caso de Uso UC05 Contratar Sessão

![Diagrama de Sequência do Caso de Uso UC05 Contratar Sessão](https://www.plantuml.com/plantuml/png/hLR1RXez4BxxAInEH08f_-6_z51b1I7D8O0WkLMg9bw7ZkHTex4NjNcXFaXVh8EzNao45gXwYHRFp3VVztbsDdVE0_ccCiAZDrg-J6x_bsCviRKdu91SQ-V02W7AMvA3YK5TUpsGuAIApocq9CrW9J-McijeXxz_sP2uJP6K-bWxRjUW0YjdM4EjD1A4N3o43X7nQfkw1Fef1y_QGB7H_AlYvX7V7vy9jMTlZHma6GmMTKnYn6YA2b8yZmZ6GC-j8cH8XF3OHTR6-YcwhQrnfqt8S7pKnMEpU1uUkyWIDXdnRVebH6kc77_-A4T-OX2Z5TeQA9vJR32y4HzokVoqA0PHGAGt2MA8PNTXD-9q3OD5uLpD6Qun7cYltNNYqHq3jVdZ7Xu6EJcWd6vxsWBz0rynSJz0t5peNEGzBBdP5qjmbN6iZgSv8ZphQilrXA5Ci_ZzQO-1ZiCPnjBIVxTFM3VUkgvOWF4niUo6IiXuCZvFZC_Ua2eeWOkkjdIbNLFPBC9J9MMlgQfjI6jhK65e5ggkcKR2Z_KzvEDR52Hlq7bAKrn2Q-98Ojdkfj7N-cWaPQhkipAc9D0-AjqouwhQUdn3TImaGl6joYotftNdPk6vEyOxO5KHvY9Nm3TWy9rvU7vqm-BXfLXDY_bqyMrPF1HFz_FdnQL618IY1IpjTIFbMXyexhauJUV62UitIrLUKsblItlbH6t9AjQNuvGimAMVlLwU_kumAZJU4hxdg3imbaOoaWpJjZvSEHX_MEiIcDGkkYXFj-YzZ0weEE3qQ4ZfsOkIy-PHM8naOjzPBBEwYyYi8dIYS_ruJXRpsUFggPWMiV_5x-VHffFotDAjW1JGn5PsePejb779d5-i8I6Mz4jCSvslWiGnNmLINh5GUb2qSJgxBTAgSVzWkbOHfrzhpuix0_CTxjCEf3cFwcmV27PpWGYy5Kioo8MbJbykSU5TFDRvX_5lA4xQvlShxIrr_qWnmps_E_xJL4Ry0G00)

## Figura 4.4 – Diagrama de Sequência do Caso de Uso UC06 Cancelar Sessão

![Diagrama de Sequência do Caso de Uso UC06 Cancelar Sessão](https://www.plantuml.com/plantuml/png/fLPFYzi-4BtxKuYSil1R-9rwwA5iS59Qs2PX_vpBH9xi3YYQC1g7TZzzBKjPEx0sJdinakVDcpTlBE6xe21Q7roXf0xDS_d_9tDhIl0M7OXvn120YmAiifXPwGYzuin0C3Qjpw7lFYXfJHROV2KV2KYWHL8NwYB5ZcjVWVmsioTq40inXXQltRwmx5NOcLcMT42ld5ILAUHGafuUe0iLpPQqAP9oMcHebrt4iIuf7DdJ2Lr2EDRt-1PU4ciREfvtHP4TCBTV-fBDPmCsLf0Vv5yXvDVpcw87Qd8613VfZk9KCdAXT88mf-evr234DyL0NiEO6ciOBFjGEmNPikIyrQE2rXT46NuxfYNqLOoKlZG0Vz6EfEjysAg03YsnJ_q2D_hIOhfTWHrPQfjrf6IXx90TtoJVUASeIrHmhnYs80DKavohCatAkTAw3riPyz6otvCSG2uoffkO0daALxe6MeEZDv3yYPMBTRcwNomNqunAcAoxWh6AZhKz7piKa6yi8DJN6kFZjIBYlaslnaQIRHxozG5VA6ZacDzC7YpvFKUYJQq2Mn35DIljoK85SRJWjBjSJ8MHoLHiZW9lSMy4yR1Z5xWmPhXeHz6_1lBBlbccWuvwri6smZOcL-CAFhpk--Tq5PJ5y_m4ZkK_GzMxlCO6Ow8Hc206ZiAdLD0C48zgppnbcc8YckJU1v_rwl5fyx1UB3VHk-lTIrsFI1Yv3Xxow7kDpACAT07D7jmh6C-vsR_rAl4abVzkq-RdThLUhjPFg-lSGb-XjmJlHmoIb2iFsVRCiyJSKVBBLqNoZ0N63zSLnIv_JGxdOSMIiU1TyuX_M7y0)

---

## 4.5 Especificacao Complementar dos Modelos UML de Projeto

Os modelos abaixo complementam os diagramas anteriores sem substitui-los. A especificacao considera os casos de uso, requisitos funcionais, requisitos nao funcionais e classes de dominio ja descritos neste documento.

### 4.5.1 Modelos de Interacao para Realizacao dos Casos de Uso

#### UC01 - Criar Conta

```plantuml
@startuml
title UC01 - Criar Conta

actor "Usuario" as Usuario
boundary "TelaCadastro" as Tela
control "ContaController" as Controller
control "ContaService" as ContaService
control "ValidacaoContatoService" as Validacao
control "TermoService" as TermoService
entity "UsuarioRepository" as UsuarioRepository
entity "Cliente/Profissional" as Perfil

Usuario -> Tela : informa email ou telefone
Tela -> Controller : iniciarCadastro(contato)
Controller -> ContaService : solicitarCodigo(contato)
ContaService -> UsuarioRepository : existeContato(contato)
UsuarioRepository --> ContaService : contato disponivel
ContaService -> Validacao : gerarEEnviarCodigo(contato)
Validacao --> ContaService : codigo enviado
ContaService --> Controller : aguardando validacao
Controller --> Tela : solicitar codigo

Usuario -> Tela : informa codigo
Tela -> Controller : validarCodigo(contato, codigo)
Controller -> ContaService : validarCodigo(contato, codigo)
ContaService -> Validacao : verificarCodigo(contato, codigo)
Validacao --> ContaService : codigo valido
ContaService -> TermoService : obterTermosVigentes()
TermoService --> ContaService : termos
ContaService --> Controller : contato validado
Controller --> Tela : exibir termos e dados cadastrais

Usuario -> Tela : aceita termos e informa dados
Tela -> Controller : concluirCadastro(dados, tipoPerfil)
Controller -> ContaService : criarConta(dados, tipoPerfil)
ContaService -> Perfil : criar conforme tipoPerfil
ContaService -> TermoService : registrarAceite(usuario)
ContaService -> UsuarioRepository : salvar(usuario)
UsuarioRepository --> ContaService : usuario criado
ContaService --> Controller : conta criada
Controller --> Tela : exibir acesso liberado

@enduml
```

#### UC04 - Buscar Prestador de Servico

```plantuml
@startuml
title UC04 - Buscar Prestador de Servico

actor "Cliente" as Cliente
boundary "TelaBuscaPrestador" as Tela
control "BuscaController" as Controller
control "BuscaProfissionalService" as BuscaService
entity "ProfissionalRepository" as ProfissionalRepository
entity "AvaliacaoRepository" as AvaliacaoRepository
entity "AgendaRepository" as AgendaRepository

Cliente -> Tela : informa filtros
Tela -> Controller : buscarPrestadores(filtros)
Controller -> BuscaService : buscar(filtros)
BuscaService -> ProfissionalRepository : consultarPorFiltros(filtros)
ProfissionalRepository --> BuscaService : profissionais
BuscaService -> AvaliacaoRepository : obterMedias(profissionais)
AvaliacaoRepository --> BuscaService : avaliacoes medias
BuscaService -> AgendaRepository : obterSlotsDisponiveis(profissionais)
AgendaRepository --> BuscaService : slots disponiveis
BuscaService -> BuscaService : ordenar por relevancia

alt existem resultados
    BuscaService --> Controller : resultados
    Controller --> Tela : exibir profissionais
else nenhum resultado encontrado
    BuscaService --> Controller : resultado vazio
    Controller --> Tela : sugerir ampliar filtros
end

Cliente -> Tela : seleciona prestador
Tela -> Controller : obterPerfil(profissionalId)
Controller -> BuscaService : montarPerfilPublico(profissionalId)
BuscaService -> ProfissionalRepository : buscarComPortfolioEspecialidades(profissionalId)
BuscaService -> AgendaRepository : listarSlotsDisponiveis(profissionalId)
BuscaService --> Controller : perfil publico
Controller --> Tela : exibir perfil completo

@enduml
```

#### UC05 - Contratar Sessao

```plantuml
@startuml
title UC05 - Contratar Sessao

actor "Cliente" as Cliente
actor "Prestador de Servico" as Prestador
participant "Instituicao Financeira" as Gateway
boundary "TelaAgendamento" as Tela
control "SessaoController" as Controller
control "ContratacaoSessaoService" as Contratacao
control "PagamentoService" as PagamentoService
control "NotificacaoService" as Notificacao
entity "AgendaRepository" as AgendaRepository
entity "SessaoRepository" as SessaoRepository
entity "PagamentoRepository" as PagamentoRepository

Cliente -> Tela : seleciona slot disponivel
Tela -> Controller : reservarSlot(slotId)
Controller -> Contratacao : reservarTemporariamente(clienteId, slotId)
Contratacao -> AgendaRepository : bloquearSlotTemporariamente(slotId, 10 minutos)
AgendaRepository --> Contratacao : slot reservado
Contratacao --> Controller : resumo
Controller --> Tela : exibir resumo

Cliente -> Tela : confirma solicitacao
Tela -> Controller : solicitarSessao(reservaId)
Controller -> Contratacao : criarSolicitacao(reservaId)
Contratacao -> SessaoRepository : salvar(status=AGENDADA)
Contratacao -> Notificacao : notificarPrestador(sessao)
Notificacao -> Prestador : nova solicitacao

Prestador -> Controller : confirmarAtendimento(sessaoId)
Controller -> Contratacao : confirmarAtendimento(sessaoId)
Contratacao -> SessaoRepository : atualizarStatus(AGUARDANDO_PAGAMENTO)
Contratacao -> Notificacao : solicitarPagamento(cliente)
Notificacao -> Cliente : pagamento pendente

Cliente -> Tela : escolhe metodo de pagamento
Tela -> Controller : pagarSessao(sessaoId, metodo)
Controller -> PagamentoService : processarPagamento(sessaoId, metodo)
PagamentoService -> Gateway : autorizarPagamento(valor, metodo, sessaoId)

alt pagamento aprovado
    Gateway --> PagamentoService : aprovado
    PagamentoService -> PagamentoRepository : salvar(status=PAGO)
    PagamentoService -> SessaoRepository : atualizarStatus(CONFIRMADA)
    PagamentoService -> AgendaRepository : ocuparSlot(slotId)
    PagamentoService -> Notificacao : notificarConfirmacao(cliente, prestador)
else pagamento recusado
    Gateway --> PagamentoService : recusado
    PagamentoService -> Notificacao : notificarPagamentoRecusado(cliente)
end

@enduml
```

#### UC06 - Cancelar Sessao

```plantuml
@startuml
title UC06 - Cancelar Sessao

actor "Usuario" as Usuario
participant "Instituicao Financeira" as Gateway
boundary "TelaSessoes" as Tela
control "SessaoController" as Controller
control "CancelamentoSessaoService" as Cancelamento
control "PoliticaCancelamentoService" as Politica
control "PagamentoService" as PagamentoService
control "NotificacaoService" as Notificacao
entity "SessaoRepository" as SessaoRepository
entity "AgendaRepository" as AgendaRepository
entity "PagamentoRepository" as PagamentoRepository

Usuario -> Tela : seleciona sessao
Tela -> Controller : obterPoliticaCancelamento(sessaoId)
Controller -> Cancelamento : consultarPolitica(sessaoId)
Cancelamento -> SessaoRepository : buscar(sessaoId)
SessaoRepository --> Cancelamento : sessao
Cancelamento -> Politica : avaliar(sessao)
Politica --> Cancelamento : condicoes de cancelamento
Cancelamento --> Controller : politica
Controller --> Tela : exibir politica

Usuario -> Tela : confirma cancelamento
Tela -> Controller : cancelarSessao(sessaoId, motivo)
Controller -> Cancelamento : cancelar(sessaoId, usuarioId, motivo)
Cancelamento -> SessaoRepository : atualizarStatus(CANCELADA)
Cancelamento -> AgendaRepository : liberarSlot(slotId)
Cancelamento -> Notificacao : notificarOutraParte(sessao)

alt pagamento pago e reembolso aplicavel
    Cancelamento -> PagamentoRepository : buscarPorSessao(sessaoId)
    PagamentoRepository --> Cancelamento : pagamento
    Cancelamento -> PagamentoService : solicitarEstorno(pagamento)
    PagamentoService -> Gateway : estornar(transacaoId, valor)
    alt estorno aprovado
        Gateway --> PagamentoService : aprovado
        PagamentoService -> PagamentoRepository : atualizarStatus(ESTORNADO)
        PagamentoService -> Notificacao : notificarEstorno(cliente)
    else falha no estorno
        Gateway --> PagamentoService : falha
        PagamentoService -> PagamentoRepository : atualizarStatus(ESTORNO_PENDENTE)
    end
else sem reembolso
    Cancelamento -> Notificacao : notificarCancelamentoSemReembolso(cliente)
end

@enduml
```

### 4.5.2 Diagrama de Classes de Projeto

```plantuml
@startuml
title Diagrama de Classes de Projeto

skinparam classAttributeIconSize 0

package "Fronteira" {
    class TelaCadastro
    class TelaBuscaPrestador
    class TelaAgendamento
    class TelaSessoes
}

package "Controle" {
    class ContaController {
        +iniciarCadastro(contato)
        +validarCodigo(contato, codigo)
        +concluirCadastro(dados)
    }

    class BuscaController {
        +buscarPrestadores(filtros)
        +obterPerfil(profissionalId)
    }

    class SessaoController {
        +reservarSlot(slotId)
        +solicitarSessao(reservaId)
        +confirmarAtendimento(sessaoId)
        +pagarSessao(sessaoId, metodo)
        +cancelarSessao(sessaoId)
    }
}

package "Aplicacao" {
    class ContaService
    class BuscaProfissionalService
    class ContratacaoSessaoService
    class CancelamentoSessaoService
    class PagamentoService
    class NotificacaoService
    class PoliticaCancelamentoService
    class ValidacaoContatoService
    class TermoService
}

package "Dominio" {
    abstract class Usuario {
        -Long id
        -String nome
        -String email
        -String senhaHash
        -String telefone
        -String localizacao
        -String fotoPerfil
    }

    class Cliente {
        -String objetivos
    }

    class Profissional {
        -String tipoProfissional
        -String registroProfissional
        -String descricaoProfissional
        -Decimal valorSessao
        -String modalidadeAtendimento
    }

    class Especialidade
    class Portfolio

    class Agenda {
        +criarSlot(inicio, fim)
        +liberarSlot(slotId)
    }

    class SlotDisponivel {
        -DateTime dataHoraInicio
        -DateTime dataHoraFim
        -StatusSlot status
        +reservarTemporariamente()
        +ocupar()
        +liberar()
    }

    class Sessao {
        -StatusSessao status
        -Decimal valor
        -String modalidade
        +confirmar()
        +cancelar()
        +registrarRealizacao()
    }

    class Pagamento {
        -Decimal valor
        -MetodoPagamento metodoPagamento
        -StatusPagamento statusPagamento
        -String transacaoExternaId
        +marcarPago()
        +marcarEstornado()
    }

    class PlanoTreino
    class Exercicio
    class Avaliacao
}

package "Persistencia" {
    interface UsuarioRepository
    interface ProfissionalRepository
    interface AgendaRepository
    interface SessaoRepository
    interface PagamentoRepository
    interface AvaliacaoRepository
}

package "Integracoes" {
    interface GatewayPagamento
    interface ProvedorNotificacao
    interface ObjectStorage
}

Usuario <|-- Cliente
Usuario <|-- Profissional
Profissional "1" --> "1..*" Especialidade
Profissional "1" --> "0..*" Portfolio
Profissional "1" --> "1" Agenda
Agenda "1" --> "0..*" SlotDisponivel
Cliente "1" --> "0..*" Sessao
Profissional "1" --> "0..*" Sessao
Sessao "1" --> "1" SlotDisponivel
Sessao "1" --> "1" Pagamento
Sessao "1" --> "0..1" PlanoTreino
Sessao "1" --> "0..1" Avaliacao
PlanoTreino "1" --> "1..*" Exercicio

TelaCadastro --> ContaController
TelaBuscaPrestador --> BuscaController
TelaAgendamento --> SessaoController
TelaSessoes --> SessaoController
ContaController --> ContaService
BuscaController --> BuscaProfissionalService
SessaoController --> ContratacaoSessaoService
SessaoController --> CancelamentoSessaoService
SessaoController --> PagamentoService
ContaService --> UsuarioRepository
BuscaProfissionalService --> ProfissionalRepository
BuscaProfissionalService --> AvaliacaoRepository
BuscaProfissionalService --> AgendaRepository
ContratacaoSessaoService --> AgendaRepository
ContratacaoSessaoService --> SessaoRepository
ContratacaoSessaoService --> NotificacaoService
CancelamentoSessaoService --> SessaoRepository
CancelamentoSessaoService --> AgendaRepository
CancelamentoSessaoService --> PoliticaCancelamentoService
PagamentoService --> GatewayPagamento
PagamentoService --> PagamentoRepository
NotificacaoService --> ProvedorNotificacao

@enduml
```

### 4.5.3 Diagrama de Componentes com Interfaces Explicitas

```plantuml
@startuml
title Diagrama de Componentes com Interfaces Explicitas

skinparam componentStyle rectangle

actor "Cliente" as Cliente
actor "Prestador de Servico" as Prestador

component "Aplicativo Web/Mobile" as App
component "API REST" as API
component "Modulo de Contas" as Contas
component "Modulo de Busca" as Busca
component "Modulo de Agenda e Sessoes" as Sessoes
component "Modulo de Pagamentos" as Pagamentos
component "Modulo de Notificacoes" as Notificacoes
component "Modulo de Portfolio e Midias" as Midias
database "Banco de Dados Relacional" as DB
queue "Fila de Eventos" as Fila
cloud "Gateway de Pagamento" as Gateway
cloud "Servico de E-mail/Push" as ProviderNotificacao
cloud "Object Storage" as Storage

interface "IAPIPlataforma" as IAPI
interface "IContaService" as IConta
interface "IBuscaProfissionalService" as IBusca
interface "ISessaoService" as ISessao
interface "IPagamentoService" as IPagamento
interface "INotificacaoService" as INotificacao
interface "IMidiaService" as IMidia
interface "IUsuarioRepository" as IUsuarioRepo
interface "IProfissionalRepository" as IProfissionalRepo
interface "IAgendaRepository" as IAgendaRepo
interface "ISessaoRepository" as ISessaoRepo
interface "IPagamentoRepository" as IPagamentoRepo
interface "IGatewayPagamento" as IGateway
interface "IProvedorNotificacao" as IProviderNotif
interface "IObjectStorage" as IStorage

Cliente --> App
Prestador --> App
App --> IAPI
IAPI - API

API --> IConta
API --> IBusca
API --> ISessao
API --> IPagamento
API --> IMidia

IConta - Contas
IBusca - Busca
ISessao - Sessoes
IPagamento - Pagamentos
INotificacao - Notificacoes
IMidia - Midias

Contas --> IUsuarioRepo
Busca --> IProfissionalRepo
Busca --> IAgendaRepo
Sessoes --> IAgendaRepo
Sessoes --> ISessaoRepo
Sessoes --> INotificacao
Sessoes --> IPagamento
Pagamentos --> IPagamentoRepo
Pagamentos --> IGateway
Pagamentos --> INotificacao
Notificacoes --> IProviderNotif
Midias --> IStorage

IUsuarioRepo - DB
IProfissionalRepo - DB
IAgendaRepo - DB
ISessaoRepo - DB
IPagamentoRepo - DB
IGateway - Gateway
IProviderNotif - ProviderNotificacao
IStorage - Storage

Sessoes --> Fila : publica eventos de sessao
Pagamentos --> Fila : publica eventos de pagamento
Fila --> Notificacoes : consome eventos para envio assincrono

@enduml
```

| Interface | Responsabilidade |
|---|---|
| `IAPIPlataforma` | Expor operacoes da plataforma para o aplicativo web/mobile por HTTPS |
| `IContaService` | Criar conta, validar contato e registrar aceite de termos |
| `IBuscaProfissionalService` | Buscar profissionais por filtros e montar perfil publico |
| `ISessaoService` | Reservar slot, solicitar sessao, confirmar atendimento e cancelar sessao |
| `IPagamentoService` | Processar pagamento e solicitar estorno quando aplicavel |
| `INotificacaoService` | Enviar notificacoes de sessao, pagamento, cancelamento e estorno |
| `IGatewayPagamento` | Isolar a integracao com a Instituicao Financeira |
| `IObjectStorage` | Isolar armazenamento externo de imagens e videos |

### 4.5.4 Especificacao de Taticas e Padroes de Projeto e Arquitetura

| Decisao | Tatica ou Padrao | Aplicacao no Projeto | Requisitos Relacionados |
|---|---|---|---|
| Separar interface, aplicacao, dominio, persistencia e integracoes | Arquitetura em camadas | Controllers recebem requisicoes, services coordenam casos de uso e repositories isolam persistencia | RNF18, RNF19 |
| Organizar regras por caso de uso | Controller + Service Layer | `ContaService`, `BuscaProfissionalService`, `ContratacaoSessaoService`, `CancelamentoSessaoService` e `PagamentoService` centralizam fluxos | Todos os UCs |
| Isolar banco e fornecedores externos | Repository e Adapter | Repositories e interfaces externas evitam dependencia direta de tecnologia concreta | RNF08, RNF15, RNF19 |
| Evitar conflito de agenda | Lock no slot e reserva temporaria com TTL | `AgendaRepository` bloqueia o slot por ate 10 minutos durante a contratacao | RF19, RNF02 |
| Garantir consistencia entre sessao, pagamento e slot | Transacao de aplicacao | Pagamento aprovado atualiza `Pagamento`, `Sessao` e `SlotDisponivel` como uma unidade logica | RF25 |
| Nao bloquear o fluxo por notificacoes | Fila de eventos | Confirmacoes e cancelamentos publicam eventos processados pelo modulo de notificacoes | RF26, RF31, RNF04 |
| Proteger dados de pagamento | Gateway externo PCI-DSS | A plataforma nao armazena dados de cartao, apenas status e identificador da transacao | RF24, RNF08 |
| Melhorar desempenho da busca | Indexacao e cache de leitura | Filtros por localizacao, especialidade, modalidade e avaliacao devem usar indices e cache curto | RF13, RF17, RNF01 |
| Atender LGPD | Minimizacao de dados e consentimento explicito | Cadastro coleta dados em etapas, registra aceite de termos e permite exclusao de dados | RF01, RF03, RNF09 |
| Proteger credenciais | Hash seguro com bcrypt | Senhas sao persistidas apenas como `senhaHash` | RNF06 |
| Permitir crescimento da plataforma | Escalabilidade horizontal e componentes stateless | API e services podem rodar em multiplas instancias atras de balanceador | RNF13, RNF18 |
| Variar regra de cancelamento sem alterar controller | Strategy | `PoliticaCancelamentoService` encapsula regras de prazo, taxa e reembolso | UC06, RF29, RF32 |
| Criar perfis conforme tipo de usuario | Factory Method | Criacao de `Cliente` ou `Profissional` depende do `tipoPerfil` informado no cadastro | UC01, RF04, RF05 |
| Controlar transicoes da sessao | State / Maquina de estados | `Sessao` segue os estados `AGENDADA`, `AGUARDANDO_PAGAMENTO`, `CONFIRMADA`, `REALIZADA` e `CANCELADA` | UC05, UC06 |
