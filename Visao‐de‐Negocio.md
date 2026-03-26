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

Esse modelo apresenta baixa organização, pouca transparência e limita a visibilidade dos profissionais.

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

## Diagrama de Processo revisado 

```mermaid
sequenceDiagram
    actor Cliente
    actor Profissional
    participant Plataforma
    participant Agenda
    participant Sessao
    participant PlanoTreino
    participant Pagamento
    participant Avaliacao

    rect rgb(220, 235, 255)
        Note over Profissional, Agenda: Cadastro do Profissional
        Profissional->>Plataforma: Cria perfil (dados, especialidades, portfólio)
        Profissional->>Plataforma: Define valor da sessão e modalidade
        Profissional->>Agenda: Configura slots de disponibilidade
        Agenda-->>Plataforma: Slots registrados como DISPONIVEL
    end

    rect rgb(220, 255, 230)
        Note over Cliente, Sessao: Busca e Contratação
        Cliente->>Plataforma: Cria conta
        Cliente->>Plataforma: Busca profissionais (localização, especialidade, avaliações)
        Plataforma-->>Cliente: Retorna lista de profissionais com perfil e agenda
        Cliente->>Agenda: Seleciona slot disponível
        Cliente->>Plataforma: Solicita agendamento de sessão
        Plataforma->>Profissional: Notifica solicitação
        Profissional->>Plataforma: Confirma agendamento
        Plataforma->>Sessao: Cria Sessao (status: AGENDADA)
        Plataforma->>Agenda: Marca slot como OCUPADO
        Plataforma-->>Cliente: Notifica confirmação
        Plataforma-->>Profissional: Notifica confirmação
    end

    rect rgb(255, 245, 220)
        Note over Profissional, Avaliacao: Realização e Acompanhamento
        Profissional->>PlanoTreino: Elabora Plano de Treino com exercícios
        PlanoTreino-->>Sessao: Associado à sessão agendada
        Plataforma-->>Cliente: Disponibiliza plano de treino
        Note over Cliente, Profissional: Sessão realizada
        Plataforma->>Sessao: Atualiza status para REALIZADA
        Plataforma->>Pagamento: Gera cobrança (status: PENDENTE)
        Cliente->>Pagamento: Realiza pagamento
        Pagamento-->>Plataforma: Status atualizado para PAGO
        Plataforma-->>Profissional: Repassa valor da sessão
        Cliente->>Avaliacao: Registra nota e comentário
        Avaliacao-->>Profissional: Avaliação publicada no perfil
    end
```

---

# 2.2 Diagrama de Classes de Domínio

## Diagrama atual (original)

<img width="781" height="564" alt="diagrama de classes drawio" src="https://github.com/user-attachments/assets/5745f138-10b1-421c-a392-6afa7dd66b09" />

---

## Diagrama revisado 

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

## Relacionamentos

| De | Associação | Para | Multiplicidade |
|---|---|---|---|
| Profissional | possui | Especialidade | 1 → 1..* |
| Profissional | possui | Portfolio | 1 → 0..* |
| Profissional | possui | Agenda | 1 → 1 |
| Agenda | contém | SlotDisponivel | 1 → 0..* |
| Cliente | solicita | Sessao | 1 → 0..* |
| Profissional | realiza | Sessao | 1 → 0..* |
| Sessao | referencia | SlotDisponivel | 1 → 1 |
| Sessao | possui | PlanoTreino | 1 → 0..1 |
| PlanoTreino | contém | Exercicio | 1 → 1..* |
| Sessao | gera | Pagamento | 1 → 1 |
| Sessao | recebe | Avaliacao | 1 → 0..1 |
