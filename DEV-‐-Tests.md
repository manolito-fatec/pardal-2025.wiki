# Unit Tests

-----

# Overview

Development of a standardization to assist the development team in the implementation of unit tests. We will use JUnit and Mockito for creating unit tests in the back-end, and Vitest for unit tests aimed at the front-end. Furthermore, we will use Javadoc to document the service methods, providing a better understanding of the functionalities. We will also employ SonarQube to improve code quality.

-----

# Tools Configuration

## Test configuration for Spring Boot

Spring Boot offers native support for JUnit and Mockito, libraries widely used for unit and integration tests in Java applications. Therefore, no additional installations of these dependencies are necessary, as they are automatically included in the project through the `spring-boot-starter-test` module.

## Test configuration for Vue

To perform tests in Vue, we will use Vitest, a modern and efficient tool for unit tests. Before starting, it will be necessary to perform some configurations in the project, including the installation of Vitest. Let's follow the steps below to configure it correctly.

**npm**: (node package manager) JavaScript package manager - more information about npm.

```bash
npm install -D vitest
```

**yarn**: JavaScript package manager - more information about yarn.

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

-----

# Test Execution

## Spring Boot

To run tests locally, since we are using Maven as the dependency management tool, we will use the following command.

**maven**: Java dependency manager - more information about maven.

```bash
mvn test
```

## Vue

To run tests locally in Vue, we can use the npm command or the yarn command.

**npm**: (node package manager) JavaScript package manager - more information about npm.

```bash
npm run test
```

**yarn**: JavaScript package manager - more information about yarn.

```bash
yarn test
```

## Pipeline Test Execution

Jobs will be configured in GitHub Actions to automate test execution, for both JUnit tests (back-end) and Vitest tests (front-end). This integration will ensure that tests are executed automatically with every pull request, assuring code quality and consistency throughout the development cycle.

-----

# Test Code Model

## Naming for unit tests

```
<method>_<condition>_<expectation>
```

Example of naming for a test case created for the `getTaskCount` method:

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
    );
    
    // Verify
    verify(tasksDataMarehouseRepository, times(1))
        .getTaskCounteroupByStatusByUserIdAndProjectId(TEST_USER_ID, TEST_PROJECT_ID);
}
```

## Body model for unit tests

**Vue**

Test body for Vue

```javascript
//Test body
import { assert, test } from 'vitest'// Import of the viTest library
import {sum} from '../src/paulinho'// Import of the method to perform the test

test("very clear description of what this validation would be", () => {
    //Arrange -> where we place the part that adds the values

    // Act -> Where the methods are executed

    //Asserts -> where the equality validation is performed    
}
```

**Spring Boot**

Test body for Spring Boot

```java
@Test
@Displayname("Very clear description of the test")                                                                                                  
void testoftest()
{
 //Arrange -> where we place the part that adds the values
 //Act -> Where the methods are executed
 //Asserts -> where the equality validation is performed
}
```

-----

# Best Practices for Creating Tests

[Image of unit testing vs integration testing pyramid]

## Best practices for creating tests in Vue

To create unit tests in Vue, it is essential to analyze what the ideal scenario for testing a method would be. Therefore, during application development, it is crucial that each method is designed with a single responsibility, following the Single Responsibility Principle (SRP). This means that a method should focus on performing only one specific task, avoiding functionality overload. This practice not only facilitates reading and code maintenance but also simplifies the creation of unit tests, as each method can be tested in isolation and precisely. As a result, we ensure cleaner, modular, and easily evolvable code.

⚠️ **Unit tests in the front-end will be focused exclusively on validation methods and specific functionalities, without covering integration tests.** This means we will test each function or method in isolation, ensuring they work correctly within their individual scope.

## Best practices for creating tests in Spring Boot

To create unit tests in Spring, it is essential to analyze what the ideal scenario for testing a method would be. Therefore, during application development, it is crucial that each method is designed with a single responsibility, following the Single Responsibility Principle (SRP). This means that a method should focus on performing only one specific task, avoiding functionality overload. This practice not only facilitates reading and code maintenance but also simplifies the creation of unit tests, as each method can be tested in isolation and precisely. As a result, we ensure cleaner, modular, and easily evolvable code.

⚠️ **Unit tests in the Back-end will be focused exclusively on validation methods and specific functionalities belonging to the Service, without covering integration tests.** This means we will test each function or method in isolation, ensuring they work correctly within their individual scope.

-----

# Method Documentation

## JSDoc

JSDoc is a documentation system based on special comments `/** ... */` that describe functions, classes, parameters, and types.

```javascript
/**
 * Sums two numbers
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Result of the sum
 */
function soma(a, b) {
    return a + b;
}
```

## Javadoc

In the Javadoc standard, method documentation follows a clear and organized structure to ensure it is easy to understand and maintain. The recommended order is:

  - **Method description**: Start with a brief description of what the method does. This description should be clear and concise, explaining the main purpose of the method.
  - **Parameters**: Next, document each parameter of the method, indicating its name, type, and a brief explanation of its purpose. Use the `@param` tag for this.
  - **Return**: If the method returns a value, document the return type and what it represents. Use the `@return` tag to describe the returned value.
  - **Exceptions (optional)**: If the method throws exceptions, document them using the `@throws` or `@exception` tag, indicating in which situations they may occur.

Javadoc example

```java
/**
 * This method calculates the sum of two numbers
 *
 * @param number1 is a number to perform the sum
 * @param number2 is a number to perform the sum
 * @return the sum of two numbers
 */
```

⚠️ **If the test description text ends up being too large**, you can use the `<p>` tag to create a line break.

Example:

```java
/**
 * Retrieves the count of tasks grouped by status for a specific user and project.
 * <p>
 * This method queries the data warehouse to get the number of tasks in each status
 * for the given user and project combination. Only the current version of tasks and statuses are considered.
 * </p>
 */
```

-----

# Creating a New Test

## Explaining the step-by-step to create a test in Vue

1.  **Navigate to the test folder**: Access the `test` folder of your front-end project.
2.  **Create a test file**: Inside the `test` folder, create a file with the name of the file you want to test, followed by `.test.ts`. For example: If the sum method is in `sum.ts`, the test file can be called `sum.test.ts`.
3.  **Import the method to be tested**: In the `sum.test.ts` file, import the sum method you want to test. For example:

<!-- end list -->

```javascript
import {sum} from '../src/paulinho'
```

Full tutorial on the main Vitest methods to create efficient tests.

## Explaining the step-by-step to create a test in Spring Boot

1.  **Navigate to the test folder**: Access the `test` folder of the spring-boot project.
2.  **Create a test file**: Inside the `test` folder, create a test class related to the service class you will use.

Test body for example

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

## Some annotations to help in the creation of unit tests

  - `@Test`: to mark the method that will be an automated test.
  - `@DisplayName`: Used to detail more about a test.
  - `@Mock`: object that we will mock.
  - `@InjectMocks`: Class where we will perform the tests.
  - `@ExtendWith(MockitoExtension.class)`: Used in the test class to use mocks.
  - `@Before`: Executed before all test cases.
  - `@After`: Executed after all test cases.
  - `@Ignores`: Test is ignored.
  - `@BeforeClass`: It is a test class that is executed before all others.
  - `@AfterClass`: It is a test class that is executed after all others.
  - `@Test(time out = 500)`: Used to place a timeout on tests.
  - `@Test(expected = illegal ArgumentException.class)`

-----

# Code Quality

## SonarQube

Implementation of SonarQube to perform static code analysis, aiming to improve software quality, ensure application security by identifying vulnerabilities, eliminate bugs proactively, and maintain adherence to development best practices.

-----

# Who Fixes the Test

When a developer breaks a test during development, they are responsible for fixing it. If, when running the tests, any fail, it is the developer's own duty to identify and resolve the problem before proceeding with the code.