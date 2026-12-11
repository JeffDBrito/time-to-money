# Diagrama de Arquitetura — Time to Money

## Visão geral

O Time to Money será desenvolvido como uma aplicação web utilizando Laravel no backend, Vue.js no frontend e Inertia.js para comunicação entre essas camadas.

O MySQL será responsável pelo armazenamento dos dados, enquanto o Laravel realizará a comunicação com serviços externos, inicialmente o Toggl Track.

## Diagrama de componentes

```mermaid
flowchart TB
    USER["Usuário"]

    subgraph CLIENT["Cliente"]
        BROWSER["Navegador Web"]
    end

    subgraph HOST["Hospedagem — Hostinger"]
        subgraph APP["Aplicação Time to Money"]
            LARAVEL["Laravel<br/>Backend e regras de negócio"]
            INERTIA["Inertia.js<br/>Comunicação"]
            VUE["Vue.js<br/>Interface do usuário"]
        end

        DB[("MySQL<br/>Banco de dados")]
    end

    subgraph EXTERNAL["Serviços externos"]
        TOGGL["Toggl Track API"]
    end

    DOCKER["Docker<br/>Ambiente de desenvolvimento"]

    USER --> BROWSER
    BROWSER <-->|"Requisições HTTP"| LARAVEL

    LARAVEL <--> INERTIA
    INERTIA <--> VUE

    LARAVEL <-->|"Consultas e persistência"| DB
    LARAVEL <-->|"Requisições HTTPS / API"| TOGGL

    DOCKER -.->|"Padronização do ambiente"| APP

    VUE -->|"Interface apresentada"| BROWSER

    style USER fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style BROWSER fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style LARAVEL fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style INERTIA fill:#fef3c7,stroke:#d97706,color:#92400e
    style VUE fill:#dcfce7,stroke:#16a34a,color:#166534
    style DB fill:#e0e7ff,stroke:#4f46e5,color:#312e81
    style TOGGL fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    style DOCKER fill:#cffafe,stroke:#0891b2,color:#155e75
```

## Descrição dos componentes

| Componente | Responsabilidade |
|---|---|
| Usuário | Utiliza as funcionalidades da plataforma. |
| Navegador Web | Exibe a interface e permite a interação com a aplicação. |
| Laravel | Gerencia as regras de negócio, autenticação, validações e integrações externas. |
| Inertia.js | Integra o backend Laravel com as páginas desenvolvidas em Vue.js. |
| Vue.js | Responsável pela construção das interfaces e interações do usuário. |
| MySQL | Armazena usuários, clientes, tarefas, registros de tempo, metas e integrações. |
| Toggl Track API | Fornece os registros de tempo externos que poderão ser importados e sincronizados. |
| Docker | Padroniza e facilita a configuração do ambiente de desenvolvimento. |
| Hostinger | Plataforma escolhida para hospedagem da aplicação. |

## Fluxo de funcionamento

1. O usuário acessa o Time to Money pelo navegador.
2. O navegador envia requisições ao backend Laravel.
3. O Laravel processa as requisições e utiliza o Inertia.js para disponibilizar as páginas desenvolvidas em Vue.js.
4. Quando necessário, o Laravel consulta ou atualiza informações no banco de dados MySQL.
5. Para operações de integração, o Laravel realiza requisições à API do Toggl Track.
6. Os dados recebidos podem ser armazenados no MySQL e apresentados ao usuário por meio da interface.

## Observações

- A comunicação com o Toggl Track será realizada pelo backend, evitando expor tokens de integração no navegador.
- O MySQL será utilizado como banco de dados principal da aplicação.
- O Docker será utilizado para padronizar o ambiente de desenvolvimento. Sua utilização no ambiente de produção dependerá dos recursos disponíveis no plano de hospedagem contratado.
- A arquitetura poderá ser ampliada futuramente para suportar novas integrações externas.