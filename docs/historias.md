# Histórias de Usuário: Time to Money

As histórias de usuário estão organizadas por épico. Cada história apresenta os critérios de aceitação que definem o comportamento esperado da funcionalidade e quando ela poderá ser considerada concluída.

---

## Autenticação e usuários

### HU001: Criar conta

Como visitante,  
quero criar uma conta no Time to Money,  
para utilizar a plataforma e gerenciar meus registros de tempo.

Critérios de aceitação:

- O usuário deve informar os dados necessários para criar sua conta.
- O sistema deve validar os dados informados.
- O sistema não deve permitir o cadastro de uma conta com um e-mail já utilizado.
- Após o cadastro, o usuário poderá acessar sua conta.

### HU002: Login

Como usuário cadastrado,  
quero fazer login no Time to Money,  
para acessar meus registros e configurações.

Critérios de aceitação:

- O usuário deve informar suas credenciais de acesso.
- O sistema deve validar as credenciais informadas.
- Em caso de informações incorretas, o sistema deve exibir uma mensagem de erro.
- Após o login bem-sucedido, o usuário deve ser direcionado à área principal da aplicação.

### HU003: Logout

Como usuário autenticado,  
quero fazer logout,  
para encerrar minha sessão com segurança.

Critérios de aceitação:

- Deve existir uma opção de logout acessível ao usuário autenticado.
- Ao realizar o logout, a sessão deverá ser encerrada.
- Após o logout, o usuário deverá ser direcionado à tela de login.

---

## Clientes e remuneração

### HU004: Cadastrar cliente

Como usuário autenticado,  
quero cadastrar clientes,  
para organizar meus registros de tempo de acordo com cada cliente.

Critérios de aceitação:

- O usuário poderá informar os dados necessários para cadastrar um cliente.
- O cliente cadastrado deverá ficar associado à conta do usuário.
- O sistema deverá permitir visualizar os clientes cadastrados.
- Um usuário não poderá visualizar ou gerenciar os clientes de outro usuário.

### HU005: Configurar valor por hora do cliente

Como usuário autenticado,  
quero definir um valor por hora para cada cliente,  
para calcular meus ganhos de acordo com a remuneração específica de cada trabalho.

Critérios de aceitação:

- O usuário poderá definir um valor por hora para cada cliente.
- Cada cliente poderá possuir um valor por hora diferente.
- O valor configurado deverá ser utilizado nos cálculos financeiros dos registros associados ao cliente.
- O usuário poderá atualizar o valor por hora de um cliente.

---

## Integrações externas

### HU006: Configurar integração com Toggl Track

Como usuário autenticado,  
quero conectar minha conta do Toggl Track ao Time to Money,  
para utilizar meus registros de tempo da plataforma externa.

Critérios de aceitação:

- O usuário poderá informar seu token de acesso do Toggl Track.
- O sistema deverá validar a autenticação utilizando o token informado.
- O sistema deverá apresentar uma indicação quando a integração estiver configurada corretamente.
- O usuário poderá atualizar ou remover a configuração da integração.

### HU007: Importar registros do Toggl Track

Como usuário com a integração do Toggl Track configurada,  
quero importar meus registros de tempo mais recentes,  
para consultar minhas atividades no Time to Money.

Critérios de aceitação:

- Ao acessar a seção de registros de tempo, o sistema deverá buscar os registros mais recentes disponíveis no Toggl Track.
- Os registros recebidos deverão ser armazenados no banco de dados do Time to Money.
- O sistema deverá identificar a origem dos registros importados.
- Registros já importados não deverão ser duplicados durante novas sincronizações.
- Caso a integração apresente algum erro, o sistema deverá informar que não foi possível realizar a sincronização.

### HU008: Sincronizar alterações dos registros externos

Como usuário que possui registros importados de uma plataforma externa,  
quero que as alterações realizadas no Time to Money sejam refletidas na plataforma de origem,  
para manter meus registros consistentes entre os serviços.

Critérios de aceitação:

- O sistema deverá identificar a plataforma de origem do registro.
- Quando a API oferecer suporte, alterações realizadas no Time to Money deverão ser enviadas à plataforma de origem.
- O sistema deverá atualizar os dados locais após a confirmação da operação externa.
- Caso a plataforma não ofereça suporte à operação, o sistema deverá informar essa limitação.
- Em caso de falha na sincronização, o sistema deverá informar que a alteração não foi concluída na plataforma externa.

---

## Controle de tempo

### HU009: Iniciar contador de tempo

Como usuário autenticado,  
quero iniciar um contador de tempo,  
para registrar a duração de uma atividade enquanto trabalho.

Critérios de aceitação:

- O usuário poderá iniciar um novo registro de tempo.
- O contador deverá exibir o tempo decorrido desde seu início.
- O usuário poderá associar o registro a um cliente.
- O usuário poderá informar uma descrição ou tarefa para o registro.
- O sistema deverá manter o controle do tempo mesmo quando o usuário navegar entre outras seções da aplicação.

### HU010: Finalizar contador de tempo

Como usuário com um contador em execução,  
quero finalizar o registro de tempo,  
para salvar a duração da atividade realizada.

Critérios de aceitação:

- O usuário poderá finalizar o contador em execução.
- O sistema deverá calcular a duração total do registro.
- O registro deverá ser armazenado no banco de dados do Time to Money.
- O registro deverá aparecer no histórico de atividades.
- Quando houver integração configurada e suporte da plataforma, o registro também deverá ser sincronizado com o serviço externo.

### HU011: Registrar tempo manualmente

Como usuário autenticado,  
quero cadastrar um registro de tempo manualmente,  
para adicionar atividades que não foram acompanhadas por um contador.

Critérios de aceitação:

- O usuário poderá informar manualmente os dados do registro.
- Deverá ser possível informar a data, o horário de início e o horário de término.
- O usuário poderá associar o registro a um cliente.
- O sistema deverá calcular a duração com base nos horários informados.
- O registro deverá ser armazenado no banco de dados do Time to Money.
- O registro deverá aparecer no histórico de atividades.

### HU012: Visualizar histórico de registros

Como usuário autenticado,  
quero visualizar meu histórico de registros de tempo,  
para acompanhar as atividades realizadas.

Critérios de aceitação:

- O sistema deverá apresentar os registros de tempo do usuário.
- Os registros deverão apresentar suas informações principais, incluindo data, duração, descrição e cliente, quando disponíveis.
- O sistema deverá permitir identificar se o registro foi criado manualmente ou importado de uma plataforma externa.
- Os registros deverão ser apresentados em ordem cronológica, dos mais recentes para os mais antigos.
- O usuário deverá visualizar somente seus próprios registros.

### HU013: Editar registro de tempo

Como usuário autenticado,  
quero editar um registro de tempo,  
para corrigir informações ou ajustar a duração de uma atividade.

Critérios de aceitação:

- O usuário poderá editar as informações de um registro próprio.
- O sistema deverá salvar as alterações e atualizar as informações exibidas no histórico.
- Para registros importados, a alteração deverá ser sincronizada com a plataforma de origem quando a API oferecer suporte.
- Caso a sincronização externa não seja possível, o sistema deverá informar a situação ao usuário.

### HU014: Excluir registro de tempo

Como usuário autenticado,  
quero excluir um registro de tempo,  
para remover atividades que não deveriam permanecer no meu histórico.

Critérios de aceitação:

- O usuário poderá excluir seus próprios registros.
- O sistema deverá solicitar confirmação antes da exclusão.
- Após a confirmação, o registro deverá ser removido do histórico do Time to Money.
- Para registros importados, a exclusão deverá ser sincronizada com a plataforma de origem quando a API oferecer suporte.
- Caso a plataforma não permita a exclusão, o sistema deverá informar essa limitação.

---

## Tarefas e favoritos

### HU015: Cadastrar tarefa

Como usuário autenticado,  
quero cadastrar tarefas,  
para organizar as atividades que preciso realizar.

Critérios de aceitação:

- O usuário poderá cadastrar uma tarefa informando sua descrição.
- As tarefas cadastradas deverão ficar associadas à conta do usuário.
- O sistema deverá apresentar as tarefas cadastradas em uma lista.
- O usuário deverá visualizar somente suas próprias tarefas.

### HU016: Utilizar tarefa como atividade atual

Como usuário autenticado,  
quero selecionar uma tarefa cadastrada para utilizá-la como atividade atual,  
para iniciar o contador sem precisar preencher novamente sua descrição.

Critérios de aceitação:

- O usuário poderá selecionar uma tarefa existente.
- A descrição da tarefa selecionada deverá ser utilizada no registro atual.
- O usuário poderá iniciar o contador a partir da tarefa selecionada.
- A seleção da tarefa não deverá excluir ou alterar sua descrição original.

### HU017: Concluir ou reabrir tarefa

Como usuário autenticado,  
quero marcar uma tarefa como concluída ou não concluída,  
para acompanhar o andamento das minhas atividades.

Critérios de aceitação:

- O usuário poderá marcar uma tarefa como concluída.
- O usuário poderá alterar uma tarefa concluída para não concluída.
- O sistema deverá apresentar visualmente o estado atual da tarefa.
- A alteração deverá ser armazenada e permanecer após o usuário sair da aplicação.

### HU018: Excluir tarefa

Como usuário autenticado,  
quero excluir uma tarefa,  
para remover atividades que não preciso mais acompanhar.

Critérios de aceitação:

- O usuário poderá excluir suas próprias tarefas.
- O sistema deverá solicitar confirmação antes da exclusão.
- Após a confirmação, a tarefa deverá ser removida da lista.

### HU019: Gerenciar favoritos

Como usuário autenticado,  
quero adicionar e remover itens da minha lista de favoritos,  
para facilitar o acesso às informações que utilizo com frequência.

Critérios de aceitação:

- O usuário poderá adicionar itens disponíveis na aplicação à sua lista de favoritos.
- O usuário poderá remover itens da lista de favoritos.
- O sistema deverá apresentar uma seção dedicada aos favoritos.
- Os favoritos deverão ficar associados à conta do usuário.

---

## Metas e notificações

### HU020: Criar meta financeira

Como usuário autenticado,  
quero criar uma meta financeira,  
para acompanhar um valor que desejo alcançar com meu trabalho.

Critérios de aceitação:

- O usuário poderá informar o valor financeiro desejado.
- O usuário deverá definir a periodicidade da meta.
- O sistema deverá permitir metas diárias, semanais e mensais.
- O sistema deverá acompanhar o progresso da meta com base nos ganhos registrados.
- O sistema deverá indicar quando a meta for atingida.

### HU021: Criar meta de tempo

Como usuário autenticado,  
quero criar uma meta de horas trabalhadas,  
para acompanhar o tempo que desejo dedicar ao trabalho.

Critérios de aceitação:

- O usuário poderá informar a quantidade de horas desejada.
- O usuário deverá definir a periodicidade da meta.
- O sistema deverá permitir metas diárias, semanais e mensais.
- O sistema deverá acompanhar o progresso com base nos registros de tempo.
- O sistema deverá indicar quando a meta for atingida.

### HU022: Personalizar notificações de metas

Como usuário autenticado,  
quero personalizar as notificações relacionadas às minhas metas,  
para receber avisos de acordo com minhas preferências quando atingir um objetivo.

Critérios de aceitação:

- O usuário poderá acessar as configurações de notificações das metas.
- O sistema deverá permitir personalizar as notificações relacionadas ao alcance das metas.
- As preferências configuradas deverão ser armazenadas.
- O sistema deverá respeitar as preferências do usuário ao emitir notificações.

---

## Dashboard e relatórios

### HU023: Visualizar resumo de horas e ganhos

Como usuário autenticado,  
quero visualizar um resumo das minhas horas trabalhadas e dos ganhos correspondentes,  
para acompanhar minha produtividade e meus resultados financeiros.

Critérios de aceitação:

- O dashboard deverá apresentar o total de horas trabalhadas no dia atual.
- O dashboard deverá apresentar o total de horas trabalhadas na semana atual.
- O dashboard deverá apresentar o total de horas trabalhadas no mês atual.
- O dashboard deverá apresentar o total de horas trabalhadas no mês anterior.
- Cada período deverá apresentar o valor financeiro correspondente às horas registradas.
- Os valores deverão considerar a remuneração configurada para os respectivos clientes.

### HU024: Visualizar conversão de tempo em dinheiro

Como usuário autenticado,  
quero visualizar a conversão do tempo registrado em dinheiro,  
para acompanhar o valor financeiro correspondente ao meu trabalho.

Critérios de aceitação:

- O sistema deverá apresentar o valor financeiro correspondente ao tempo trabalhado.
- O cálculo deverá considerar o valor por hora do cliente associado ao registro.
- O valor deverá ser atualizado conforme o contador de tempo estiver em execução.
- Caso não exista um valor por hora configurado para o cliente, o sistema não deverá apresentar um cálculo financeiro incorreto.

### HU025: Consultar progresso das metas

Como usuário autenticado,  
quero consultar o progresso das minhas metas,  
para acompanhar quanto falta para alcançar meus objetivos de tempo e dinheiro.

Critérios de aceitação:

- O sistema deverá apresentar as metas cadastradas pelo usuário.
- Cada meta deverá apresentar seu valor desejado e seu progresso atual.
- O progresso deverá considerar a periodicidade configurada.
- O sistema deverá indicar visualmente quando uma meta for atingida.

### HU026: Visualizar ganhos por cliente

Como usuário autenticado,  
quero visualizar os ganhos correspondentes a cada cliente,  
para acompanhar quanto meu trabalho representa financeiramente em cada relação profissional.

Critérios de aceitação:

- O sistema deverá permitir consultar os registros associados a cada cliente.
- O sistema deverá apresentar o total de horas trabalhadas para o cliente.
- O sistema deverá apresentar o valor financeiro correspondente.
- O cálculo deverá considerar o valor por hora configurado para o cliente.