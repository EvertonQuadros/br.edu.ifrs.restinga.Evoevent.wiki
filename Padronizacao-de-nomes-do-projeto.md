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
### **Nomenclatura dos beans**
***
| Tipo do Bean  | Nome da classe bean| Nome do escopo              |Exemplos de nome da classe e nome (escopo) |
|:-------------:|:------------------:|:---------------------------:|-------------------------------------------|
| Crud          | Operacao + classe  |nome da classe               |OperacaoLivro (Livro)                      |
| Auxiliar      | classe + Bean      |nome da classe + Bean        |LivroBean (LivroBean)                      |
| Util          | classe + Util      |nome da classe maiúscula     |MatematicaUtil (MATEMATICA)                |

***