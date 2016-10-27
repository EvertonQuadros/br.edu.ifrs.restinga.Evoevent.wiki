##Sprint 2
###Sprint Backlog
**Atualizado em 27/10/2016**

|**Informações:**|
|:-------------:| 
|Planejamento da iteração (`Sprint`), como apresentado abaixo, com a data limite **28/11/2016**.|
***
**Tarefas adicionais e entregáveis da `Sprint`**

|ID|TAREFA|RESPONSÁVEIS|DATA DE ENTREGA|OBSERVAÇÕES|
|:-:|:-----|:----------:|:-------------:|:---------:|
|U01|**Escrever estória de usuário de todas as funcionalidades**|[**`Éverton`**](https://github.com/EvertonQuadros)|**07/11/2016**|P - Tarefa Padrão do Projeto na `Sprint`|
|U02|**Modelar diagrama de caso de uso de todas as funcionalidades**|[**`Éverton`**](https://github.com/EvertonQuadros)|**06/11/2016**|P - Tarefa Padrão do Projeto na `Sprint`|
|U03|**Refinar diagrama de classes para a implementação da funcionalidade**|[**`Éverton`**](https://github.com/EvertonQuadros)|**26/09/2016**|P - Tarefa Padrão do Projeto na `Sprint`|
|U04|**Modelar diagrama de sequência de todas as funcionalidades**|[**`Éverton`**](https://github.com/EvertonQuadros)|**26/09/2016**|P - Tarefa Padrão do Projeto na `Sprint`|
|U05|**Modelar diagrama de componente**|[**`Éverton`**](https://github.com/EvertonQuadros)|**24/09/2016**|P - Tarefa Padrão do Projeto na `Sprint`|
|U06|**Modelar diagrama de implantação**|[**`Éverton`**](https://github.com/EvertonQuadros)|**24/09/2016**|P - Tarefa Padrão do Projeto na `Sprint`|

***
**RF003:  Requisitar Promoção: Gerente de Eventos/Revisor de Trabalhos**

|ID|TAREFA|RESPONSÁVEIS|DATA DE ENTREGA|OBSERVAÇÕES|
|:-:|:-----|:----------:|:-------------:|:---------:|
|T01|**Adicionar consultas ao banco de dados**|[**`Éverton`**](https://github.com/EvertonQuadros)|**05/11/2016**|Adicionar consultas ao banco de dados, como por exemplo a consulta no método de controle que adicionar uma nova requisição a lista de requisições dos adminstradores, e a altera o tipo perfil para gerente de eventos.|
|T02|**Desenvolver o template/layout**|[**`Éverton`**](https://github.com/EvertonQuadros)|**05/11/2016**|Verificar se o template pode ser reaproveitado ou se mudanças devem ser feitas.|
|T03|**Desenvolver JSF com base no layout**|[**`Éverton`**](https://github.com/EvertonQuadros)|**05/11/2016**|Aplicar o layout a um arquivo JSF de nome perfilOpcao.xhtml com o codigo necessário para exibir uma pequeno formulário onde o usuário preencherá uma requisição ao administrador, esta requisição pode ter os seguintes campos, Descrição (corpo) e enviar a data do pedido para o administrador. A requisição deve ser enviada para o perfil null (sistema).|
|T04|**Integrar opção a página de perfil do usuário**|[**`Éverton`**](https://github.com/EvertonQuadros)|**05/11/2016**|O acesso a página de requisição ou caixa de diálogo (dialog) deve ser feita através do perfil do usuário (visualizar perfil).|
|T05|**Implementar classe view para integração com as classes de controle**|[**`Éverton`**](https://github.com/EvertonQuadros)|**06/11/2016**|Deve ser implementava a classe view para a nossa funcionalidade, caso a mesma seja incluída em um dialog, esta chamada deve estar presente na view, assim como os métodos necessário como por exemplo para o envio da requisição para o sistema.|
|T06|**Implementar métodos específicos na classe de controle**|[**`Éverton`**](https://github.com/EvertonQuadros)|**06/11/2016**|Adicionar os método necessários para a funcionalidade na classe de controle (se necessário), lembrando que estaremos utilizando uma view para integrar a tela com a classe de controle e algo pode ser implementado lá neste sentido.|
|T07|**Refinar front-end**|[**`Éverton`**](https://github.com/EvertonQuadros)|**07/11/2016**|Melhorar a parte gráfica desta funcionalidade se possível, se optarmos por utilizar um Dialog o refino deve ser feito na página de visualização do perfil, para que o usuário possa navegar em seu perfil.|
|T08|**Realizar validações (se o usuário já enviou requisição, se já possui permissão...)**|[**`Éverton`**](https://github.com/EvertonQuadros)|**07/11/2016**|O envio da requisição deve estar atrelado a validações como por exemplo se o campo descrição estiver vazio (ou conter apenas espaços em branco), se o usuário já não enviou uma requisição deste tipo, e se o mesmo já não teve sua requisição negada ou então se o mesmo já não possui as permissões. Ex. Um gerente de eventos não pode enviar outra requisição pedindo para ser gerente de eventos.|
|T09|**Realizar testes para validar a implementação da funcionalidade**|[**`Éverton`**](https://github.com/EvertonQuadros)|**08/11/2016**|Realizar os testes necessário, inclusive validando a parte de visualização da página em busca de erros, o teste se faz necessário em diferentes resoluções também e se possível nos computadores do laboratório onde faremos a demonstração aos professores.|

***
**RF004:  Agendar Eventos**

|ID|TAREFA|RESPONSÁVEIS|DATA DE ENTREGA|OBSERVAÇÕES|
|:-:|:-----|:----------:|:-------------:|:---------:|
|T01|**Modelar banco de dados para Eventos**|[**`Éverton`**](https://github.com/EvertonQuadros)|**30/10/2016**|Modelar tabela no banco de dados que guarda as informações dos eventos, devemos nos basear no diagrama de classes conceitual e imaginar outros campos que sejam necessários manter para que os dados sejam coerentes.|
|T02|**Desenvolver o template/layout**|[**`Éverton`**](https://github.com/EvertonQuadros)|**01/11/2016**|Verificar se o template padrão pode ser reaproveitado para essa funcionalidade ou devemos criar um template novo.|
|T03|**Desenvolver JSF com base no layout**|[**`Éverton`**](https://github.com/EvertonQuadros)|**01/11/2016**|Adicionar o template criado ou reaproveitado a uma nova pagina JSF (xhtml) da funcionalidade|
|T04|**Integrar opção a home do usuário (perfil de gerente)**|[**`Éverton`**](https://github.com/EvertonQuadros)|**01/11/2016**|Integrar acesso a página para o gerente de eventos na própria home através da opção Eventos|
|T05|**Implementar classe view para a página JSF (xhtml) do agendamento de eventos**|[**`Éverton`**](https://github.com/EvertonQuadros)|**30/10/2016**|Criar a classe view que fará a comunicação da exibição da nossa página JSF com as classes de controle|
|T06|**Implementar classe de controle de eventos**|[**`Éverton`**](https://github.com/EvertonQuadros)|**30/10/2016**|Criar e implementar o métodos/atributos da classe de controle e da Entidade que farão a comunicação com o banco de dados e com a tabela que criamos para eventos|
|T07|**implementar métodos específicos na classe de controle para funcionalidade**|[**`Éverton`**](https://github.com/EvertonQuadros)|**30/10/2016**|Implementar métodos específicos que sejam utilizados apenas pela JSF desta funcionalidade para as classes de controle ou view. Por se tratar de uma funcionalidade restrita (apenas gerente de eventos) devemos adicionar este método na classe de operação.|
|T08|**Implementar front-end na JSF da funcionalidade**|[**`Éverton`**](https://github.com/EvertonQuadros)|**02/11/2016**|Implementar a parte gráfica da nossa JSF, devemos utilizar os padrões já definidos na documentação do projeto, de cor, templates, nomes e etc..|
|T09|**Realizar validações (se o usuário já enviou requisição, se já possui permissão...)**|[**`Éverton`**](https://github.com/EvertonQuadros)|**03/11/2016**|Realizar validações nos campos do formulário de agendamento de eventos, outras validações podem surgir a medida que novos campos forem pensados, estas validações já devem estar presentes na funcionalidade antes do testes finais.|
|T10|**Adicionar a validação em javascript para o formulário de criação dos eventos**|[**`Éverton`**](https://github.com/EvertonQuadros)|**03/11/2016**|Após a validação estar funcional adicionar as validações em javascript para os campos do nosso formulário.|
|T11|**Realizar testes para validar a implementação da funcionalidade**|[**`Éverton`**](https://github.com/EvertonQuadros)|**04/11/2016**|Realizar testes finais exploratórios para testar a navegação e as validações da nossa funcionalidade, verificar se o banco está guardando as informações corretamente e se não há exceções no console de Netbeans/Glassfish.|

***
**RF006:  Listar Eventos**

|ID|TAREFA|RESPONSÁVEIS|DATA DE ENTREGA|OBSERVAÇÕES|
|:-:|:-----|:----------:|:-------------:|:---------:|
|T01|**Adicionar consultas ao banco de dados**|[**`Carlos`**](https://github.com/Carlos79)||Adicionar consultas ao banco de dados, como por exemplo a consulta listagem dos eventos para determinados filtros, podemos buscar estes eventos por filtros pré-estabelecidos como por exemplo por dados preenchidos pelo usuário no cadastro como áreas de interesse.|
|T02|**Desenvolver o template/layout**|[**`Carlos`**](https://github.com/Carlos79)||Podemos utilizar o template padrão para esta funcionalidade.|
|T03|**Desenvolver JSF com base no layout**|[**`Carlos`**](https://github.com/Carlos79)||Uma página separada pode ser interessante para adicionarmos buscas avançadas dos eventos.|
|T04|**Integrar listagem ao index e home de usuários/visitantes**|[**`Carlos`**](https://github.com/Carlos79)||Deve ser possível acessar os eventos através da página principal como visitante, da home como usuário autenticado e também através do perfil do usuário, neste caso, terá acesso a uma listagem dos eventos em que está inscrito. Se houver uma página de busca avançada deve estar acessível apenas na home.|
|T05|**Implementar classe view para o JSF (caso seja criado) para esta funcionalidade**|[**`Carlos`**](https://github.com/Carlos79)||Implementar a classe View para a nossa busca avançada.|
|T06|**Implementar métodos específicos na classe de controle**|[**`Carlos`**](https://github.com/Carlos79)||Os métodos caso hajam para filtros avançados devem ser adicionados neste momento e devem ficar nas classes de controle|
|T07|**Refinar front-end ao JSF ou as buscas de eventos**|[**`Carlos`**](https://github.com/Carlos79)||O front-end deve ser adicionado/implementado na página JSF. Deve estar fortemente baseado na prototipação realizado em nosso projeto.|
|T08|**Realizar validações (a listagem deve obedecer a filtros escolhidos pelo usuário)**|[**`Carlos`**](https://github.com/Carlos79)||Validações devem ser realizadas nos campos em que forem preenchidos pelo usuário nas buscas avançadas, não podemos permitir por exemplo que o usuário insira caracteres inválidos que possam causar exceções ou resultados indesejados no banco de dados (injeção de sql?).|
|T09|**Realizar testes para validar a implementação da funcionalidade**|[**`Carlos`**](https://github.com/Carlos79)||Realizar os testes necessário, inclusive validando a parte de visualização da página em busca de erros, o teste se faz necessário em diferentes resoluções também e se possível nos computadores do laboratório onde faremos a demonstração aos professores.|


***
**RF007:  Detalhar Eventos**

|ID|TAREFA|RESPONSÁVEIS|DATA DE ENTREGA|OBSERVAÇÕES|
|:-:|:-----|:----------:|:-------------:|:---------:|
|T01|**Adicionar consultas ao banco de dados**|[**`Carlos`**](https://github.com/Carlos79)||Adicionar consulta caso haja no banco de dados para trazer os dados do evento selecionado pelo usuário.|
|T02|**Desenvolver o template/layout**|[**`Carlos`**](https://github.com/Carlos79)||Desenvolver um template ou reaproveitar um existente para mostrar a exibição detalhada de um evento selecionado, o modelo da template deve obedecer os padrões estabelecidos em nossa prototipação.|
|T03|**Desenvolver JSF com base no layout**|[**`Carlos`**](https://github.com/Carlos79)||Desenvolver um arquivos JSF (xhtml) da página para detalhamento do evento. Esta página pode conter fotos, que serão posteriormente adicionadas.|
|T04|**Integrar opção as páginas de listagem de eventos**|[**`Carlos`**](https://github.com/Carlos79)||O detalhamento de eventos deve estar presente em todas as páginas onde temos uma listagem de eventos, isso significa, que onde tivermos listagem, teremos um botão que detalha um determinado evento escolhido pelo usuário.|
|T05|**Implementar classe view para integração com as classes de controle**|[**`Carlos`**](https://github.com/Carlos79)||Criar e implementar uma classe view para adicionarmos e preenchermos a nossa página JSF de detalhamento de eventos.|
|T06|**Implementar métodos específicos na classe de controle**|[**`Carlos`**](https://github.com/Carlos79)||Criar métodos específicos caso existam para a nossa classe de controle, relativa ao detalhamento de eventos.|
|T07|**Adicionar front-end a pagina JSF de detalhamento**|[**`Carlos`**](https://github.com/Carlos79)||Adicionar a parte gráfica, a página de detalhamento de eventos, este front-end deve obedecer ou estar fortemente baseado em nossa prototipação.|
|T08|**Realizar testes para validar a implementação da funcionalidade**|[**`Carlos`**](https://github.com/Carlos79)||Realizar os testes necessário, inclusive validando a parte de visualização da página em busca de erros, o teste se faz necessário em diferentes resoluções também e se possível nos computadores do laboratório onde faremos a demonstração aos professores.|

***
**RF011:  Submeter Inscrição**

|ID|TAREFA|RESPONSÁVEIS|DATA DE ENTREGA|OBSERVAÇÕES|
|:-:|:-----|:----------:|:-------------:|:---------:|
|T01|**Adicionar comandos ao banco de dados**|[**`Éverton`**](https://github.com/EvertonQuadros)|**14/11/2016**|Adicionar comandos caso haja necessidade no banco de dados para trazer inserir registros de submissão de inscrição para um usuário.|
|T02|**Adicionar/Implementar caixa de diálogo para inscrição de evento**|[**`Éverton`**](https://github.com/EvertonQuadros)|**14/11/2016**|Adicionar uma caixa de diálogo que permita o usuário preencher alguns campos opcionais e enviar uma submissão de inscrição para o gerente de eventos (gera uma requisição) que vamos tratar nas próximas sprints.|
|T03|**Integrar opção as páginas de detalhamento de evento**|[**`Éverton`**](https://github.com/EvertonQuadros)|**14/11/2016**|Integrar esta caixa de diálogo a JSF de detalhamento de eventos para que possamos exibir caso seja possível a opção de submissão de evento ao usuário.|
|T04|**Reutilizar a view do próprio detalhamente para auxiliar nesta funcionalidade**|[**`Éverton`**](https://github.com/EvertonQuadros)|**14/11/2016**|Reutilizar a própria view que utilizamos em detalhamento para realizar operações que possam ser necessárias para a funcionalidade de submissão de inscrição.|
|T05|**Implementar métodos específicos na classe de controle**|[**`Éverton`**](https://github.com/EvertonQuadros)|**16/11/2016**|Implementar métodos específicos que sejam utilizados apenas pela JSF desta funcionalidade para as classes de controle ou view.|
|T06|**Refinar front-end relativo ao caixa de diálogo**|[**`Éverton`**](https://github.com/EvertonQuadros)|**16/11/2016**|Adicionar a parte gráfica, a página de detalhamento de eventos, este front-end deve obedecer ou estar fortemente baseado em nossa prototipação.|
|T07|**Realizar validações**|[**`Éverton`**](https://github.com/EvertonQuadros)|**18/11/2016**|A exibição da opção de submissão deve estar condicionada a validações da mesma forma que o preenchimento do formulário. Por exemplo, não podemos exibir a opção de submissão de inscrição para um usuário que está inscrito no evento ou em um evento que não recebe mais inscrições.|
|T08|**Realizar testes para validar a implementação da funcionalidade**|[**`Éverton`**](https://github.com/EvertonQuadros)|**18/11/2016**|Realizar os testes necessário, inclusive validando a parte de visualização da página em busca de erros, o teste se faz necessário em diferentes resoluções também e se possível nos computadores do laboratório onde faremos a demonstração aos professores.|

***
***    
**Fim do Sprint Backlog.**