# Backlog do Projeto: Time to Money

Este documento apresenta a organização do backlog do projeto Time to Money no GitHub Projects. Cada história de usuário representa uma Issue no repositório, contendo sua descrição, tarefas técnicas e campos personalizados.

Os campos utilizados são:

- **Status:** situação atual da Issue.
- **Épico:** agrupamento funcional da história.
- **MoSCoW:** prioridade da história.
- **Size:** estimativa relativa de tamanho.
- **Sprint:** planejamento de desenvolvimento.

---

## Visão geral do backlog

| ID | Épico | MoSCoW | Size | Sprint |
|---|---|---|---|---|
| HU001 | Autenticação e usuários | Must | M | A definir |
| HU002 | Autenticação e usuários | Must | S | A definir |
| HU003 | Autenticação e usuários | Must | S | A definir |
| HU004 | Clientes e remuneração | Must | M | A definir |
| HU005 | Clientes e remuneração | Must | S | A definir |
| HU006 | Integrações externas | Must | M | A definir |
| HU007 | Integrações externas | Must | L | A definir |
| HU008 | Integrações externas | Should | L | A definir |
| HU009 | Controle de tempo | Must | M | A definir |
| HU010 | Controle de tempo | Must | S | A definir |
| HU011 | Controle de tempo | Must | M | A definir |
| HU012 | Controle de tempo | Must | M | A definir |
| HU013 | Controle de tempo | Should | M | A definir |
| HU014 | Controle de tempo | Should | S | A definir |
| HU015 | Tarefas e favoritos | Should | M | A definir |
| HU016 | Tarefas e favoritos | Should | M | A definir |
| HU017 | Tarefas e favoritos | Should | S | A definir |
| HU018 | Tarefas e favoritos | Should | S | A definir |
| HU019 | Tarefas e favoritos | Could | M | A definir |
| HU020 | Metas e notificações | Should | M | A definir |
| HU021 | Metas e notificações | Should | M | A definir |
| HU022 | Metas e notificações | Should | M | A definir |
| HU023 | Dashboard e relatórios | Must | M | A definir |
| HU024 | Dashboard e relatórios | Must | S | A definir |
| HU025 | Dashboard e relatórios | Should | M | A definir |
| HU026 | Dashboard e relatórios | Could | M | A definir |

---

## Issues detalhados

### HU001 — Criar conta

Épico: Autenticação e usuários | MoSCoW: Must | Size: M | Sprint: A definir

> Como visitante, quero criar uma conta na plataforma, para utilizar as funcionalidades do Time to Money.

Tasks:

- [ ] Criar migration da tabela `users`.
- [ ] Implementar formulário de cadastro com nome, e-mail e senha.
- [ ] Implementar validação dos dados informados.
- [ ] Garantir que o e-mail não esteja cadastrado anteriormente.
- [ ] Utilizar o sistema de autenticação do Laravel.
- [ ] Armazenar a senha utilizando o mecanismo seguro de hash do Laravel.
- [ ] Exibir mensagens de sucesso e erro durante o cadastro.

---

### HU002 — Login

Épico: Autenticação e usuários | MoSCoW: Must | Size: S | Sprint: A definir

> Como usuário cadastrado, quero fazer login com meu e-mail e senha, para acessar minha conta no Time to Money.

Tasks:

- [ ] Implementar formulário de login.
- [ ] Integrar o formulário ao sistema de autenticação do Laravel.
- [ ] Validar as credenciais informadas.
- [ ] Redirecionar o usuário para a página principal após o login.
- [ ] Exibir mensagem de erro quando as credenciais forem inválidas.
- [ ] Restringir o acesso às páginas que exigem autenticação.

---

### HU003 — Logout

Épico: Autenticação e usuários | MoSCoW: Must | Size: S | Sprint: A definir

> Como usuário autenticado, quero fazer logout, para encerrar minha sessão com segurança.

Tasks:

- [ ] Implementar opção de logout na interface.
- [ ] Integrar a ação ao sistema de autenticação do Laravel.
- [ ] Encerrar a sessão autenticada.
- [ ] Redirecionar o usuário para a página de login.
- [ ] Garantir que páginas protegidas não possam ser acessadas após o logout.

---

### HU004 — Cadastrar cliente

Épico: Clientes e remuneração | MoSCoW: Must | Size: M | Sprint: A definir

> Como usuário autenticado, quero cadastrar clientes, para organizar meus trabalhos e associar meus registros de tempo a cada cliente.

Tasks:

- [ ] Criar migration da tabela `clients`.
- [ ] Relacionar os clientes ao usuário responsável pelo cadastro.
- [ ] Implementar formulário de cadastro de clientes.
- [ ] Validar os dados informados.
- [ ] Implementar listagem dos clientes cadastrados.
- [ ] Permitir a edição das informações de um cliente.
- [ ] Permitir a exclusão de clientes, considerando os registros relacionados.
- [ ] Garantir que cada usuário visualize apenas seus próprios clientes.

---

### HU005 — Configurar valor por hora do cliente

Épico: Clientes e remuneração | MoSCoW: Must | Size: S | Sprint: A definir

> Como usuário autenticado, quero configurar um valor por hora para cada cliente, para calcular meus ganhos de acordo com a remuneração de cada trabalho.

Tasks:

- [ ] Adicionar o campo `hourly_rate` à estrutura de clientes.
- [ ] Implementar campo para informar o valor por hora.
- [ ] Validar o valor informado.
- [ ] Permitir a alteração do valor por hora de um cliente.
- [ ] Disponibilizar o valor para os cálculos financeiros dos registros de tempo.

---

### HU006 — Configurar integração com Toggl Track

Épico: Integrações externas | MoSCoW: Must | Size: M | Sprint: A definir

> Como usuário autenticado, quero configurar minha integração com o Toggl Track, para importar meus registros de tempo para o Time to Money.

Tasks:

- [ ] Criar migration da tabela `integrations`.
- [ ] Implementar estrutura para armazenar as integrações vinculadas ao usuário.
- [ ] Implementar formulário para configurar o token de acesso do Toggl Track.
- [ ] Validar as credenciais utilizando a API do Toggl Track.
- [ ] Armazenar o token de forma segura.
- [ ] Exibir o estado da conexão na interface.
- [ ] Implementar opção para desconectar a integração.
- [ ] Garantir que as credenciais não sejam expostas no frontend.

---

### HU007 — Importar registros do Toggl Track

Épico: Integrações externas | MoSCoW: Must | Size: L | Sprint: A definir

> Como usuário autenticado, quero importar meus registros de tempo do Toggl Track, para centralizar minhas atividades no Time to Money.

Tasks:

- [ ] Implementar comunicação com a API do Toggl Track no backend.
- [ ] Consultar os registros de tempo disponíveis na integração.
- [ ] Implementar importação dos registros mais recentes por padrão.
- [ ] Mapear os dados externos para a estrutura de registros de tempo do sistema.
- [ ] Armazenar os registros importados no banco de dados.
- [ ] Identificar a origem dos registros importados.
- [ ] Evitar a importação duplicada de registros.
- [ ] Associar os registros ao usuário e à integração correspondente.
- [ ] Exibir os registros importados no histórico de atividades.
- [ ] Tratar erros de comunicação e autenticação com a API.

---

### HU008 — Sincronizar alterações dos registros externos

Épico: Integrações externas | MoSCoW: Should | Size: L | Sprint: A definir

> Como usuário autenticado, quero sincronizar alterações realizadas nos registros do Toggl Track, para manter meus dados atualizados no Time to Money.

Tasks:

- [ ] Verificar quais operações de atualização de registros são disponibilizadas pela API do Toggl Track.
- [ ] Implementar mecanismo para identificar registros externos já importados.
- [ ] Consultar alterações nos registros externos.
- [ ] Atualizar os registros locais quando houver alterações compatíveis.
- [ ] Evitar a criação de registros duplicados durante a sincronização.
- [ ] Tratar registros que tenham sido removidos ou alterados externamente, conforme o suporte da API.
- [ ] Exibir o resultado da sincronização para o usuário.

---

### HU009 — Iniciar contador de tempo

Épico: Controle de tempo | MoSCoW: Must | Size: M | Sprint: A definir

> Como usuário autenticado, quero iniciar um contador de tempo, para registrar a duração de uma atividade enquanto estou trabalhando.

Tasks:

- [ ] Implementar interface do contador de tempo.
- [ ] Permitir informar a descrição da atividade.
- [ ] Permitir selecionar o cliente associado.
- [ ] Implementar ação para iniciar o contador.
- [ ] Armazenar o horário de início do registro.
- [ ] Exibir o tempo decorrido na interface.
- [ ] Garantir que o usuário não inicie múltiplos contadores simultaneamente.
- [ ] Manter o estado do contador durante a navegação na aplicação.

---

### HU010 — Finalizar contador de tempo

Épico: Controle de tempo | MoSCoW: Must | Size: S | Sprint: A definir

> Como usuário autenticado, quero finalizar o contador de tempo, para salvar a duração da atividade realizada.

Tasks:

- [ ] Implementar ação para finalizar o contador.
- [ ] Registrar o horário de encerramento.
- [ ] Calcular a duração total da atividade.
- [ ] Salvar o registro de tempo no banco de dados.
- [ ] Associar o registro ao cliente selecionado.
- [ ] Exibir confirmação de que o registro foi salvo.
- [ ] Atualizar o resumo de horas e ganhos após a finalização.

---

### HU011 — Registrar tempo manualmente

Épico: Controle de tempo | MoSCoW: Must | Size: M | Sprint: A definir

> Como usuário autenticado, quero registrar manualmente minhas horas de trabalho, para adicionar atividades que não foram acompanhadas pelo contador.

Tasks:

- [ ] Implementar formulário de registro manual.
- [ ] Permitir informar a descrição da atividade.
- [ ] Permitir selecionar o cliente associado.
- [ ] Permitir informar horário de início e encerramento.
- [ ] Calcular a duração do registro.
- [ ] Validar os horários informados.
- [ ] Salvar o registro no banco de dados.
- [ ] Identificar a origem do registro como manual.
- [ ] Atualizar os indicadores de horas e ganhos.

---

### HU012 — Visualizar histórico de registros

Épico: Controle de tempo | MoSCoW: Must | Size: M | Sprint: A definir

> Como usuário autenticado, quero visualizar meu histórico de registros de tempo, para acompanhar as atividades realizadas.

Tasks:

- [ ] Implementar listagem dos registros de tempo do usuário.
- [ ] Exibir descrição, cliente, data e duração dos registros.
- [ ] Identificar a origem dos registros.
- [ ] Ordenar os registros por data.
- [ ] Implementar filtros por período.
- [ ] Implementar filtro por cliente.
- [ ] Garantir que o usuário visualize apenas seus próprios registros.

---

### HU013 — Editar registro de tempo

Épico: Controle de tempo | MoSCoW: Should | Size: M | Sprint: A definir

> Como usuário autenticado, quero editar meus registros de tempo, para corrigir informações cadastradas incorretamente.

Tasks:

- [ ] Implementar opção de edição na listagem de registros.
- [ ] Permitir alterar a descrição da atividade.
- [ ] Permitir alterar o cliente associado.
- [ ] Permitir alterar os horários de início e encerramento.
- [ ] Recalcular a duração após as alterações.
- [ ] Validar os dados antes de salvar.
- [ ] Garantir que apenas o proprietário possa editar o registro.
- [ ] Atualizar os valores financeiros relacionados ao registro.

---

### HU014 — Excluir registro de tempo

Épico: Controle de tempo | MoSCoW: Should | Size: S | Sprint: A definir

> Como usuário autenticado, quero excluir registros de tempo, para remover atividades que não deveriam fazer parte do meu histórico.

Tasks:

- [ ] Implementar opção de exclusão na listagem.
- [ ] Exibir confirmação antes de excluir um registro.
- [ ] Garantir que apenas o proprietário possa excluir o registro.
- [ ] Remover o registro conforme a estratégia de exclusão adotada.
- [ ] Atualizar os indicadores de horas e ganhos após a exclusão.

---

### HU015 — Cadastrar tarefa

Épico: Tarefas e favoritos | MoSCoW: Should | Size: M | Sprint: A definir

> Como usuário autenticado, quero cadastrar tarefas, para organizar atividades que realizo para meus clientes.

Tasks:

- [ ] Criar migration da tabela `tasks`.
- [ ] Relacionar as tarefas ao usuário responsável.
- [ ] Permitir associar uma tarefa a um cliente.
- [ ] Implementar formulário de cadastro.
- [ ] Permitir informar título e descrição da tarefa.
- [ ] Implementar listagem das tarefas cadastradas.
- [ ] Garantir que cada usuário visualize apenas suas próprias tarefas.

---

### HU016 — Utilizar tarefa como atividade atual

Épico: Tarefas e favoritos | MoSCoW: Should | Size: M | Sprint: A definir

> Como usuário autenticado, quero utilizar uma tarefa cadastrada como atividade atual, para iniciar o registro de tempo sem preencher novamente suas informações.

Tasks:

- [ ] Implementar opção para utilizar uma tarefa como atividade atual.
- [ ] Recuperar a descrição e o cliente associados à tarefa.
- [ ] Preencher automaticamente os dados no contador de tempo.
- [ ] Permitir iniciar o contador a partir da tarefa selecionada.
- [ ] Garantir que a utilização da tarefa não altere seus dados originais.

---

### HU017 — Concluir ou reabrir tarefa

Épico: Tarefas e favoritos | MoSCoW: Should | Size: S | Sprint: A definir

> Como usuário autenticado, quero marcar tarefas como concluídas ou reabri-las, para acompanhar o andamento das minhas atividades.

Tasks:

- [ ] Implementar campo de status da tarefa.
- [ ] Implementar opção para marcar uma tarefa como concluída.
- [ ] Implementar opção para reabrir uma tarefa concluída.
- [ ] Exibir visualmente o estado atual da tarefa.
- [ ] Atualizar o status no banco de dados.

---

### HU018 — Excluir tarefa

Épico: Tarefas e favoritos | MoSCoW: Should | Size: S | Sprint: A definir

> Como usuário autenticado, quero excluir tarefas, para remover atividades que não são mais necessárias.

Tasks:

- [ ] Implementar opção de exclusão na listagem de tarefas.
- [ ] Exibir confirmação antes de excluir uma tarefa.
- [ ] Garantir que apenas o proprietário possa excluir a tarefa.
- [ ] Considerar os registros de tempo associados antes da exclusão.
- [ ] Preservar o histórico de registros de tempo já realizados.

---

### HU019 — Gerenciar tarefas favoritas

Épico: Tarefas e favoritos | MoSCoW: Could | Size: M | Sprint: A definir

> Como usuário autenticado, quero adicionar tarefas aos meus favoritos, para iniciar rapidamente o registro de atividades recorrentes sem precisar preencher novamente suas informações.

Tasks:

- [ ] Implementar opção para adicionar uma tarefa aos favoritos.
- [ ] Implementar opção para remover uma tarefa dos favoritos.
- [ ] Criar seção para visualização das tarefas favoritas.
- [ ] Exibir informações da tarefa favorita, incluindo descrição e cliente associado.
- [ ] Implementar opção para iniciar contador diretamente a partir de uma tarefa favorita.
- [ ] Ao iniciar contador, utilizar automaticamente informações da tarefa selecionada.
- [ ] Garantir que iniciar contador por favorito não altere dados da tarefa original.
- [ ] Armazenar favoritos associados ao usuário.
- [ ] Garantir que cada utilização de uma tarefa favorita gere um novo registro de tempo independente.

---

### HU020 — Criar meta financeira

Épico: Metas e notificações | MoSCoW: Should | Size: M | Sprint: A definir

> Como usuário autenticado, quero criar metas financeiras, para acompanhar quanto desejo ganhar em determinado período.

Tasks:

- [ ] Criar estrutura para armazenar metas financeiras.
- [ ] Implementar formulário de criação de metas.
- [ ] Permitir informar o valor financeiro desejado.
- [ ] Permitir selecionar a periodicidade da meta.
- [ ] Implementar validação dos dados informados.
- [ ] Associar as metas ao usuário.
- [ ] Exibir as metas cadastradas.

---

### HU021 — Criar meta de tempo

Épico: Metas e notificações | MoSCoW: Should | Size: M | Sprint: A definir

> Como usuário autenticado, quero criar metas de tempo, para acompanhar quantas horas desejo trabalhar em determinado período.

Tasks:

- [ ] Implementar criação de metas baseadas em tempo.
- [ ] Permitir informar a quantidade de horas desejada.
- [ ] Permitir selecionar a periodicidade diária, semanal ou mensal.
- [ ] Validar os valores informados.
- [ ] Associar as metas ao usuário.
- [ ] Exibir as metas cadastradas.

---

### HU022 — Personalizar notificações de metas

Épico: Metas e notificações | MoSCoW: Should | Size: M | Sprint: A definir

> Como usuário autenticado, quero personalizar as notificações relacionadas às minhas metas, para ser informado quando atingir os resultados definidos.

Tasks:

- [ ] Criar estrutura para armazenar as preferências de notificação.
- [ ] Implementar opções para ativar ou desativar notificações.
- [ ] Permitir configurar notificações relacionadas à conclusão de metas.
- [ ] Verificar o progresso das metas.
- [ ] Identificar quando uma meta for atingida.
- [ ] Disparar a notificação conforme as preferências configuradas.

---

### HU023 — Visualizar resumo de horas e ganhos

Épico: Dashboard e relatórios | MoSCoW: Must | Size: M | Sprint: A definir

> Como usuário autenticado, quero visualizar um resumo das minhas horas trabalhadas e dos meus ganhos, para acompanhar meu desempenho financeiro.

Tasks:

- [ ] Implementar dashboard principal.
- [ ] Calcular o total de horas registradas.
- [ ] Calcular os ganhos com base nos registros de tempo e valores por hora dos clientes.
- [ ] Exibir resumo diário.
- [ ] Exibir resumo semanal.
- [ ] Exibir resumo mensal.
- [ ] Exibir resumo do mês anterior.
- [ ] Atualizar os indicadores conforme os registros disponíveis.

---

### HU024 — Visualizar conversão de tempo em dinheiro

Épico: Dashboard e relatórios | MoSCoW: Must | Size: S | Sprint: A definir

> Como usuário autenticado, quero visualizar a conversão do tempo trabalhado em dinheiro, para entender quanto estou ganhando durante minhas atividades.

Tasks:

- [ ] Implementar cálculo de ganhos com base na duração do registro.
- [ ] Utilizar o valor por hora do cliente associado.
- [ ] Exibir o valor financeiro correspondente ao tempo registrado.
- [ ] Atualizar o valor durante a execução do contador.
- [ ] Exibir o resultado após finalizar o registro.

---

### HU025 — Consultar progresso das metas

Épico: Dashboard e relatórios | MoSCoW: Should | Size: M | Sprint: A definir

> Como usuário autenticado, quero consultar o progresso das minhas metas, para acompanhar quanto falta para atingir os resultados desejados.

Tasks:

- [ ] Recuperar as metas cadastradas pelo usuário.
- [ ] Calcular o progresso das metas financeiras.
- [ ] Calcular o progresso das metas de tempo.
- [ ] Considerar a periodicidade de cada meta.
- [ ] Exibir o progresso em relação ao valor desejado.
- [ ] Atualizar os indicadores conforme novos registros de tempo forem adicionados.

---

### HU026 — Visualizar ganhos por cliente

Épico: Dashboard e relatórios | MoSCoW: Could | Size: M | Sprint: A definir

> Como usuário autenticado, quero visualizar meus ganhos separados por cliente, para identificar quanto recebo de cada um dos meus trabalhos.

Tasks:

- [ ] Implementar consulta dos registros de tempo agrupados por cliente.
- [ ] Calcular os ganhos de cada cliente.
- [ ] Permitir filtrar os resultados por período.
- [ ] Exibir o total de horas trabalhadas por cliente.
- [ ] Exibir o total financeiro recebido ou estimado por cliente.
- [ ] Apresentar os resultados de forma organizada no dashboard.

---

## Observações

- O backlog contém 26 histórias de usuário distribuídas em 7 épicos.
- A priorização utiliza o método MoSCoW: Must, Should e Could.
- Os tamanhos representam estimativas relativas de esforço e complexidade, podendo ser revisados pela equipe.
- As Sprints permanecem como "A definir", pois o planejamento das iterações ainda não foi estabelecido.
- Todas as histórias iniciam com status Backlog no GitHub Projects.
- As tarefas descritas representam atividades técnicas necessárias para implementar cada história e podem ser refinadas durante o desenvolvimento.
- A sincronização de alterações do Toggl Track depende dos recursos disponibilizados pela API externa.
- A HU019 considera que cada utilização de uma tarefa favorita gera um novo registro de tempo, preservando a tarefa original.