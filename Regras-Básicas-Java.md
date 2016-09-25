***
## Regras Básicas do java
***
### Pacotes 
***
O prefixo do nome do pacote deve ser único, deve sempre ser escrito em letras minúsculas todo `ASCII` e deve ser um dos nomes de domínio de nível superior, atualmente com, edu, gov, mil, net, org, códigos de duas letras identificando os países, tal como especificado na norma `ISO 3166`, 1981. Componentes subsequentes do nome do pacote varia de acordo com uma organização próprias convenções de nomenclatura internos. Tais convenções podem especificar que certos componentes do nome do diretório haver divisão, departamento, projeto, máquina, ou nomes de login.

**Ex:** 
* **com.sun.eng** 
* **com.apple.quicktime.v2**
* **edu.cmu.cs.bovik.cheese**

***
### Classes 
***
Os nomes de classe devem ser substantivos, em maiúsculas e minúsculas com a primeira letra de cada palavra interna em maiúscula. Tente manter seus nomes de classe simples e descritivo. Sempre evite palavras ligadas , evite todas siglas e abreviaturas, seja semântico.
 	
**Ex:** 
* **class Raster** 
* **class ImageSprite**

***
### Interfaces
***
Nomes de interfaces devem ser usadas com as primeiras letras em maiúsculas como nome de classes.

**Ex:**
* **interface RasterDelegate** 
* **interface Storing**

***
### Methods
***
Métodos devem ser verbos, com a letra minúscula em primeiro lugar, com a primeira letra de cada palavra interna em maiúscula.

**Ex:** 
* **run()** 
* **runFast()**
* **getBackground()**

***
### Variables
***
Os nomes de variáveis não deve começar com `underscore` `_` ou sinal de dólar `$` caracteres, mesmo que ambos não são permitidos. Os nomes de variáveis devem ser curtos, mas significativo. A escolha de um nome variável deve ser mnemônico, isto é, concebidos para indicar ao observador casual a intenção da sua utilização. Um caractere em nomes de variáveis devem ser evitadas, exceto para temporários "descartáveis" variáveis. Os nomes comuns para variáveis temporárias são i, j, k, m, n e para inteiros, c, d, e e para caracteres.
 
**Ex:** 
 * **int i**
 * **char c**
 * **float myWidth**

***
### Constants
*** 	
Os nomes de variáveis declaradas constantes de classes e de constantes `ANSI` deve ser todo em letras maiúsculas com palavras separadas por sublinhados `("_")`.
 	
**Ex:** 
* **static final int MIN_WIDTH = 4**
* **static final int MAX_WIDTH = 999**
* **static final int GET_THE_CPU = 1**

***