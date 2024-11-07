# Diagrama de Sequência
![Diagrama de sequência](https://github.com/user-attachments/assets/0b7242f4-76fc-4cb4-908b-61922a592e11)


# Aplicação dos Padrões GRASP no TaskFlow
### Especialista em Informação
Tarefa: A classe Tarefa mantém informações como status ("Em progresso" ou "Concluída"), descrição e prazo. Ela armazena esses detalhes para que o sistema os acesse e atualize facilmente.
Projeto: A classe Projeto guarda e organiza todas as tarefas que pertencem a ela, além de calcular o progresso total com base nas tarefas concluídas.
Relatório: A classe Relatório armazena a data e o progresso do projeto, funcionando como a principal fonte de informações para acompanhar o avanço do projeto.

### Criador
TaskFlow: Essa classe central é responsável por criar os objetos principais, como Projeto, Tarefa e Relatório, já que ela controla o sistema como um todo.
Projeto: Dentro de Projeto, são criadas e mantidas as Tarefas, uma vez que ele gerencia as tarefas que compõem o projeto.

### Controlador
TaskFlow: Atua como o controlador central do sistema, recebendo comandos do Gerente de Projeto e do Membro da Equipe (como "Criar Projeto", "Atribuir Tarefa" ou "Atualizar Status") e delegando essas ações para as classes corretas, como Projeto e Tarefa.
Gerente de Projeto e Membro da Equipe: Esses atores são os controladores externos que interagem com o TaskFlow. O Gerente de Projeto controla ações como criar e atribuir tarefas, enquanto o Membro da Equipe atualiza o status das tarefas.

### Baixo Acoplamento
As classes são projetadas para dependerem minimamente umas das outras. Por exemplo, Tarefa e Relatório funcionam de forma independente, e Projeto não precisa diretamente de Relatório para calcular seu progresso. Isso torna o sistema mais flexível e fácil de ajustar.

### Alta Coesão
Cada classe tem um propósito claro. Tarefa armazena detalhes específicos de cada tarefa, Projeto gerencia todas as suas tarefas, e Relatório cuida dos dados de progresso. Com essa divisão, cada classe se concentra em um único papel, o que torna o sistema mais organizado e fácil de manter.

# Explicação e Motivo do Uso dos Padrões
### Especialista em Informação: 
Cada classe mantém as informações que conhece melhor. Tarefa guarda os detalhes das tarefas, e Projeto organiza e calcula o progresso. Isso facilita o acesso e a atualização das informações.

### Criador: 
TaskFlow cria as classes principais, pois ele gerencia o sistema. Projeto cria e armazena suas próprias tarefas, mantendo cada objeto ligado ao contexto onde ele será usado. Essa divisão melhora a modularidade e facilita o controle dos dados.

### Controlador: 
TaskFlow é o controlador central que organiza as interações dos usuários com o sistema. Ele recebe as ações de Gerente de Projeto e Membro da Equipe, delegando-as para as classes apropriadas.

### Baixo Acoplamento: 
Mantendo as classes independentes, o sistema é mais fácil de adaptar e manter. Tarefa e Relatório operam separadamente, permitindo alterações sem afetar todo o sistema.

### Alta Coesão: 
Com cada classe focada em uma responsabilidade específica, o sistema fica mais organizado e fácil de entender. Projeto cuida das tarefas, e Relatório trata dos dados de progresso, o que torna o código mais fácil de manter e expandir.
