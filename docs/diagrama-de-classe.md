# Diagrama de Classes — Time to Money

## 1. Visão geral

O diagrama de classes representa a estrutura conceitual do sistema Time to Money, identificando suas principais classes, atributos e relacionamentos.

A modelagem considera as funcionalidades de autenticação, gerenciamento de clientes, integrações externas, controle de tempo, tarefas favoritas, metas e acompanhamento de ganhos.

## 2. Diagrama

```mermaid
classDiagram
    class User {
        +id: bigint
        +name: string
        +email: string
        +password: string
        +created_at: datetime
        +register()
        +login()
        +logout()
    }

    class Client {
        +id: bigint
        +user_id: bigint
        +name: string
        +hourly_rate: decimal
        +created_at: datetime
        +updateHourlyRate()
    }

    class Integration {
        +id: bigint
        +user_id: bigint
        +provider: string
        +access_token: text
        +refresh_token: text
        +created_at: datetime
        +connect()
        +disconnect()
        +synchronize()
    }

    class Task {
        +id: bigint
        +user_id: bigint
        +client_id: bigint
        +title: string
        +description: text
        +is_favorite: boolean
        +is_completed: boolean
        +created_at: datetime
        +addToFavorites()
        +removeFromFavorites()
        +complete()
        +reopen()
    }

    class TimeEntry {
        +id: bigint
        +user_id: bigint
        +client_id: bigint
        +task_id: bigint
        +integration_id: bigint
        +description: string
        +start_time: datetime
        +end_time: datetime
        +duration: integer
        +source: string
        +created_at: datetime
        +startTimer()
        +stopTimer()
        +calculateEarnings()
    }

    class Goal {
        +id: bigint
        +user_id: bigint
        +type: string
        +target_value: decimal
        +period: string
        +created_at: datetime
        +checkProgress()
    }

    class NotificationPreference {
        +id: bigint
        +user_id: bigint
        +goal_id: bigint
        +enabled: boolean
        +notify_on_completion: boolean
        +updatePreferences()
    }

    User "1" --> "0..*" Client : manages
    User "1" --> "0..*" Integration : configures
    User "1" --> "0..*" Task : creates
    User "1" --> "0..*" TimeEntry : registers
    User "1" --> "0..*" Goal : defines
    User "1" --> "0..*" NotificationPreference : configures

    Client "1" --> "0..*" Task : groups
    Client "1" --> "0..*" TimeEntry : associated with

    Task "0..1" --> "0..*" TimeEntry : used in

    Integration "0..1" --> "0..*" TimeEntry : imports

    Goal "1" --> "0..1" NotificationPreference : has
```

## 3. Descrição das classes

| Classe | Responsabilidade |
|---|---|
| User | Representa o usuário da plataforma e centraliza seus dados e funcionalidades. |
| Client | Armazena os clientes cadastrados pelo usuário e seus respectivos valores por hora. |
| Integration | Armazena as configurações das integrações com serviços externos, como Toggl Track. |
| Task | Representa as tarefas cadastradas pelo usuário, incluindo tarefas favoritas e recorrentes. |
| TimeEntry | Armazena os registros de tempo, sejam eles manuais, iniciados pelo contador ou importados de integrações externas. |
| Goal | Representa as metas financeiras ou de tempo definidas pelo usuário. |
| NotificationPreference | Armazena as preferências de notificação relacionadas às metas. |

## 4. Regras e relacionamentos

- Cada usuário possui seus próprios clientes, integrações, tarefas, registros de tempo e metas.
- Cada cliente pode estar associado a várias tarefas e registros de tempo.
- Uma tarefa pode ser utilizada em vários registros de tempo, permitindo reutilizar tarefas favoritas sem modificar seus dados originais.
- Um registro de tempo pode estar associado a uma tarefa e a um cliente.
- Uma integração pode importar vários registros de tempo.
- Cada meta pertence a um usuário e pode possuir uma configuração de notificação.
- Os ganhos são calculados utilizando a duração do registro de tempo e o valor por hora do cliente associado.

## 5. Observações

- Os atributos e métodos apresentados representam uma modelagem conceitual inicial e poderão ser ajustados durante a implementação.
- Os tokens de integração deverão ser armazenados de forma segura, evitando exposição de credenciais.
- A classe `TimeEntry` utiliza o atributo `source` para identificar a origem do registro, como manual, contador ou integração externa.
- A duração dos registros deverá ser armazenada de maneira que permita calcular os ganhos com base no valor por hora do cliente.
- A estrutura permite adicionar novas integrações sem precisar alterar a estrutura principal dos registros de tempo.