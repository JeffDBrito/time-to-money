# ADR 001: Escolha de Stack Tecnológica

- **Status:** Aceito
- **Data:** Semana 2 do semestre

---

## Contexto

Era necessário definir as tecnologias que serão utilizadas no desenvolvimento do Time to Money. A escolha deve considerar:

- A experiência e o conhecimento técnico prévio.
- A familiaridade com as tecnologias escolhidas.
- A facilidade de integração entre frontend e backend.
- A disponibilidade de hospedagem e os custos de infraestrutura.
- A possibilidade de evolução da aplicação para suportar novas funcionalidades e integrações externas.

O Time to Money será uma aplicação web destinada a profissionais autônomos e freelancers, permitindo gerenciar clientes, registrar horas trabalhadas, integrar serviços externos e acompanhar ganhos financeiros.

---

## Decisão

A seguinte stack tecnológica será utilizada:

| Camada | Tecnologia | Versão |
|---|---|---|
| Backend | PHP + Laravel | Versão estável compatível com o ambiente |
| Frontend | Vue.js | 3.x |
| Comunicação frontend/backend | Inertia.js | - |
| Banco de dados | A definir no ADR 002 | - |
| Autenticação | Sistema de autenticação do Laravel | - |
| Containerização | Docker | - |
| Controle de versão | Git + GitHub | - |
| Hospedagem | Hostinger | - |

O Laravel será responsável pelas regras de negócio, autenticação, gerenciamento de dados e integração com serviços externos.

O Vue.js será utilizado na construção das interfaces da aplicação, enquanto o Inertia.js permitirá a comunicação entre o frontend e o backend sem a necessidade de manter uma API REST separada para o funcionamento principal do sistema.

O Docker será utilizado para padronizar e facilitar a configuração do ambiente de desenvolvimento.

---

## Alternativas consideradas

### Backend: Laravel vs. Node.js vs. Spring Boot

- **Laravel** foi escolhido por oferecer uma estrutura completa para desenvolvimento web, incluindo autenticação, ORM, migrations, validação e integração com serviços externos. Também é uma tecnologia com a qual a equipe possui familiaridade.
- **Node.js** foi considerado por permitir desenvolver aplicações utilizando JavaScript no backend, mas não apresenta uma vantagem significativa em relação ao Laravel para as necessidades do projeto.
- **Spring Boot** foi considerado como alternativa, mas exigiria a utilização de Java e uma estrutura diferente daquela com que a equipe possui maior experiência.

### Frontend: Vue.js vs. React vs. Angular

- **Vue.js** foi escolhido por sua integração com o Laravel, facilidade de aprendizado e possibilidade de desenvolver interfaces reativas com uma estrutura organizada.
- **React** foi considerado por sua popularidade e ampla utilização no mercado, mas não apresenta uma vantagem suficiente para justificar sua adoção neste projeto.
- **Angular** foi descartado por possuir uma estrutura mais complexa e exigir maior configuração para as necessidades atuais da aplicação.

### Comunicação: Inertia.js vs. API REST

- **Inertia.js** foi escolhido por permitir utilizar Laravel no backend e Vue.js no frontend de maneira integrada, reduzindo a necessidade de implementar e manter uma API separada.
- **API REST** foi considerada por oferecer maior independência entre frontend e backend, mas adicionaria complexidade ao desenvolvimento, principalmente em relação à autenticação e à comunicação entre as aplicações.

### Hospedagem: Hostinger vs. outras plataformas

- **Hostinger** foi escolhida por já estar definida como a plataforma de hospedagem do projeto, oferecendo uma infraestrutura para disponibilizar a aplicação na internet.
- Outras plataformas de hospedagem foram consideradas como alternativas, mas não serão priorizadas neste momento, pois a Hostinger atende à estratégia de implantação definida para o projeto.

---

## Consequências

**Positivas:**

- Laravel e Vue.js permitem desenvolver uma aplicação web utilizando tecnologias com as quais a equipe possui familiaridade.
- Inertia.js simplifica a comunicação entre frontend e backend, reduzindo a necessidade de manter uma API separada.
- O sistema de autenticação do Laravel reduz o trabalho necessário para implementar cadastro, login e gerenciamento de sessões.
- Docker facilita a padronização do ambiente de desenvolvimento, reduzindo problemas relacionados a diferenças de configuração entre máquinas.
- A Hostinger oferece uma plataforma definida para hospedar e disponibilizar a aplicação.
- A stack permite futuras expansões, incluindo novas integrações com serviços de controle de tempo.

**Negativas / Riscos:**

- A utilização do Inertia.js cria uma dependência maior entre o frontend e o backend, reduzindo a independência entre essas camadas.
- A equipe precisará configurar corretamente o ambiente Docker e garantir a compatibilidade com a infraestrutura de hospedagem.
- A implantação na Hostinger poderá exigir adaptações conforme os recursos e as limitações do plano contratado.
- A integração com serviços externos dependerá da disponibilidade e das limitações das APIs utilizadas.

---

## Revisão

Esta decisão será revisada apenas caso surja algum impedimento técnico que inviabilize o uso das tecnologias escolhidas, especialmente em relação à hospedagem ou à integração entre frontend e backend.

Pequenos ajustes de configuração ou atualização de versões não justificam a substituição da stack tecnológica.