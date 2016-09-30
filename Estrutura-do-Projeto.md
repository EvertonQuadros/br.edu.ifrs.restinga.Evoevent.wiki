##Estrutura do Projeto

**`Atualizado em 30/09/2016`**

O nosso projeto terá uma estrutura pré-definida (esqueleto), isso significa que não vamos criar pacotes e pastas dentro do projeto sem necessidade, e se por ventura houver a necessidade de tal, esta página deverá ser atualizada para que nosso projeto obedeça a um padrão.
Abaixo teremos a visão geral do projeto apresentado no `NetBeans`:

![Visão do Projeto no NetBeans](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/projetoestrutura.png)
***
#### Páginas Web
|**Pacote/Pasta**|**O Que Guardar**|**Descrição**|
|:--------------:|:-----------------|:-----------:|
|**`WEB-INF`**|`Arquivos de configuração do projeto Web`|Configurações que utilizaremos nos `Facelets`, `Glassfish`... como por exemplo em relação a navegabilidade entre páginas em nosso sistema.|
|**`resources`**|`Todos os arquivos relacionados a páginas, estilo e validações de nosso projeto`|Pasta importante que armazena todo o conteúdo desde as páginas, estilos, validações, imagens e os templates que utilizaremos.|

***
#### Pacotes de Código Fonte
|**Pacote/Pasta**|**O Que Guardar**|**Descrição**|
|:--------------:|:-----------------|:-----------:|
|**`controle`**|`Classes Java que realizam operações no sistema entre a entidade e nossas views`|Este pacote deve armazenar todas as classes que realizam **operações (Crud)** e fazem a ponte entre nossas entidades e as **telas (views)**.|
|**`modelo`**|`Todas as classes entidade do projeto`|Este pacote deve armazenar todas as classes que modelam os dados para o banco de dados, ou que retenham dados para o banco. **Obrigatoriamente as classes neste pacote deverão extender Entidade.**|
|**`modelo.utils`**|`Todas as` **`classes estáticas`** `úteis do projeto`| Este pacote deve armazenar qualquer classe Útil que realize tarefas comuns a todo o sistemas. **As classes neste pacote devem ser estáticas.**|
|**`persistencia`**|`Todas classes que realizam operações diretamente com o banco de dados`|Este pacote armazena apenas classes que realizam operações diretamente com o banco de dados através de `Daos` ou outros mecanismos e se comunicam com controles.|
|**`sqlconf`**|**`Arquivos Sql do banco de dados`**|Este pacote deve obrigatoriamente armazenar apenas arquivos `sql` que estejam relacionados com a construção de nosso banco de dados.|
|**`view`**|`Classes que realizem operações específicas de exibição`|Pacote onde armazenaremos todas as classes auxiliares que realizem tarefas relativas a um controle e que tem como tarefa final realizar operações de exibição para o usuário.|

***
####Outros Códigos-fonte
|**Pacote/Pasta**|**O Que Guardar**|**Descrição**|
|:--------------:|:-----------------|:-----------:|
|**`src`**|`Arquivos de configuração do Hibernate`|Este pacote deve especificamente armazenar os arquivos relacionados a configurações do `Hibernate` ou do próprio `Hibernate`.|

***
#### Arquivos do Projeto
|**Pacote/Pasta**|**O Que Guardar**|**Descrição**|
|:--------------:|:-----------------|:-----------:|
|**`Raiz`**|`Arquivos de configuração do projeto, do compilador e `**`Maven`**|Este pacote guarda arquivos de configuração preenchidos pelo compilador da `IDE` e também é onde colocaremos nossas configurações de pacote do `Maven`.|

***
