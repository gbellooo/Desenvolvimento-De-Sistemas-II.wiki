TG2

### Modelo de Domínio:
![Captura de Tela 2024-09-12 às 19 04 40](https://github.com/user-attachments/assets/945aeda9-cc45-445f-9db9-96c2bff8b160)

Alguns padrões de análise foram aplicados, como a herança entre Usuário, Gerente de Projeto e Membro da Equipe, onde o gerente gerencia projetos e os membros executam tarefas. Também foram definidos relacionamentos com multiplicidade, como no caso de um Projeto que pode conter várias Tarefas e gerar múltiplos Relatórios.

Com base nos casos de uso, foi modelada a distribuição de tarefas pelo gerente e a visualização do progresso por parte do cliente. Modificações foram feitas para incluir atributos como status das tarefas e data de geração de relatórios, além de uma classe específica para representar o Progresso do Projeto, permitindo que o cliente acompanhe o andamento do trabalho.

A modelagem da classe Usuário e suas subclasses foi pensada para facilitar a implementação. A classe Usuário foi definida com atributos comuns a todos os tipos de usuário, como nome, e-mail e cargo. Isso evita duplicação de código, já que tanto o Gerente de Projeto quanto o Membro da Equipe herdam esses atributos diretamente.

No geral, a modelagem busca refletir as principais funções do sistema, como gerenciamento, atribuição e monitoramento de tarefas, de forma organizada e eficiente.

### Prototipação:
