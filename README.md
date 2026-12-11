# Time to Money

**Seu tempo de trabalho, seus projetos e seus ganhos em um só lugar.**

## Sobre o projeto

O **Time to Money** é uma plataforma destinada a profissionais autônomos e prestadores de serviços (PJ), com o objetivo de centralizar o gerenciamento de projetos, registros de horas trabalhadas e acompanhamento de ganhos financeiros.

O projeto surgiu a partir de uma aplicação mobile já existente, inicialmente desenvolvida com integração ao Toggl Track. A proposta atual consiste em expandir essa solução para um ambiente web, proporcionando uma experiência otimizada para computadores e preparando sua arquitetura para suportar diferentes plataformas de controle de tempo.

Através da centralização dos registros de trabalho, o Time to Money busca permitir que profissionais que atuam em múltiplos projetos e clientes tenham uma visão consolidada de suas atividades e remunerações.

O principal objetivo é proporcionar transparência na relação entre o tempo dedicado ao trabalho e os ganhos financeiros obtidos.

Protótipo: [Time to Money — Figma](https://www.figma.com/proto/lxxcOvCexbAikB1CXvouaU/Time-To-Money?node-id=4-2&p=f&t=r63E5psAtCWkNqX6-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=4%3A2)

## Objetivos

- Centralizar registros de tempo provenientes de diferentes plataformas.
- Permitir o gerenciamento de múltiplos projetos e clientes.
- Facilitar o acompanhamento das horas trabalhadas.
- Relacionar o tempo registrado aos valores de remuneração.
- Proporcionar uma visão consolidada dos ganhos financeiros.
- Expandir a compatibilidade com diferentes ferramentas de controle de tempo.

## Tecnologias previstas

| Tecnologia | Finalidade |
|---|---|
| PHP / Laravel | Backend e desenvolvimento de APIs |
| Vue.js | Interface da aplicação web |
| MySQL ou PostgreSQL | Banco de dados |
| Docker | Containerização do ambiente |
| Git / GitHub | Versionamento e colaboração |
| Hostinger | Possível infraestrutura de hospedagem |

As decisões tecnológicas definitivas serão documentadas por meio de Architecture Decision Records (ADRs).

---

## Índice de artefatos

### Fase 1: Descoberta

| Artefato | Arquivo |
|---|---|
| Documento de Visão | [docs/visao.md](docs/visao.md) |
| Personas | [docs/personas.md](docs/personas.md) |
| Entrevistas | [docs/entrevistas.md](docs/entrevistas.md) |

### Fase 2: Definição

| Artefato | Arquivo |
|---|---|
| Histórias de Usuário | [docs/historias.md](docs/historias.md) |
| Story Map | [docs/story-map.md](docs/story-map.md) |
| Validação do Protótipo | [docs/validacao-prototipo.md](docs/validacao-prototipo.md) |

### Fase 3: Decisão Técnica

| Artefato | Arquivo |
|---|---|
| ADR 001: Escolha da Stack | [docs/adr/001-escolha-de-stack.md](docs/adr/001-escolha-de-stack.md) |
| ADR 002: Escolha do Banco de Dados | [docs/adr/002-banco-de-dados.md](docs/adr/002-banco-de-dados.md) |

### Fase 4: Backlog Final

| Artefato | Arquivo / Link |
|---|---|
| Definition of Ready | [docs/definition-of-ready.md](docs/definition-of-ready.md) |
| Definition of Done | [docs/definition-of-done.md](docs/definition-of-done.md) |
| Backlog de referência | [docs/backlog-exemplo.md](docs/backlog-exemplo.md) |
| GitHub Projects | [Acessar quadro](https://github.com/users/JeffDBrito/projects/2) |
| Protótipo | [Acessar protótipo](https://www.figma.com/proto/lxxcOvCexbAikB1CXvouaU/Time-To-Money?node-id=4-2&p=f&t=r63E5psAtCWkNqX6-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=4%3A2)

---

## Estrutura do repositório

```text
docs/
├── visao.md
├── personas.md
├── entrevistas.md
├── historias.md
├── story-map.md
├── validacao-prototipo.md
├── definition-of-ready.md
├── definition-of-done.md
├── backlog-exemplo.md
└── adr/
    ├── 001-escolha-de-stack.md
    └── 002-banco-de-dados.md

src/                 # Código-fonte da aplicação
README.md
.gitignore
```

---

## GitHub Projects

O planejamento e acompanhamento das atividades do projeto são realizados através do GitHub Projects.

O quadro utiliza uma organização baseada em backlog e Kanban, permitindo acompanhar as atividades, prioridades, estimativas e evolução do desenvolvimento.

**Quadro do projeto:** [Acessar GitHub Projects](https://github.com/users/JeffDBrito/projects/2)

---

## Integrações

A primeira integração da plataforma é com o **Toggl Track**, já utilizado na versão mobile existente.

A arquitetura proposta busca permitir a incorporação de outras ferramentas de controle de tempo, possibilitando a centralização de informações provenientes de diferentes serviços.

Documentação da API: [https://developers.track.toggl.com/](https://developers.track.toggl.com/)

---

## Equipe

| Integrante |
| --- |
| Jefferson Danilo da Silva Brito |

---

## Disciplina

Projeto 1 — Análise e Desenvolvimento de Sistemas (ADS).

Instituto Federal da Paraíba — Campus Monteiro.
