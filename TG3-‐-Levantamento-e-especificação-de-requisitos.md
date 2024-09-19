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

[Formalização de requisitos.docx](https://github.com/user-attachments/files/17063801/Formalizacao.de.requisitos.docx)

[exemplo_especificacao_complementar.docx](https://github.com/user-attachments/files/17063775/exemplo_especificacao_complementar.docx)

## Requisitos Funcionais:

### Caso de Uso: Visualizar Andamento do Projeto
Descrição: O sistema deve permitir ao usuário visualizar o andamento do projeto em formato de gráfico.

Ator: Usuário autenticado.

Fluxo principal:
- O usuário faz login no sistema.
- O sistema carrega e exibe o gráfico de andamento do projeto.
- O gráfico mostra tarefas concluídas, em andamento e não iniciadas.

### Caso de Uso: Atribuir Tarefas
Descrição: O gerente de projeto pode atribuir tarefas aos membros da equipe.

Ator: Gerente de projeto.

Fluxo principal:
- O gerente acessa o quadro de tarefas.
- O gerente seleciona uma tarefa e escolhe os membros da equipe para atribuir.
- A tarefa é atualizada com o novo responsável.

### Caso de Uso: Comentários em Tarefas
Descrição: O usuário pode adicionar comentários e mensagens sobre o andamento de uma tarefa específica.

Ator: Usuário autenticado.

Fluxo principal:
- O usuário abre uma tarefa atribuída a ele.
- O usuário adiciona um comentário sobre o progresso ou uma atualização da tarefa.
- O sistema armazena o comentário e o exibe aos outros membros da equipe envolvidos.

### Caso de Uso: Visualização pelo Cliente
Descrição: O cliente pode visualizar o andamento de seu projeto.

Ator: Cliente.

Fluxo principal:
- O cliente faz login no sistema.
- O cliente seleciona o projeto desejado.
- O sistema exibe um gráfico do progresso do projeto e as atualizações recentes.

## Requisitos Não Funcionais:
### Segurança
O sistema deve exigir autenticação por senha para todos os usuários.
Usuários com perfil de gerente devem utilizar autenticação de dois fatores.
As senhas dos usuários devem ser alteradas mensalmente.

### Usabilidade
A interface deve ser compatível com diferentes dispositivos (desktop, tablet, celular).
O design deve ser intuitivo e permitir navegação fácil e rápida entre as funcionalidades.
As cores e contrastes devem ser otimizados para evitar dificuldades de leitura para usuários com daltonismo.

### Desempenho
O sistema deve carregar gráficos e atualizações de tarefas em até 5 segundos.
O tempo de resposta ao salvar atualizações de tarefas deve ser inferior a 2 segundos.

### Confiabilidade
O sistema deve operar de forma contínua, com tolerância a falhas de conexão.
Em caso de falhas, os dados devem ser armazenados localmente e sincronizados quando a conexão for restabelecida.

## Regras de Negócio:
### Atribuição de Tarefas:
Somente o gerente de projeto pode atribuir ou modificar a atribuição de tarefas.

### Visualização do Cliente:
O cliente tem acesso apenas às informações do seu próprio projeto e tarefas.

### Controle de Prazos:
Tarefas com prazos ultrapassados devem ser automaticamente sinalizadas para o gerente de projeto e os responsáveis devem ser notificados.

### Registro de Atualizações:
Toda alteração em uma tarefa deve ser registrada com data, hora e o nome do responsável pela alteração, para fins de auditoria.
