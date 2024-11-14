# Diagrama de componentes
![image](https://github.com/user-attachments/assets/9a7f65b9-6be2-4755-b660-7ceb049ac164)

# Descrição do motivo de um componente estar conectado a outro
## **Interface do Usuário – Controlador Central**
A Interface do Usuário conecta-se ao Controlador Central para receber as interações dos usuários e repassá-las. Controlador Central atua como intermediário, delegando ações para os componentes de acordo com as solicitações feitas pelo usuário (como criar um projeto, gerenciar tarefas, etc.).

## **Controlador Central – Interfaces**
Controlador Central se conecta a cada interface específica para delegar responsabilidades para os módulos específicos. Cada interface representa uma funcionalidade do sistema:
### Projeto: 
Permite que o Controlador Central interaja com o componente de Gerenciamento de Projetos para criação e atualização de projetos.
### Usuário: 
Facilita o gerenciamento de informações de usuários e suas permissões.
### Tarefa: 
Permite a criação e manipulação das tarefas dentro dos projetos.
### Relatório: 
Conecta o Controlador Central ao módulo de Gerenciamento de Relatórios, gerando relatórios sobre o progresso do projeto.
### Notificação: 
Facilita o envio de lembretes e notificações relevantes aos usuários.

## **Interfaces – Componentes**
Cada interface conecta-se ao respectivo componente que implementa a funcionalidade. Isso permite que o Controlador Central acesse as funcionalidades desses componentes de forma desacoplada. Essa estrutura permite substituir ou modificar os componentes internos sem alterar a lógica do sistema.

## **Componentes – Interface de Banco de Dados (Database)**
Cada componente principal de gerenciamento se conecta ao Database. Isso permite que os componentes armazenem e recuperem informações persistentes (como dados de usuários, projetos, e status de tarefas) sem depender diretamente do banco de dados, promovendo baixo acoplamento e permitindo futuras trocas de banco de dados sem impactos relevantes.

## **Database – Banco de Dados**
O Database conecta-se ao Banco de Dados para realizar operações de armazenamento e recuperação de dados reais. Essa interface abstrai a complexidade do banco de dados dos componentes do sistema, centralizando o acesso ao banco de dados em um único ponto.