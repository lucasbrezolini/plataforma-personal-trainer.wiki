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

Camila tem 31 anos, trabalha em período integral e quer retomar a prática de exercícios após um longo período sedentário. Ela não tem indicações de confiança e sente dificuldade em encontrar um profissional qualificado. Suas dores são:

- Não sabe por onde começar a buscar um profissional confiável.
- Tem receio de contratar alguém sem verificar qualificações ou experiência.
- Perde tempo trocando mensagens para alinhar horários e valores antes de confirmar qualquer coisa.
- Já marcou sessões que foram canceladas de última hora sem aviso formal.

---

### Ricardo — Personal trainer autônomo

Ricardo tem 28 anos e atua como personal trainer há quatro anos. Ele depende quase exclusivamente de indicações para conseguir novos alunos e sente que sua presença digital é insuficiente. Suas dores são:

- Dificuldade em atrair clientes fora de sua rede de contatos próxima.
- Gerencia sua agenda de forma manual, o que gera conflitos de horário com frequência.
- Não possui histórico organizado das sessões realizadas nem dos pagamentos recebidos.
- Não tem uma forma estruturada de coletar avaliações que aumentem sua credibilidade.

---

### Fernanda — Paciente em busca de fisioterapia

Fernanda tem 45 anos e precisa de fisioterapia para recuperação pós-cirúrgica. Ela não tem referências de profissionais na sua região e sente insegurança ao tentar contratar alguém por redes sociais. Suas dores são:

- Não consegue comparar profissionais de forma objetiva (preço, especialidade, avaliações).
- Tem dificuldade em encontrar horários compatíveis com sua rotina sem recorrer a longas trocas de mensagens.
- Não há registro formal das sessões realizadas para acompanhar sua evolução.
- Sente falta de transparência sobre os valores cobrados antes de iniciar o tratamento.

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

1. O profissional cria um perfil na plataforma.

2. O profissional informa:
- especialidade
- experiência
- valor da sessão
- disponibilidade de horários

3. O cliente cria uma conta na plataforma.

4. O cliente busca profissionais utilizando filtros como:
- localização
- especialidade
- avaliações

5. O cliente seleciona um profissional e solicita o agendamento de uma sessão.

6. O profissional recebe a solicitação e confirma o horário.

7. O sistema registra a sessão agendada.

8. Após a realização da sessão, o cliente pode avaliar o profissional.

Esse modelo permite maior organização, transparência e confiança na contratação dos serviços.

<img width="792" height="1164" alt="diagramas-projeto drawio" src="https://github.com/user-attachments/assets/61acf3ca-052f-426d-ad6a-0bdcb65c2ef7" />

---

# 2.2 Diagrama de Classes de Domínio

## Classe Usuário

Representa qualquer pessoa cadastrada no sistema.

Atributos:

- id
- nome
- email
- senha
- telefone
- localização

---

## Classe Cliente

Especialização da classe Usuário que contrata serviços.

Atributos:

- historicoSessões

---

## Classe Profissional

Especialização da classe Usuário que oferece serviços.

Atributos:

- especialidade
- valorSessao
- descricaoProfissional

---

## Classe Sessão

Representa uma aula ou atendimento agendado.

Atributos:

- idSessao
- data
- horario
- status
- valor

---

## Classe Pagamento

Representa a transação financeira do serviço.

Atributos:

- idPagamento
- valor
- metodoPagamento
- statusPagamento

---

## Classe Avaliação

Representa o feedback do cliente após a sessão.

Atributos:

- nota
- comentario
- dataAvaliacao

---

## Relacionamentos

Cliente solicita Sessão

Profissional realiza Sessão

Sessão gera Pagamento

Sessão recebe Avaliação

<img width="781" height="564" alt="diagrama de classes drawio" src="https://github.com/user-attachments/assets/5745f138-10b1-421c-a392-6afa7dd66b09" />
