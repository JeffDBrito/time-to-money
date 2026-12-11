# ADR 002: Escolha do Banco de Dados

- **Status:** Aceito
- **Data:** Semana 2 do semestre

---

## Contexto

O Time to Money precisa de um banco de dados para armazenar e organizar as informações dos usuários e suas atividades na plataforma.

O sistema terá dados relacionados a:

- Usuários e autenticação.
- Clientes e seus respectivos valores por hora.
- Tarefas associadas aos clientes.
- Registros de tempo trabalhado.
- Metas financeiras e de tempo.
- Integrações com serviços externos, como o Toggl Track.

Como essas informações possuem relacionamentos entre si, é necessário utilizar um banco de dados que ofereça suporte a relacionamentos, integridade dos dados e transações.

Além disso, a solução deve apresentar boa compatibilidade com Laravel e ser adequada à infraestrutura de hospedagem escolhida.

---

## Decisão

Adotaremos o **MySQL** como sistema gerenciador de banco de dados do Time to Money.

A escolha considera sua integração com Laravel, maturidade, disponibilidade de ferramentas e adequação ao modelo de dados da aplicação.

O banco será responsável por armazenar as informações da plataforma, mantendo os relacionamentos entre usuários, clientes, tarefas, registros de tempo, metas e integrações.

---

## Alternativas consideradas

### MySQL vs. PostgreSQL vs. SQLite

- **MySQL** foi escolhido por oferecer boa integração com Laravel, ampla utilização em aplicações web e disponibilidade em serviços de hospedagem, incluindo a infraestrutura escolhida para o projeto.
- **PostgreSQL** foi considerado por seus recursos avançados de consultas, integridade e manipulação de dados. Apesar de ser uma excelente alternativa, seus recursos adicionais não são necessários para as necessidades atuais do projeto.
- **SQLite** foi considerado por sua simplicidade e facilidade de configuração, mas não foi escolhido por ser mais adequado a aplicações menores, testes e cenários que não exigem um servidor de banco de dados dedicado.

---

## Consequências

**Positivas:**

- Integração nativa e madura com Laravel por meio do Eloquent ORM.
- Suporte a relacionamentos, chaves estrangeiras e transações.
- Ampla documentação e comunidade ativa.
- Facilidade de administração e manutenção.
- Disponibilidade em serviços de hospedagem, facilitando a implantação na Hostinger.
- Atende às necessidades atuais de armazenamento e consulta de dados do Time to Money.

**Negativas / Riscos:**

- Alguns recursos avançados de consultas e manipulação de dados disponíveis no PostgreSQL não estarão disponíveis da mesma forma no MySQL.
- O desempenho dependerá da modelagem adequada das tabelas, criação de índices e otimização das consultas.
- Será necessário implementar uma estratégia de backup para evitar a perda de informações.

---

## Revisão

Esta decisão será revisada caso o crescimento da aplicação ou novas necessidades técnicas demonstrem limitações significativas do MySQL.

A migração para outro sistema gerenciador de banco de dados deverá ser considerada apenas se houver justificativa técnica que compense os custos e esforços envolvidos.