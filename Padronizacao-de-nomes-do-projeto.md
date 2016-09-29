***
## **Padronização de nomes do projeto**
***
**Os seguintes tópicos da padronização:**
* **Padrão Java**- Utilizaremos o padrão java;
* **Separação** - Não utilizaremos separadores como underscores (exceto constantes), espaços em branco entre os nomes;
* **Legibilidade** - Devemos apenas ler e entender do que se trata, não utilizaremos nomes como y,x,abc exceto para contadores;
* **Composição** - Não utilizaremos nomes compostos com de, por, para, com, ou seja, em vez de botaoDeCadastro, utilizaremos botaoCadastrar;
* **Português** - Evitaremos utilizar nomes em inglês ou outra linguagem a não ser que o nome em inglês seja mais informativo que em português como get, set e is por exemplo;

***
### **Variáveis**
***
#### 
**Ex:** 
* **numeroImpar** 
* **itemSelecionado**
* **botaoCadastrar** 
* **painelLogin**

***
### **Constantes**
***
#### 
**Ex:** 
* **MASCARA_NUMERO** 
* **OPCAO_PADRAO** 
* **VALOR_INTEIRO** 
* **VALIDADOR**

***
### **Classes**
***
#### 
**Ex:** 
* **OperacaoLivro** 
* **Dao** 
* **Crud** 
* **Livro** 
* **OperacoesMatematicas**

***
### **Métodos**
***
#### 
**Ex:** 
* **cadastrarLivro()**
* **getNome()**
* **isVazio()**
* **buscaLivros()**
* **calculaPotencia()**

***
### **Pacotes e Pastas**
***
#### 
**Ex:** 
* **css**
* **templates**
* **beans**
* **utils**
* **persistencia.scripts**

***
### **Definição dos Beans**
A definição dos nossos ´Beans´ serão especificada em dois partes, o **nome da classe** e o **nome escopo**, a ideia é que possamos entender e facilitar a leitura do nosso código durante a implementação das nossas funcionalidades mesmo quando o projeto estiver maior. Poderemos saber por exemplo apenas de ler o nome de um `Bean` se ele é de `CRUD` ou auxiliar.
* **Nome Classe:** é o nome padrão da classe que vamos definir dentro do nosso projeto.
* **Nome Escopo:** é o nome que definimos dentro da classe ´Bean´ através da notação **`@ManagedBean(name="")`**.
* Definiremos 3 categorias de ´Beans´, esses ´Beans´ receberão nomes em um padrão e servirão para informar de que se trata nosso ´Bean´:
 * **`CRUD`:** autoexplicativo, esse Bean será específico para manipulação e realizará operações da nossa classe `CRUD`.
 * **Auxiliar**: são classes internas de um ´Bean´ e terão basicamente a função de ligar o nosso ´Bean´ a outras classes e as telas do sistema normalmente com métodos próprios para tal, esse tipo de `Bean` **não** realiza operações `CRUD` e ficará localizada no pacote `View` de nosso projeto.
 * **Util**: são classes estáticas em sua maioria que realizam tarefas compartilhadas por todas as outras classes ou pelas que necessitarem da realização de tal tarefa, por exemplo, uma classe útil poderia ser uma classe para enviar `E-Mails` ou para realizar operações matemáticas.

***
### **Nomenclatura dos ´Beans´**
***
| **Tipo do `Bean`**  | **Nome da classe `Bean`**| **Nome do `Escopo`**             |**Exemplo de nome da `classe`** |**Exemplo de nome `Escopo`**|
|:-------------:|:------------------:|:---------------------------:|---------------|---------------|
| `Crud`          | Operacao + nome da`classe`  |nome da `classe`               |OperacaoLivro  | Livro       |
| `Auxiliar`      | nome da `classe` + `Bean`      |nome da `classe` + `Bean`        |LivroBean      | LivroBean   |
| `Util`          | nome da `classe` + `Util`      |N/A    |MatematicaUtil | N/A  |

***