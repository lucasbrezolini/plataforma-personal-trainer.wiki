# Plataforma Digital para Contratação de Personal Trainers e Fisioterapeutas 

Este documento apresenta o planejamento de um sistema de software voltado para a contratação de profissionais da área de saúde e atividade física, como personal trainers e fisioterapeutas, para a realização de aulas ou sessões particulares.

O objetivo da plataforma é facilitar a conexão entre profissionais qualificados e pessoas interessadas em melhorar sua saúde, condicionamento físico ou realizar tratamentos fisioterapêuticos.

---

# 1 Objetivo

O objetivo deste projeto é desenvolver o planejamento de uma plataforma digital que permita a contratação de personal trainers e fisioterapeutas para aulas ou atendimentos particulares.

O sistema pretende oferecer um ambiente estruturado onde profissionais possam divulgar seus serviços e clientes possam encontrar especialistas de forma simples, segura e transparente.

A solução também busca organizar o processo de agendamento de sessões, registro de atendimentos e avaliações dos profissionais, criando um ambiente confiável para ambos os lados.

Além disso, a plataforma pode gerar receita por meio da cobrança de taxas de intermediação entre clientes e profissionais.

---

# 1.1 Necessidade de Negócio

Nos últimos anos, houve um crescimento significativo na busca por serviços relacionados à saúde, bem-estar e atividade física.

Cada vez mais pessoas procuram profissionais como personal trainers e fisioterapeutas para melhorar sua qualidade de vida, prevenir lesões ou realizar tratamentos físicos.

Apesar desse crescimento, o processo de contratação desses profissionais ainda ocorre de forma pouco estruturada.

Entre os principais problemas encontrados no modelo atual estão:

### Falta de visibilidade profissional

Muitos profissionais possuem dificuldade em divulgar seus serviços e alcançar novos clientes fora de seu círculo de contatos.

### Dificuldade de encontrar profissionais confiáveis

Clientes frequentemente não possuem acesso a informações confiáveis sobre a experiência ou qualificação do profissional.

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

2. O contato inicial com o profissional ocorre por meio de redes sociais ou aplicativos de mensagens.

3. O profissional informa seus serviços, valores e horários disponíveis.

4. A negociação de datas e horários acontece por mensagens.

5. O agendamento não é registrado em um sistema estruturado.

6. Após a realização da aula ou atendimento, não há um registro formal do serviço prestado.

Esse modelo dificulta tanto a visibilidade dos personal trainers, quanto aos clientes de acharem treinadores aos quais gostem.

---

## Personas

### Camila — Cliente em busca de um personal trainer

Camila tem 31 anos, trabalha em período integral e quer retomar a prática de exercícios após um longo período sedentário. Ela não tem indicações de confiança e sente dificuldade em encontrar um profissional qualificado.

**Dores:**
- Não sabe por onde começar a buscar um profissional confiável.
- Tem receio de contratar alguém sem verificar qualificações ou experiência.
- Perde tempo trocando mensagens para alinhar horários e valores antes de confirmar qualquer coisa.
- Já marcou sessões que foram canceladas de última hora sem aviso formal.

**Jornada atual (sem sistema):**

1. Sente a necessidade de contratar um personal trainer.
2. Pergunta a amigos, familiares e colegas de academia por indicações.
3. Busca perfis no Instagram e TikTok sem critério objetivo de qualificação.
4. Envia mensagem no WhatsApp ou Direct para dois ou três profissionais.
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

Fernanda tem 45 anos e precisa de fisioterapia para recuperação pós-cirúrgica. Ela não tem referências de profissionais na sua região e sente insegurança ao tentar contratar alguém por redes sociais.

**Dores:**
- Não consegue comparar profissionais de forma objetiva (preço, especialidade, avaliações).
- Tem dificuldade em encontrar horários compatíveis com sua rotina sem longas trocas de mensagens.
- Não há registro formal das sessões realizadas para acompanhar sua evolução.
- Sente falta de transparência sobre os valores cobrados antes de iniciar o tratamento.

**Jornada atual (sem sistema):**

1. Recebe alta hospitalar com orientação para iniciar fisioterapia.
2. Pede indicações ao médico e a conhecidos.
3. Busca clínicas e profissionais autônomos no Google Maps e grupos de WhatsApp.
4. Liga ou envia mensagem para verificar disponibilidade e especialidade.
5. Agenda uma sessão sem clareza sobre o currículo do profissional.
6. Vai ao atendimento sem saber com exatidão o valor cobrado.
7. Não tem acesso ao histórico de sessões anteriores nem ao plano de tratamento.
8. Avalia o profissional de forma verbal ou por grupos de WhatsApp, sem canal formal.

---

# 2 Contexto de Negócio e Processos

O sistema proposto está inserido no mercado de serviços de saúde e atividade física, que envolve profissionais autônomos como personal trainers e fisioterapeutas.
    
Esses profissionais geralmente trabalham de forma independente e dependem de redes sociais ou indicações para conquistar novos clientes.

Ao mesmo tempo, clientes interessados em melhorar sua saúde ou realizar tratamentos enfrentam dificuldades para encontrar profissionais confiáveis e disponíveis em sua região.

A plataforma proposta busca resolver esse problema criando um ambiente digital onde profissionais possam divulgar seus serviços e clientes possam contratar atendimentos de forma organizada.

O sistema atuará como um intermediador entre profissionais e clientes, oferecendo ferramentas para:

- criação de perfil profissional
- busca por profissionais
- agendamento de sessões
- registro de pagamentos
- avaliação dos serviços prestados

---

# 2.1 Modelo de Negócio Proposto (To Be)

No modelo proposto, a plataforma funcionará como um marketplace digital para serviços de saúde e atividade física.

O processo ocorrerá da seguinte forma:

**Cadastro do profissional:**

1. O profissional cria um perfil na plataforma.
2. O profissional cadastra suas especialidades (ex.: musculação, reabilitação, pilates).
3. O profissional monta seu portfólio com experiências, certificações e fotos.
4. O profissional define o valor da sessão e a modalidade de atendimento (presencial ou online).
5. O profissional configura sua agenda de disponibilidade, informando os slots de horário livres para booking.

**Contratação pelo cliente:**

6. O cliente cria uma conta na plataforma.
7. O cliente busca profissionais utilizando filtros como localização, especialidade e avaliações.
8. O cliente visualiza o perfil, portfólio e disponibilidade do profissional.
9. O cliente seleciona um slot disponível na agenda e solicita o agendamento de uma sessão de treinamento.
10. O profissional recebe a solicitação e confirma o horário — o slot é marcado como ocupado.
11. O sistema registra a sessão agendada e notifica ambas as partes.

**Realização e acompanhamento:**

12. O profissional elabora ou atualiza o plano de treino do cliente, definindo os exercícios da sessão.
13. A sessão é realizada e registrada no histórico do cliente e do profissional.
14. O sistema processa o pagamento da sessão.
15. Após a sessão, o cliente pode avaliar o profissional com nota e comentário.

Esse modelo permite maior organização, transparência e confiança na contratação dos serviços.

## Diagrama de Processo atual (original)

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

### Profissional

Especialização de Usuário que oferece serviços.

Atributos: tipoProfissional (PERSONAL_TRAINER / FISIOTERAPEUTA), registroProfissional (CREF/CREFITO), descricaoProfissional, valorSessao, modalidadeAtendimento (PRESENCIAL / ONLINE / AMBOS)

### Especialidade

Área de atuação do profissional (ex.: musculação, pilates, reabilitação).

Atributos: id, nome, descricao

### Portfolio

Item do portfólio do profissional (certificação, foto, caso de sucesso).

Atributos: id, titulo, descricao, tipo (CERTIFICACAO / FOTO / VIDEO / EXPERIENCIA), midiaUrl, dataPublicacao

### Agenda

Agenda de disponibilidade e ocupação do profissional para booking.

Atributos: id

### SlotDisponivel

Intervalo de tempo na agenda do profissional.

Atributos: id, dataHoraInicio, dataHoraFim, status (DISPONIVEL / OCUPADO / BLOQUEADO)

### Sessao

Sessão de treinamento ou atendimento agendado.

Atributos: id, data, horario, duracao, status (AGENDADA / CONFIRMADA / REALIZADA / CANCELADA), valor, modalidade, observacoes

### PlanoTreino

Plano de treino elaborado pelo profissional para uma sessão ou período.

Atributos: id, nome, objetivo, dataInicio, dataFim, observacoes

### Exercicio

Exercício incluído em um plano de treino.

Atributos: id, nome, descricao, grupoMuscular, series, repeticoes, carga, intervaloDescanso, videoReferenciaUrl

### Pagamento

Transação financeira associada a uma sessão.

Atributos: id, valor, metodoPagamento (PIX / CARTAO_CREDITO / CARTAO_DEBITO), statusPagamento (PENDENTE / PAGO / ESTORNADO), dataPagamento

### Avaliacao

Feedback do cliente após a realização da sessão.

Atributos: id, nota (1 a 5), comentario, dataAvaliacao

---

# 3 Casos de Uso e Requisitos

## 3.1 Diagrama de Casos de Uso
<img width="1080" height="904" alt="image" src="https://github.com/user-attachments/assets/3448f40c-f733-4ca5-88a2-28b4fab8d22b" />


---

## 3.2 Especificação do Cenário de Caso de Uso

### Tabela 3 - Descrição dos Casos de Uso

---

#### UC01 — Criar Conta

| Campo | Descrição |
|---|---|
| **Identificador** | UC01 |
| **Nome** | Criar Conta |
| **Ator principal** | Cliente / Prestador de Serviços |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Usuário acessa a plataforma pela primeira vez e deseja se cadastrar |
| **Pré-condições** | Usuário não possui cadastro na plataforma |
| **Pós-condições** | Conta criada e usuário autenticado na plataforma |
| **Risco** | Cadastro com dados inválidos ou e-mail já existente |

**Fluxo principal:**

1. Usuário acessa a tela de cadastro.
2. Usuário seleciona o tipo de conta (Cliente ou Prestador de Serviços).
3. Usuário preenche os dados obrigatórios (nome, e-mail, senha, telefone, localização).
4. Sistema valida os dados e cria a conta.
5. Usuário é autenticado e redirecionado para a tela inicial.

**Estória de Usuário**

Eu como **novo usuário (Cliente ou Prestador de Serviços)**

Gostaria de criar uma conta na plataforma informando meus dados pessoais

Para que seja possível acessar os serviços da plataforma

Considero estória atendida se for possível:

1. Selecionar o tipo de conta (cliente ou prestador).
2. Preencher e submeter o formulário de cadastro com dados válidos.
3. Receber confirmação de cadastro realizado com sucesso.
4. Ser redirecionado para a tela inicial autenticado.

---

#### UC02 — Login e Autenticação

| Campo | Descrição |
|---|---|
| **Identificador** | UC02 |
| **Nome** | Login e Autenticação |
| **Ator principal** | Cliente / Prestador de Serviços |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Usuário acessa a plataforma com conta já existente |
| **Pré-condições** | Usuário possui conta cadastrada na plataforma |
| **Pós-condições** | Usuário autenticado e com acesso às funcionalidades da plataforma |
| **Risco** | Credenciais inválidas; tentativas de acesso não autorizado |

**Fluxo principal:**

1. Usuário acessa a tela de login.
2. Usuário informa e-mail e senha.
3. Sistema valida as credenciais.
4. Usuário é autenticado e redirecionado para a tela inicial.

**Estória de Usuário**

Eu como **usuário cadastrado (Camila / Ricardo / Fernanda)**

Gostaria de realizar login na plataforma com meu e-mail e senha

Para que seja possível acessar minha conta e utilizar os serviços

Considero estória atendida se for possível:

1. Informar e-mail e senha e ser autenticado com sucesso.
2. Ser redirecionado para a tela inicial após o login.
3. Receber mensagem de erro clara ao informar credenciais inválidas.

---

#### UC03 — Realizar Busca por Serviço

| Campo | Descrição |
|---|---|
| **Identificador** | UC03 |
| **Nome** | Realizar Busca por Serviço |
| **Ator principal** | Cliente |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Cliente autenticado acessa a área de busca da plataforma |
| **Pré-condições** | Cliente autenticado na plataforma |
| **Pós-condições** | Cliente visualiza lista de profissionais filtrada com perfil, avaliações e disponibilidade |
| **Risco** | Resultados irrelevantes por filtros mal definidos; profissional com perfil incompleto aparecer nos resultados |

**Fluxo principal:**

1. Cliente acessa a área de busca da plataforma.
2. Cliente informa o tipo de serviço desejado (personal trainer ou fisioterapeuta).
3. Cliente aplica filtros opcionais de especialidade, localização e modalidade.
4. Sistema retorna lista de profissionais com perfil, avaliações e valor da sessão.
5. Cliente seleciona um profissional e visualiza seu perfil completo, portfólio e agenda.

**Estória de Usuário**

Eu como **cliente (Camila / Fernanda)**

Gostaria de buscar profissionais por especialidade, localização e nota

Para que seja possível encontrar um profissional qualificado e disponível na minha região

Considero estória atendida se for possível:

1. Aplicar filtros de especialidade, localização e modalidade de atendimento.
2. Visualizar lista de profissionais com perfil, avaliações e valor da sessão.
3. Ampliar os critérios de busca quando nenhum resultado for encontrado.
4. Acessar o perfil completo, portfólio e agenda de um profissional selecionado.

---

#### UC04 — Consultar Recomendações de Profissionais

| Campo | Descrição |
|---|---|
| **Identificador** | UC04 |
| **Nome** | Consultar Recomendações de Profissionais |
| **Ator principal** | Cliente |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Cliente acessa a tela inicial ou área de recomendações da plataforma |
| **Pré-condições** | Cliente autenticado na plataforma |
| **Pós-condições** | Cliente visualiza lista de profissionais recomendados com base em avaliações e relevância |
| **Risco** | Recomendações pouco personalizadas no início, antes de o sistema acumular histórico do cliente |

**Fluxo principal:**

1. Cliente acessa a área de recomendações da plataforma.
2. Sistema exibe profissionais com maior avaliação, relevância ou próximos à localização do cliente.
3. Cliente visualiza o perfil dos profissionais recomendados.

**Estória de Usuário**

Eu como **cliente (Camila / Fernanda)**

Gostaria de visualizar recomendações de profissionais qualificados na plataforma

Para que seja possível encontrar boas opções sem precisar realizar uma busca manual

Considero estória atendida se for possível:

1. Visualizar profissionais recomendados na tela inicial ou em área dedicada.
2. Ver perfil, avaliações e especialidades dos profissionais recomendados.
3. Acessar o perfil completo de um profissional recomendado com um clique.

---

#### UC05 — Contratar Serviço

| Campo | Descrição |
|---|---|
| **Identificador** | UC05 |
| **Nome** | Contratar Serviço |
| **Ator principal** | Cliente |
| **Atores secundários** | Prestador de Serviços, Plataforma |
| **Ação que aciona** | Cliente visualiza o perfil e disponibilidade de um profissional (UC03) |
| **Pré-condições** | Cliente autenticado; profissional com ao menos um slot disponível na agenda |
| **Pós-condições** | Sessão criada com status AGENDADA; slot marcado como OCUPADO; pagamento processado; ambos notificados |
| **Risco** | Conflito de agendamento simultâneo no mesmo slot; profissional não confirmar dentro do prazo |

**Fluxo principal:**

1. Cliente seleciona um slot disponível na agenda do profissional.
2. Cliente confirma a solicitação de agendamento.
3. Sistema cria a sessão com status AGENDADA e notifica o profissional.
4. Profissional confirma o agendamento.
5. Sistema solicita o pagamento ao cliente.
6. Cliente realiza o pagamento.
7. Sistema atualiza o slot para OCUPADO e notifica ambas as partes.

**Estória de Usuário**

Eu como **cliente (Camila / Fernanda)**

Gostaria de contratar uma sessão com um profissional selecionando um horário disponível e realizando o pagamento na plataforma

Para que seja possível confirmar o atendimento de forma organizada e segura

Considero estória atendida se for possível:

1. Selecionar um slot disponível na agenda do profissional.
2. Confirmar a solicitação de agendamento.
3. Realizar o pagamento pelo método desejado (PIX, cartão de crédito ou débito).
4. Receber confirmação da sessão agendada com data, horário e profissional.

---

#### UC06 — Gerenciar Agenda de Serviços Contratados

| Campo | Descrição |
|---|---|
| **Identificador** | UC06 |
| **Nome** | Gerenciar Agenda de Serviços Contratados |
| **Ator principal** | Cliente / Prestador de Serviços |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Usuário acessa a área de agenda da plataforma |
| **Pré-condições** | Usuário autenticado com ao menos uma sessão agendada |
| **Pós-condições** | Usuário visualiza e gerencia suas sessões agendadas; cancelamentos são registrados e as partes são notificadas |
| **Risco** | Cancelamentos de última hora sem aviso com antecedência suficiente |

**Fluxo principal:**

1. Usuário acessa a área de agenda da plataforma.
2. Sistema exibe as sessões agendadas com data, horário, profissional/cliente e status.
3. Usuário seleciona uma sessão para visualizar detalhes ou cancelar.
4. Ao cancelar, o sistema atualiza o status da sessão para CANCELADA, libera o slot e notifica a outra parte.

**Estória de Usuário**

Eu como **cliente ou prestador de serviços (Camila / Ricardo / Fernanda)**

Gostaria de visualizar e gerenciar minha agenda de sessões agendadas

Para que seja possível acompanhar meus compromissos e cancelar quando necessário

Considero estória atendida se for possível:

1. Visualizar todas as sessões agendadas com data, horário e status.
2. Cancelar uma sessão agendada.
3. Receber notificação quando a outra parte cancelar uma sessão.

---

#### UC07 — Gerenciar Histórico de Serviços Contratados

| Campo | Descrição |
|---|---|
| **Identificador** | UC07 |
| **Nome** | Gerenciar Histórico de Serviços Contratados |
| **Ator principal** | Cliente |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Cliente acessa a área de histórico da plataforma |
| **Pré-condições** | Cliente autenticado com ao menos uma sessão realizada |
| **Pós-condições** | Cliente visualiza o histórico de sessões realizadas e pode avaliar o profissional |
| **Risco** | Histórico incompleto caso sessões não sejam marcadas corretamente como REALIZADA |

**Fluxo principal:**

1. Cliente acessa a área de histórico da plataforma.
2. Sistema exibe a lista de sessões realizadas com data, profissional e plano de treino associado.
3. Cliente seleciona uma sessão para visualizar os detalhes.
4. Cliente pode avaliar o profissional da sessão selecionada.

**Estória de Usuário**

Eu como **cliente (Camila / Fernanda)**

Gostaria de visualizar o histórico das minhas sessões realizadas e avaliar os profissionais

Para que seja possível acompanhar minha evolução e contribuir com a reputação da plataforma

Considero estória atendida se for possível:

1. Visualizar lista de sessões realizadas com data, profissional e plano de treino.
2. Acessar o detalhe de uma sessão passada.
3. Avaliar o profissional com nota de 1 a 5 e comentário.

---

#### UC08 — Gerenciar Perfil Profissional

| Campo | Descrição |
|---|---|
| **Identificador** | UC08 |
| **Nome** | Gerenciar Perfil Profissional |
| **Ator principal** | Prestador de Serviços |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Profissional acessa a área de perfil da plataforma após cadastro |
| **Pré-condições** | Profissional autenticado com conta criada na plataforma |
| **Pós-condições** | Perfil atualizado e visível para clientes na busca |
| **Risco** | Perfil incompleto reduz a visibilidade do profissional nos resultados de busca |

**Fluxo principal:**

1. Profissional acessa a área de perfil da plataforma.
2. Profissional preenche ou atualiza seus dados (descrição, tipo, registro profissional, valor da sessão, modalidade).
3. Profissional configura suas especialidades.
4. Profissional gerencia seu portfólio (certificações, fotos, vídeos, experiências).
5. Sistema salva as informações e atualiza o perfil público.

**Estória de Usuário**

Eu como **prestador de serviços (Ricardo)**

Gostaria de criar e manter meu perfil profissional com especialidades, portfólio e informações de atendimento

Para que seja possível ser encontrado por clientes e demonstrar minha qualificação

Considero estória atendida se for possível:

1. Preencher dados profissionais (descrição, registro, valor da sessão, modalidade).
2. Adicionar e remover especialidades do perfil.
3. Fazer upload de certificações, fotos e vídeos no portfólio.
4. Visualizar como o perfil será exibido para os clientes.

---

#### UC09 — Gerenciar Agenda de Horários Disponíveis

| Campo | Descrição |
|---|---|
| **Identificador** | UC09 |
| **Nome** | Gerenciar Agenda de Horários Disponíveis |
| **Ator principal** | Prestador de Serviços |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Profissional acessa a área de agenda da plataforma |
| **Pré-condições** | Profissional autenticado com perfil criado na plataforma |
| **Pós-condições** | Slots de disponibilidade criados e visíveis para clientes na busca |
| **Risco** | Profissional não atualizar a agenda e clientes solicitarem sessões em horários indisponíveis; conflito entre slots |

**Fluxo principal:**

1. Profissional acessa a área de agenda na plataforma.
2. Profissional cria slots informando data, horário de início e horário de fim.
3. Sistema valida a ausência de conflitos de horário.
4. Sistema registra os slots com status DISPONIVEL e os torna visíveis para clientes.

**Estória de Usuário**

Eu como **prestador de serviços (Ricardo)**

Gostaria de configurar minha agenda de horários disponíveis e bloquear horários quando necessário

Para que seja possível receber solicitações de agendamento apenas nos horários em que estou disponível

Considero estória atendida se for possível:

1. Criar slots de disponibilidade com data, horário de início e fim.
2. Receber alerta ao tentar criar um slot em conflito com outro já existente.
3. Bloquear horários sem associá-los a uma sessão.
4. Editar ou remover slots existentes.

---

#### UC10 — Gerenciar Serviços Requisitados

| Campo | Descrição |
|---|---|
| **Identificador** | UC10 |
| **Nome** | Gerenciar Serviços Requisitados |
| **Ator principal** | Prestador de Serviços |
| **Atores secundários** | Cliente, Plataforma |
| **Ação que aciona** | Cliente solicita agendamento de sessão com o profissional (UC05) |
| **Pré-condições** | Profissional autenticado; existe ao menos uma solicitação de agendamento pendente |
| **Pós-condições** | Agendamento confirmado ou recusado; cliente notificado; slot atualizado |
| **Risco** | Profissional não responder dentro do prazo, deixando o cliente sem retorno |

**Fluxo principal:**

1. Profissional acessa a área de solicitações da plataforma.
2. Sistema exibe as solicitações de agendamento pendentes com dados do cliente e horário solicitado.
3. Profissional confirma ou recusa a solicitação.
4. Sistema atualiza o status da sessão e notifica o cliente.

**Estória de Usuário**

Eu como **prestador de serviços (Ricardo)**

Gostaria de visualizar, confirmar ou recusar solicitações de agendamento enviadas por clientes

Para que seja possível controlar minha agenda e aceitar apenas os compromissos que posso cumprir

Considero estória atendida se for possível:

1. Visualizar solicitações de agendamento pendentes com dados do cliente e horário.
2. Confirmar uma solicitação e ter o slot atualizado automaticamente para OCUPADO.
3. Recusar uma solicitação com notificação ao cliente e liberação do slot.
4. Receber alerta caso não responda à solicitação dentro do prazo.

---

#### UC11 — Elaborar Plano de Treino

| Campo | Descrição |
|---|---|
| **Identificador** | UC11 |
| **Nome** | Elaborar Plano de Treino |
| **Ator principal** | Prestador de Serviços |
| **Atores secundários** | Cliente, Plataforma |
| **Ação que aciona** | Sessão confirmada com status AGENDADA (UC05) |
| **Pré-condições** | Profissional autenticado; sessão com status AGENDADA associada ao cliente |
| **Pós-condições** | Plano de treino criado e associado à sessão; cliente notificado e com acesso ao plano |
| **Risco** | Profissional não elaborar o plano antes da sessão; plano descartado em caso de cancelamento |

**Fluxo principal:**

1. Profissional acessa a sessão agendada na plataforma.
2. Profissional cria um plano de treino informando nome e objetivo.
3. Profissional acessa a biblioteca de exercícios e adiciona exercícios ao plano (grupo muscular, séries, repetições, carga, descanso, vídeo de demonstração).
4. Profissional salva e associa o plano à sessão.
5. Sistema disponibiliza o plano para o cliente e o notifica.

**Estória de Usuário**

Eu como **prestador de serviços (Ricardo)**

Gostaria de elaborar um plano de treino com exercícios detalhados e vídeos de demonstração para uma sessão agendada

Para que seja possível orientar o cliente com antecedência e organizar a sessão de forma estruturada

Considero estória atendida se for possível:

1. Criar um plano de treino associado a uma sessão agendada.
2. Buscar e adicionar exercícios da biblioteca com grupo muscular, séries, repetições, carga e descanso.
3. Associar vídeo de demonstração a cada exercício (upload ou URL externa).
4. Reutilizar um plano existente como base para um novo.
5. O cliente ser notificado e ter acesso ao plano assim que ele for salvo.

---

#### UC12 — Consultar Histórico de Serviços Prestados

| Campo | Descrição |
|---|---|
| **Identificador** | UC12 |
| **Nome** | Consultar Histórico de Serviços Prestados |
| **Ator principal** | Prestador de Serviços |
| **Atores secundários** | Plataforma |
| **Ação que aciona** | Profissional acessa a área de histórico da plataforma |
| **Pré-condições** | Profissional autenticado com ao menos uma sessão realizada |
| **Pós-condições** | Profissional visualiza o histórico de sessões realizadas com dados dos clientes e planos de treino |
| **Risco** | Histórico incompleto caso sessões não sejam marcadas corretamente como REALIZADA |

**Fluxo principal:**

1. Profissional acessa a área de histórico da plataforma.
2. Sistema exibe a lista de sessões realizadas com data, cliente, valor e avaliação recebida.
3. Profissional seleciona uma sessão para visualizar os detalhes e o plano de treino utilizado.

**Estória de Usuário**

Eu como **prestador de serviços (Ricardo)**

Gostaria de consultar o histórico de sessões realizadas com cada cliente

Para que seja possível acompanhar minha produção, os planos aplicados e as avaliações recebidas

Considero estória atendida se for possível:

1. Visualizar lista de sessões realizadas com data, cliente e valor.
2. Acessar o detalhe de uma sessão passada com o plano de treino utilizado.
3. Visualizar a avaliação recebida do cliente para cada sessão.

---

## 3.3 Diagrama de Estados

### Sessao

A entidade `Sessao` é a central do negócio e possui o ciclo de vida mais rico do sistema.

```mermaid
stateDiagram-v2
    [*] --> AGENDADA : Cliente solicita agendamento

    AGENDADA --> CONFIRMADA : Profissional confirma
    AGENDADA --> CANCELADA : Cliente cancela antes da confirmação
    AGENDADA --> CANCELADA : Prazo de confirmação expirado

    CONFIRMADA --> REALIZADA : Sessão é realizada
    CONFIRMADA --> CANCELADA : Cliente ou profissional cancela

    REALIZADA --> [*]
    CANCELADA --> [*]
```

---

### SlotDisponivel

A entidade `SlotDisponivel` controla a disponibilidade da agenda do profissional.

```mermaid
stateDiagram-v2
    [*] --> DISPONIVEL : Profissional cria slot

    DISPONIVEL --> OCUPADO : Sessão confirmada pelo profissional
    DISPONIVEL --> BLOQUEADO : Profissional bloqueia o horário

    OCUPADO --> DISPONIVEL : Sessão cancelada

    BLOQUEADO --> DISPONIVEL : Profissional desbloqueia

    OCUPADO --> [*]
```

---

### Pagamento

A entidade `Pagamento` registra o ciclo financeiro de cada sessão realizada.

```mermaid
stateDiagram-v2
    [*] --> PENDENTE : Sessão marcada como REALIZADA

    PENDENTE --> PAGO : Cliente realiza o pagamento

    PAGO --> ESTORNADO : Estorno solicitado e aprovado

    PAGO --> [*]
    ESTORNADO --> [*]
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

### Tabela 1 - Lista de Requisitos Funcionais

| ID | Descrição | Caso de Uso | Prioridade |
|---|---|---|---|
| RF01 | O sistema deve permitir que clientes e profissionais criem conta informando nome, e-mail, senha, telefone e localização | UC01 | Alta |
| RF02 | O sistema deve autenticar usuários por e-mail e senha | UC02 | Alta |
| RF03 | O cliente deve poder buscar profissionais por tipo de serviço, especialidade, localização e modalidade | UC03 | Alta |
| RF04 | O sistema deve exibir perfil completo, portfólio, avaliações, valor e disponibilidade do profissional nos resultados de busca | UC03 | Alta |
| RF05 | O sistema deve sugerir ampliar os critérios de busca quando nenhum resultado for encontrado | UC03 | Média |
| RF06 | O sistema deve exibir recomendações de profissionais com base em avaliações, relevância e localização do cliente | UC04 | Média |
| RF07 | O cliente deve poder selecionar um slot disponível na agenda do profissional e solicitar agendamento | UC05 | Alta |
| RF08 | O sistema deve notificar o profissional ao receber uma solicitação de agendamento | UC05 | Alta |
| RF09 | O sistema deve processar o pagamento da sessão após confirmação do agendamento | UC05 | Alta |
| RF10 | O sistema deve suportar os métodos de pagamento PIX, cartão de crédito e cartão de débito | UC05 | Alta |
| RF11 | O sistema deve suportar estorno de pagamentos | UC05 | Alta |
| RF12 | O sistema deve repassar o valor ao profissional após confirmação do pagamento | UC05 | Alta |
| RF13 | O usuário deve poder visualizar e cancelar sessões agendadas pela área de agenda | UC06 | Alta |
| RF14 | O sistema deve notificar a outra parte ao ocorrer um cancelamento de sessão | UC06 | Alta |
| RF15 | O sistema deve liberar o slot na agenda ao cancelar uma sessão | UC06 | Alta |
| RF16 | O cliente deve poder visualizar o histórico de sessões realizadas com data, profissional e plano de treino | UC07 | Média |
| RF17 | O cliente deve poder avaliar o profissional com nota de 1 a 5 e comentário após a sessão realizada | UC07 | Média |
| RF18 | A avaliação deve ser publicada no perfil público do profissional | UC07 | Média |
| RF19 | O profissional deve poder preencher e atualizar seus dados de perfil (descrição, registro profissional, valor da sessão, modalidade) | UC08 | Alta |
| RF20 | O profissional deve poder configurar suas especialidades no perfil | UC08 | Alta |
| RF21 | O profissional deve poder gerenciar seu portfólio com certificações, fotos e vídeos | UC08 | Média |
| RF22 | O profissional deve poder criar slots de disponibilidade com data, horário de início e fim | UC09 | Alta |
| RF23 | O sistema deve bloquear a criação de slots com conflito de horário | UC09 | Alta |
| RF24 | O profissional deve poder criar slots com status BLOQUEADO | UC09 | Média |
| RF25 | O profissional deve poder editar e remover slots existentes | UC09 | Média |
| RF26 | O profissional deve poder visualizar, confirmar e recusar solicitações de agendamento pendentes | UC10 | Alta |
| RF27 | O sistema deve cancelar a solicitação e liberar o slot caso o profissional não responda dentro do prazo | UC10 | Alta |
| RF28 | O profissional deve poder criar um plano de treino associado a uma sessão agendada | UC11 | Alta |
| RF29 | O profissional deve poder adicionar exercícios ao plano com grupo muscular, séries, repetições, carga, descanso e vídeo de demonstração | UC11 | Alta |
| RF30 | O sistema deve disponibilizar o plano de treino para o cliente e notificá-lo assim que for salvo | UC11 | Alta |
| RF31 | O sistema deve permitir duplicar um plano de treino existente para reutilização | UC11 | Média |
| RF32 | O profissional deve poder associar vídeo de demonstração a cada exercício via upload ou URL externa | UC11 | Alta |
| RF33 | O profissional deve poder visualizar o histórico de sessões realizadas com dados dos clientes, planos aplicados e avaliações recebidas | UC12 | Média |

---

## 3.6 Requisitos Não Funcionais

### Tabela 2 - Lista de Requisitos Não Funcionais

| ID | Descrição | Categoria | Prioridade |
|---|---|---|---|
| RNF01 | A busca de profissionais deve retornar resultados em até 2 segundos | Desempenho | Alta |
| RNF02 | Notificações de confirmação e cancelamento devem ser entregues com latência máxima de 5 segundos | Desempenho | Alta |
| RNF03 | Senhas devem ser armazenadas com hash seguro (ex.: bcrypt) | Segurança | Alta |
| RNF04 | Transações de pagamento devem seguir os padrões PCI-DSS | Segurança | Alta |
| RNF05 | O sistema deve estar em conformidade com a LGPD no tratamento de dados pessoais | Segurança | Alta |
| RNF06 | Toda comunicação entre cliente e servidor deve ser criptografada via HTTPS/TLS | Segurança | Alta |
| RNF07 | A interface deve ser responsiva, com suporte a dispositivos móveis e desktop | Usabilidade | Alta |
| RNF08 | O fluxo de contratação de serviço não deve exigir mais de 4 passos do cliente | Usabilidade | Média |
| RNF09 | O sistema deve ter disponibilidade mínima de 99,9% | Disponibilidade | Alta |
| RNF10 | Vídeos enviados por upload devem ter tamanho máximo definido e suportar os formatos MP4 e MOV | Armazenamento | Alta |
| RNF11 | Vídeos devem ser armazenados em serviço de object storage externo (ex.: AWS S3, Google Cloud Storage) e não no servidor da aplicação | Armazenamento | Alta |
| RNF12 | A reprodução de vídeos deve ser feita via streaming, sem necessidade de download completo pelo cliente | Desempenho | Alta |
| RNF13 | URLs externas de vídeos devem ser validadas antes de salvar para evitar links inválidos | Confiabilidade | Média |
| RNF14 | A arquitetura deve permitir o crescimento da base de usuários sem necessidade de redesign (escalabilidade horizontal) | Escalabilidade | Alta |
| RNF15 | O sistema deve ser modular o suficiente para incorporar novos tipos de profissionais sem grandes refatorações | Manutenibilidade | Média |
