### Padronização do `GitHub`

Ao realizarmos operações utilizando o `GitHub`, precisamos ter certeza de algumas coisas, por exemplo, quando vamos começar a trabalhar em nosso ambiente de desenvolvimento precisamos ter certeza que estamos trabalhando na última versão do projeto, pois senão, poderemos estar fazendo coisas que já foram feitas no projeto por outra pessoa. Olhar atentamente a lista de tarefas também é importante, e marca-las quando concluídas. Porém quando acontece problemas no repositório precisamos ter um histórico de todas alterações que foram feitas e também para o versionamento do nosso projeto. 

#### Para tal seguiremos um padrão nos `commits`:

Todo `commit` possui um título e um corpo (descrição). O título deve ser objetivo, e deve contar o tipo de commit que estamos realizando, usaremos `commits` de quatro operações:
* **adição:** para adição de novos arquivos ou adição de classes e métodos aos projeto;
* **remoção** para remoção de arquivos ou remoção de uma classe ou método que tenha um peso maior no projeto;
* **edição** para alterações em estruturas de arquivos, como mudar uma parte uma classe ou adicionar novos métodos; 
* **correção** para correção de bugs ou refatoração de código;

O título deve ser composto da data no formato **`dd/mm/aa`** ou **`dd/mm/aaaa`** e o tipo do `commit` realizado. A descrição deve conter em detalhes o que o `commit` está realizando, ou alterando respectivamente e o que será afetado se for o caso.

**Exemplo de mensagem de `commit` correto:**
***
![Exemplo de mensagem](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/github1.png)
***

#### Comentando os `Commits` no `NetBeans`

Utilizaremos o mesmo padrão para os `commits` da nossa ide, como podemos visualizar nas imagens abaixo:
![Padro NetBeans -> Github](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/github2.png)
![Padro NetBeans -> Github2](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/github3.png)

**ATENÇÃO: O campo de autor e quem efetuou o `Commit` devem ser corretamente preenchidos utilizando o usuário correspondente do nosso `Github`**.
***

#### Como visualizar e atribuir tarefas

Para organizarmos uma seção de tarefas de modo que cada um saiba no que o outro está trabalhando, utilizaremos um recurso do próprio `GitHub`. Para isso foi criado um projeto na aba `Projects`logo do lado da aba `Wiki`, nela teremos organizados projetos para cada `Sprint`e em cada uma teremos listadas todas as tarefas. 

**Na imagem abaixo é possível visualizar todo fluxo que faremos para visualizar e atribuir as tarefas:**

![Tela Tutorial 1 - Menu Projects](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa1.png)

Ao clicarmos no link de **`Tarefas Sprint 1`** teremos acesso a todo o planejamento, e quem está fazendo o que e as tarefas que foram concluídas até o momento. Na próxima tela teremos o visual do projeto:

![Tela Tutorial 2 - Planejamento da Sprint](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa2.png)

Ao acessar essa tela teremos todo o visual do projeto, cada coluna equivale a uma funcionalidade que estaremos implementando na **`Sprint`** dentro de cada colunas teremos notas seguidas da letra T (Tarefa) e um número 01 em diante. No nosso projeto sempre trabalharemos primeiro nas funcionalidades mais da esquerda, ou seja, nesse exemplo vamos começar pela funcionalidade **`RF002`** e seguiremos a tarefas de cima para baixo, do **`T01`** para baixo conforme finalizarmos as tarefas. 

Tarefas **`Pendentes`** estão com o **`nome cinza`** e um **`símbolo quadrado`** do lado do nome como na imagem abaixo:

![Tela Tutorial 2a - Tarefa Pendente](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa2a.png)

Tarefas **`Aceitas`** estão com o **`nome azul`** e um **`círculo verde`** do lado do nome como na imagem abaixo:

![Tela Tutorial 2b - Tarefa Aceita](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa2b.png)

Tarefas **`Concluídas`** estão com o **`nome azul`** porém com um **`círculo vermelho`** do lado do nome como na imagem abaixo:

![Tela Tutorial 2c - Tarefa Concluída](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa2c.png)

Para aceitarmos uma tarefa, primeiro precisamos escolher uma tarefa que ainda não foi aceita ou concluída, seguindo o nosso fluxo da esquerda para direita e de cima para baixo, escolheremos a funcionalidade **`RF002`** e a tarefa **`T02`**. Para aceitarmos essa tarefa precisamos clicar em no ícone ![Ícone tutorial ](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefaicon.png) que está localizado do lado direito do nome da tarefa, como na imagem a seguir:

![Tela Tutorial 3 - Submenu](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa3.png)

Escolhemos então a opção **`Convert To Issue`**, para aceitar a tarefa, assim que selecionarmos essa opção a tarefa ficará com o nome azul e aparecerá na nossa aba **`Issues`** bem acima do lado de **`Projects`**, onde poderemos acessar todas nossas tarefas aceitas. Ao ingressar em **`Issues`** teremos a lista de tarefas em desenvolvimento, a escolhermos uma tarefa a seguinte tela será exibida:

![Tela Tutorial 4 - Detalhes de uma Tarefa](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa4.png)

Essa tela é onde poderemos criar comentários sobre a tarefa, o que foi feito, quais dificuldades tivemos, ou alguma dúvida e também onde fecharemos a tarefa quando concluirmos. As partes relacionadas ao comentários foram circuladas em **`azul`**, é importante que ao concluirmos uma tarefa, coloquemos um comentário com a data e um frase que ajude a entender o que foi feito para validar essa tarefa em caso de exigências na coluna **`Como Demonstrar`** do nosso **`Product Backlog`**. Após a criação do comentário de finalização e termos concluído a tarefa, poderemos fechar a tarefa clicando no botão **`Close Issue`** circulado em **`vermelho`**, para sinalizar que a tarefa foi finalizada.

**ATENÇÃO: antes de concluir uma tarefa devemos deixar um comentário (`Círculo Azul Grande`) e clicar em `Comment` para adicionar uma descrição a conclusão e para que possamos ter um controle e registrar mais tarde.**
***

#### Reabrindo uma Tarefa
Durante o desenvolvimento pode ocorrer a situação que precisaremos reabrir uma tarefa, nesse caso por conta de um **`Bug`**, por **`Refatoração`** ou para **`Edição`** de uma funcionalidade, neste caso é possível reabrir uma tarefa concluída através do nome da tarefa, esse nome em azul é um **`Link`** que corresponde a tarefa na aba **`Issues`**.

![Tela Tutorial 4 - Link da Tarefa](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa5.png)

Ao clicar nesse link seremos direcionados para a tarefa, porém desta vez o botão **`Close Issue`** será substituído por **`Reopen Issue`**, que será utilizado para tal operação, como mostrada abaixo: 

![Tela Tutorial 5 - Reabertura da Tarefa](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa6.png)

**ATENÇÃO: antes da reabertura de uma tarefa deixar um comentário (`Círculo Vermelho Grande`) e clicar em `Comment` para avisar o motivo da reabertura e para que possamos ter um controle e registrar mais tarde.**

***
#### Busca Avançada de Tarefas

Ao longo do projeto teremos inúmeras tarefas aceitas e concluídas, o que torna a navegação das tarefas pelo **`Projects`** inviável, porém podemos visualizar todas as nossas tarefas através da aba **`Issues`** dessa forma podemos buscar rapidamente uma tarefa quando precisarmos fecha-las ou reabri-las, como na imagem abaixo:

![Tela Tutorial 6 - Busca Avançada da Tarefa](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/tutorialtarefa7.png)

Para realizarmos a busca devemos escolher na aba `Author` o nosso perfil e depois clicar no cabeçalho **`Open`** para exibir somente as tarefas aceitas ou **`Closed`** para exibir somente as tarefas concluídas, facilitando a navegação entre as tarefas.

***


 





