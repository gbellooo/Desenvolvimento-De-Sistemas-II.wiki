# Levantamento de requisitos
### Requisitos Funcionais:

- Visualização do andamento do projeto:
O sistema deve permitir que os usuários visualizem o progresso do projeto em formato de gráfico, destacando as tarefas que estão finalizadas, em andamento, e aquelas que ainda não foram iniciadas.

- Menu de navegação:
O sistema deve incluir um menu lateral que facilite a navegação entre as diferentes abas, como Dashboard, Tarefas, Relatórios, e Configurações.

- Atribuição de tarefas:
O sistema deve permitir que o gerente de projeto atribua tarefas a membros da equipe e exiba as tarefas atribuídas a cada membro.

- Exibição das últimas atualizações:
O sistema deve exibir as últimas atualizações de tarefas, como mudanças de status, comentários e novas atribuições.

- Próximas datas de entrega:
O sistema deve fornecer uma visualização clara das próximas datas de entrega de cada tarefa.

- Perfil do usuário:
O sistema deve exibir o perfil do usuário que está logado, incluindo nome, cargo e foto.

- Quadro de tarefas:
O sistema deve permitir que os usuários visualizem as tarefas que lhes foram atribuídas em um quadro interativo, possibilitando a abertura e a edição de cada tarefa.

- Comentários em tarefas:
O sistema deve permitir que os usuários adicionem comentários e atualizações sobre o andamento das tarefas e do projeto.

- Acompanhamento do cliente:
O sistema deve permitir que o cliente visualize o andamento de seu projeto através de gráficos e atualizações recentes, além de ver quem está gerenciando o projeto.

### Requisitos Não Funcionais:

- Segurança:
Todo o sistema deve exigir autenticação do usuário por meio de senha. Para os gerentes de projeto, deve ser implementada a autenticação de dois fatores.

- Desempenho:
O sistema deve carregar gráficos e atualizações de progresso em até 5 segundos, garantindo uma experiência rápida e eficiente para os usuários.

- Usabilidade:
A interface deve ser intuitiva e responsiva, adaptada para diferentes dispositivos, e utilizar cores adequadas para usuários com daltonismo.

- Confiabilidade:
O sistema deve ser capaz de operar continuamente, mesmo em caso de falhas de conexão ou interrupções nos serviços externos, armazenando dados localmente e sincronizando-os quando a conexão for restaurada.

### Regras de Negócio:

- Atribuição de Tarefas:
Somente o gerente de projeto tem permissão para atribuir ou remover membros das tarefas.

- Visualização do Cliente:
O cliente pode visualizar apenas os projetos e tarefas aos quais está vinculado.

- Controle de Prazos:
Tarefas com prazos vencidos devem ser automaticamente destacadas para o gerente de projeto, que será notificado.

- Auditoria de Tarefas:
Toda atualização de tarefa deve ser registrada com data, hora e o nome do usuário responsável pela alteração.

# Especificação de requisitos

