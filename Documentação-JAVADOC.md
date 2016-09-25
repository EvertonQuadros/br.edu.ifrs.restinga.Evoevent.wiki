***
## Documentação `JAVADOC` 
***
Documentar o nosso código é muito importante, pode parecer um processo chato e desnecessário no início, mas quando nosso projeto ficar grande e tivermos que utilizar métodos e classes criados por outra pessoa, se não houver uma documentação consistente será muito difícil e pouco produtiva a reutilização dessas classes e métodos, pode acontecer inclusive de acabarmos criando novamente algo por não haver documentação não sabemos que foi criado anteriormente, acarretando em desperdício de tempo.
#### A documentação é importante em todas as classes, construtores e métodos (exceto `get` e `sets`).
***
**Explicação das notações `JAVADOC`:**

|Tag|Descrição|Classes|Construtores|Métodos|
|:-:|---------|:-----:|:----------:|:-----:|
|**`@author`**|Nome do desenvolvedor.|necessário|opcional|opcional|
|**`@deprecated`**|Marca o método como fora de uso(obsoleto).|N/A|opcional|necessário|
|**`@throws`**|Documenta uma exceção lançada por um método.|necessário|N/A|necessário|
|**`@exception`**|O mesmo que o **`@throws`**.|necessário|N/A|necessário|
|**`@param`**|Define um parâmetro do método. Requerido para cada parâmetro.|necessário|necessário|necessário|
|**`@return`**|Documenta o valor de retorno.|N/A|N/A|necessário|
|**`@see`**|Documenta uma associação a outro método ou classe.|opcional|opcional|opcional|
|**`@since`**|Documenta quando o método foi adicionado a a classe.|opcional|opcional|opcional|
|**`@version`**|Exibe o número da versão de uma classe ou um método.|opcional|opcional|opcional|

***
**Exemplo `JAVADOC` em classe**

![JAVADOC em Classe](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/javadoc1.png)
***
**Exemplo `JAVADOC` em método**

![JAVADOC em método](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/javadoc2.png)
***
**Exemplo `JAVADOC` em Enum**

![JAVADOC em método](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/javadoc.png)
***
**Exemplo `JAVADOC` em construtor**

![JAVADOC em método](https://github.com/EvertonQuadros/br.edu.ifrs.restinga.Evoevent/blob/master/ImagensWiki/javadoc3.png)
***
