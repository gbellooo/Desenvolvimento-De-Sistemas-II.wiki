TG2

### Modelo de Domínio:
![Captura de Tela 2024-09-12 às 19 04 40](https://github.com/user-attachments/assets/945aeda9-cc45-445f-9db9-96c2bff8b160)

Alguns padrões de análise foram aplicados, como a herança entre Usuário, Gerente de Projeto e Membro da Equipe, onde o gerente gerencia projetos e os membros executam tarefas. Também foram definidos relacionamentos com multiplicidade, como no caso de um Projeto que pode conter várias Tarefas e gerar múltiplos Relatórios.

Com base nos casos de uso, foi modelada a distribuição de tarefas pelo gerente e a visualização do progresso por parte do cliente. Modificações foram feitas para incluir atributos como status das tarefas e data de geração de relatórios, além de uma classe específica para representar o Progresso do Projeto, permitindo que o cliente acompanhe o andamento do trabalho.

A modelagem da classe Usuário e suas subclasses foi pensada para facilitar a implementação. A classe Usuário foi definida com atributos comuns a todos os tipos de usuário, como nome, e-mail e cargo. Isso evita duplicação de código, já que tanto o Gerente de Projeto quanto o Membro da Equipe herdam esses atributos diretamente.

No geral, a modelagem busca refletir as principais funções do sistema, como gerenciamento, atribuição e monitoramento de tarefas, de forma organizada e eficiente.


***

### Prototipação:
https://www.figma.com/design/Kos3T12hazMovQcxZHOiiA/Untitled?node-id=0-1&t=m1l1bitzsqGSt3Dl-1

![Captura de Tela 2024-09-12 às 20 23 36](https://github.com/user-attachments/assets/d2c60722-fcf0-46f4-974d-264e7a3b25d9)

1- O usuário terá acesso a uma visão detalhada do andamento do projeto por meio de gráficos, que mostrarão o que está prestes a ser finalizado e o que ainda não foi iniciado. Isso facilita o acompanhamento do progresso de forma visual e clara.

2- Um menu lateral estará disponível para facilitar o acesso rápido a diferentes abas do sistema, permitindo uma navegação mais eficiente entre seções como tarefas, relatórios, progresso, etc.

3- Haverá um local dedicado para visualizar claramente quais membros da equipe estão atribuídos a quais tarefas, promovendo uma melhor organização e transparência dentro do projeto.

4- As últimas atualizações relacionadas às tarefas serão exibidas, permitindo que os usuários fiquem informados sobre as alterações mais recentes, como mudanças no status das tarefas ou comentários adicionados.

5- O sistema também fornecerá uma visão clara das próximas datas de entrega das tarefas, ajudando a equipe a se manter organizada e ciente dos prazos.

6- No topo, será possível visualizar o perfil do usuário que está logado no sistema, com detalhes básicos como nome e foto, para fácil identificação.

7- O nome do projeto será exibido de forma destacada, para que o usuário saiba exatamente em qual projeto está trabalhando ou visualizando naquele momento.


***

![Captura de Tela 2024-09-12 às 20 24 29](https://github.com/user-attachments/assets/1779cb4e-e272-4380-9b45-ce6531a814f2)

1- Haverá um quadro dedicado onde o usuário poderá visualizar todas as tarefas às quais está atribuído. Esse quadro permitirá que as tarefas sejam abertas para visualização detalhada ou edição, facilitando o gerenciamento individual das atividades.


***

![Captura de Tela 2024-09-12 às 20 24 38](https://github.com/user-attachments/assets/2b79a95d-50ba-4bd8-b5c2-517af11f4a92)

1- Quando uma tarefa for aberta, o usuário terá a possibilidade de adicionar mensagens e comentários sobre o andamento do projeto ou da própria tarefa. Isso permitirá uma comunicação contínua e atualizada entre os membros da equipe, além de servir como registro de progresso.

2- Além disso, será possível visualizar quem é o responsável pela tarefa, quem é o gestor do projeto, e também verificar as datas limites e iniciais, garantindo que todos os envolvidos estejam cientes dos prazos e responsabilidades.


***

![Captura de Tela 2024-09-12 às 20 24 47](https://github.com/user-attachments/assets/38cc1d14-1580-479e-aa6c-640cc6131571)

1- O cliente terá uma visão gráfica do andamento do seu projeto, o que permitirá acompanhar as atualizações de progresso de forma clara e objetiva, mantendo-o informado sobre o status geral.

2- O cliente também poderá ver quem está gerenciando o seu projeto, garantindo maior transparência em relação às responsabilidades da equipe.

3- Além disso, será possível para o cliente visualizar as últimas atualizações realizadas no projeto, como alterações no status de tarefas ou comentários adicionados pela equipe, oferecendo uma visão completa do progresso.