# Testes Unitários  

---

# Visão Geral  

Desenvolvimento de uma padronização para auxiliar a equipe de desenvolvimento na implementação de testes unitários. Utilizaremos o JUnit e o Mockito para a criação de testes unitários no back-end, e o Vitest para os testes unitários voltados ao front-end. Ademais, utilizaremos o Javadoc para documentar os métodos dos service, proporcionando uma melhor compreensão das funcionalidades. Também empregaremos o SonarQube para aprimorar a qualidade do código.  

---

# Configuração das Ferramentas  

## A configuração de teste para o spring-boot  

O Spring Boot oferece suporte nativo ao JUnit e ao Mockito, bibliotecas amplamente utilizadas para testes unitários e de integração em aplicações Java. Por isso, não é necessário realizar instalações adicionais dessas dependências, pois elas já estão incluídas automaticamente no projeto por meio do módulo spring-boot-starter-test.  

## A configuração de teste para o Vue  

Para realizar testes no Vue, utilizaremos o Vitest, uma ferramenta moderna e eficiente para testes unitários. Antes de começar, será necessário realizar algumas configurações no projeto, incluindo a instalação do Vitest. Vamos seguir os passos abaixo para configurá-lo corretamente.  

**npm**: (node package manager) gerenciador de pacotes do javaScript- mais informação sobre o npm.  

```bash
npm install -D vitest
```

**yarn**: gerenciador de pacotes do javaScript - mais informação sobre o yarn.  

```bash
yarn add -D vitest
```

**package.json**  

```json
{
  "scripts": {
    "test": "vitest"
  }
}
```

---

# Execução dos Testes  

## Spring boot  

Para rodar os teste localmente, como estamos utlizando o maven como ferramenta para gerenciamento de dependências  

para rodar os teste iremos utilizar o comando.  

**maven**: gerenciador de depêndencias do java - mais informação sobre o maven.  

```bash
mvn test
```

## Vue  

Para rodar os teste localmente no vue, podemos utilizar o comando do npm ou comando do yarn  

**npm**: (node package manager) gerenciador de pacotes do javaScript- mais informação sobre o npm.  

```bash
npm run test
```

**yarn**: gerenciador de pacotes do javaScript - mais informação sobre o yarn.  

```bash
yarn test
```

## Execução testes no pipeline  

Serão configurados jobs no GitHub Actions para automatizar a execução dos testes, tanto dos testes JUnit (back-end) quanto dos testes Vitest (front-end). Essa integração garantirá que os testes sejam executados automaticamente a cada pull request, assegurando a qualidade e a consistência do código em todo o ciclo de desenvolvimento.  

---

# Modelo de código de Teste  

## Nomenclatura para os testes unitários  

```
<metodo>_<condicao>_<expectativa>
```

Exemplo de nomenclatura para um caso de teste criado para o método getTaskCount:  

```java
@Test
@DisplayName("Should throw NoSuchElementException when no task status counts are found")
void getTaskCounteroupByStatusByUserIdAndProjectId_whenNoResults_shouldThrowException() {
    // Arrange
    when(tasksDataMarehouseRepository.getTaskCounteroupByStatusByUserIdAndProjectId(
        anyInt(), anyInt()))
        .thenReturn(Collections.emptyList());
    
    // Act & Assert
    assertThrows(NoSuchElementException.class, () ->
        statusService.getTaskCounteroupByStatusByUserIdAndProjectId(TEST_USER_ID, TEST_PROJECT_ID)
    });
    
    // Verify
    verify(tasksDataMarehouseRepository, times(1))
        .getTaskCounteroupByStatusByUserIdAndProjectId(TEST_USER_ID, TEST_PROJECT_ID);
}
```

## Modelo de corpo para os testes unitários  

**vue**  

corpo de um teste para o vue  

```javascript
//Corpo do test
import { assert, test } from 'vitest'// Importação da biblioteca viTest
import {sum} from '../src/paulinho'// Importação do método para realizar o teste 

test("descrição bem clara do que seria essa validação", () => {
    //Arrange  -> onde colocamos a parte onde adiciona os valores

    // Act -> Onde executa os métodos

    //Asserts -> onde realiza a validação de equidade    
}
```

**Spring-boot**  

corpo de um teste para o spring-boot  

```java
@Test
@Displayname("Descrição bem clara do test")                                                                                                                                       
void testoftest()
{
 //Arrange -> onde colocamos a parte onde adiciona os valores
 //Act -> Onde executa os mentodos
 //Asserts -> onde realiza a validação de equidade
}
```

---

# Boas práticas para criação de Testes  

## Boas práticas para criação dos testes no vue  

Para criar testes unitários no Vue, é essencial analisar qual seria o cenário ideal para testar um método.Portanto, durante o desenvolvimento da aplicação, é crucial que cada método seja projetado com uma única responsabilidade, seguindo o princípio do Single Responsibility Principle (SRP). Isso significa que um método deve focar em realizar apenas uma tarefa específica, evitando a sobrecarga de funcionalidades. Essa prática não só facilita a leitura e a manutenção do código, mas também simplifica a criação de testes unitários, já que cada método pode ser testado de forma isolada e precisa. Como resultado, garantimos um código mais limpo, modular e de fácil evolução  

⚠️ **Os testes unitários no front-end serão focados exclusivamente em métodos de validação e funcionalidades específicas, sem abranger testes de integração.** Isso significa que vamos testar cada função ou método de forma isolada, garantindo que eles funcionem corretamente em seu escopo individual.  

## Boas práticas para criação dos teste no spring-boot  

Para criar testes unitários no Spring, é essencial analisar qual seria o cenário ideal para testar um método.Portanto, durante o desenvolvimento da aplicação, é crucial que cada método seja projetado com uma única responsabilidade, seguindo o princípio do Single Responsibility Principle (SRP). Isso significa que um método deve focar em realizar apenas uma tarefa específica, evitando a sobrecarga de funcionalidades. Essa prática não só facilita a leitura e a manutenção do código, mas também simplifica a criação de testes unitários, já que cada método pode ser testado de forma isolada e precisa. Como resultado, garantimos um código mais limpo, modular e de fácil evolução  

⚠️ **Os testes unitários no Back-end serão focados exclusivamente em métodos de validação e funcionalidades específicas pertencentes ao Service, sem abranger testes de integração.** Isso significa que vamos testar cada função ou método de forma isolada, garantindo que eles funcionem corretamente em seu escopo individual.  

---

# Documentação dos métodos  

## JsDoc  

JSDoc é um sistema de documentação baseado em comentários especiais /** ... */ que descrevem funções, classes, parâmetros e tipos.  

```javascript
/**
 * Soma dois números
 * @param {number} a - Primeiro número
 * @param {number} b - Segundo número
 * @returns {number} Resultado da soma
 */
function soma(a, b) {
    return a + b;
}
```

## Java doc  

No padrão Javadoc, a documentação de um método segue uma estrutura clara e organizada para garantir que seja fácil de entender e manter. A ordem recomendada é:  

- **Descrição do método**: Comece com uma breve descrição do que o método faz. Essa descrição deve ser clara e concisa, explicando o propósito principal do método.  
- **Parâmetros**: Em seguida, documente cada parâmetro do método, indicando seu nome, tipo e uma breve explicação sobre sua finalidade. Use a tag @param para isso.  
- **Retorno**: Se o método retorna algum valor, documente o tipo de retorno e o que ele representa. Use a tag @return para descrever o valor retornado.  
- **Exceções (opcional)**: Caso o método lance exceções, documente-as usando a tag @throws ou @exception, indicando em quais situações elas podem ocorrer.  

Exemplo java doc  

```java
/**
 * This method calculates the sum of two numbers
 *
 * @param number1 is a number to perform the sum
 * @param number2 is a number to perform the sum
 * @return the sum of two numbers
 */
```

⚠️ **Caso o texto da descrição do teste acabe ficando muito grande**, pode utilizar a tag `<p>` para que assim haja quebra de linha  

Exemplo:  

```java
/**
 * Retrieves the count of tasks grouped by status for a specific user and project.
 * <p>
 * This method queries the data warehouse to get the number of tasks in each status
 * for the given user and project combination. Only the current version of tasks and statuses are considered.
 * </p>
 */
```

---

# Criando um novo teste  

## Explicando o passo a passo para criação de um test no vue  

1. **Navegue até a pasta de testes**: Acesse a pasta test do seu projeto front-end.  
2. **Crie um arquivo de teste**: Dentro da pasta test, crie um arquivo com o nome do arquivo que você deseja testar, seguido de .test.ts. Por exemplo: Se o método de soma está em sum.ts, o arquivo de teste pode ser chamado de sum.test.ts.  
3. **Importe o método a ser testado**: No arquivo sum.test.ts, importe o método de soma que você deseja testar. Por exemplo:  

```javascript
import {sum} from '../src/paulinho'
```

Tutorial completo sobre os principais métodos do Vitest para criar testes eficientes.  

## Explicando o passo a passo para criação de um test no Spring-boot  

1. **Navegue até a pasta de testes**: Acesse a pasta test do projeto spring-boot  
2. **Crie um arquivo de teste**: Dentro da pasta test, crie uma classe de teste relacionado a classe de service que você irá utilizar.  

Corpo do teste para exemplo  

```java
@Test
@DisplayName("Should throw NoSuchElementException when no task status counts are found")
void getTaskCountGroupByStatusByUserIdAndProjectId_whenNoResults_shouldThrowException() {
    // Arrange
    when(tasksDataWarehouseRepository.getTaskCountGroupByStatusByUserIdAndProjectId(
        anyInt(), anyInt()))
        .thenReturn(Collections.emptyList());

    // Act & Assert
    assertThrows(NoSuchElementException.class, () ->
        statusService.getTaskCountGroupByStatusByUserIdAndProjectId(TEST_USER_ID, TEST_PROJECT_ID)
    );
    
    // Verify
    verify(tasksDataWarehouseRepository, times(1))
        .getTaskCountGroupByStatusByUserIdAndProjectId(TEST_USER_ID, TEST_PROJECT_ID);
}
```

## Algumas annotations para ajudar na criação dos testes unitários  

- `@Test`: para marcamos o método que sera um teste automatizado.  
- `@DisplayName`: Utilizamos para detalhar mais sobre um teste.  
- `@Mock`: objeto que mocaremos  
- `@InjectMocks`: Classe que realizaremos os testes  
- `@ExtendWith(MockitoExtension.class)`: Utilizamos na classe de teste para utilizarmos os mocks.  
- `@Before`: É executado antes de todos os casos de test.  
- `@After`: É executado depois de todos os casos de test.  
- `@Ignores`: Teste é ignorado  
- `@BeforeClass`: É uma classe de teste que é executada antes de todas  
- `@AfterClass`: É uma classe de teste que é executada depois de todas  
- `@Test(time out = 500)`: É usado para colocar um timeout nos testes  
- `@Test(expected = illegal ArgumentException.class)`  

---

# Qualidade de código  

## SonarQube  

Implementação do SonarQube para realizar análise estática de código, com o objetivo de melhorar a qualidade do software, garantir a segurança da aplicação através da identificação de vulnerabilidades, eliminar bugs de forma proativa e manter a aderência às melhores práticas de desenvolvimento.  

---

# Quem vai corrigir o Test  

Quando um desenvolvedor quebra um teste durante o desenvolvimento, ele é responsável por corrigi-lo. Se, ao executar os testes, algum falhar, é dever do próprio dev identificar e resolver o problema antes de prosseguir com o código.