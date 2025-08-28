| [Home](home) | [**Escopo**](escopo) | [Processo](processo) | [Design/Mockups](design_mockups) | [Configuração](configuracao) | [Arquitetura](arquitetura) | [Gerência](gerencia) | [Código](codigo) | [BD](Banco de Dados) |  [Qualidade Testes](qualidade)  | [Frontend](frontend) | [Backend](backend)
| :----------: | :-------------------------------: | :------------------: | :--------------: | :--------------------------: | :--------------------: | :------------------------: | :--------------: | :---------------: | :--------------------: | :---------------: | :--------------------: |

# Guia de Estratégia de Testes 

## 1. Arquitetura e Organização de Testes

A estrutura do código de teste deve refletir a arquitetura do código de produção para garantir previsibilidade e fácil localização.

-   **Localização:** `src/test/java`
-   **Estrutura de Pacotes:** A estrutura de pacotes de teste **deve ser um espelho** da estrutura em `src/main/java`. Se uma classe de serviço reside em `.../modules/cidades/service/CidadeService.java`, seu teste correspondente deve residir em `.../modules/cidades/service/CidadeServiceTest.java`.

## 2. Ambiente de Teste e Isolação

Testes de integração (`@SpringBootTest`) requerem a inicialização do `ApplicationContext` e, frequentemente, de um banco de dados. Para garantir que os testes sejam determinísticos e isolados do ambiente de desenvolvimento, utilizamos um banco de dados em memória (H2).

A ativação deste ambiente é gerenciada pelo perfil `test` do Spring. A anotação `@ActiveProfiles("test")` é **mandatória** em todas as classes de teste que carregam o contexto Spring para assegurar a aplicação das configurações corretas.

```java
@SpringBootTest
@ActiveProfiles("test") // Assegura a ativação do perfil de teste e do banco de dados H2.
class NomeDoTesteDeIntegracao { ... }
```

## 3. Estratégias de Teste por Camada

### 3.1. Camada de Controller (Testes de Contrato da API)

-   **Objetivo:** Validar o contrato da API (endpoints, métodos HTTP, códigos de status, e a estrutura do payload JSON). Estes testes garantem que a "porta de entrada" da nossa aplicação se comporta como documentado, independentemente da lógica de negócio subjacente.
-   **Ferramentas:** `@WebMvcTest`, `MockMvc`, `@MockBean`.
-   **Escopo:** Focado estritamente na camada web. O `ApplicationContext` é parcialmente carregado, contendo apenas os beans relacionados ao MVC. As dependências de serviço são substituídas por mocks.
-   **Exemplo de Cenários:**
    -   `GET /cidades` retorna `200 OK` com um array de cidades.
    -   `GET /cidades/{id}` para um ID inexistente retorna `404 Not Found`.
    -   `POST /cidades` com um corpo inválido retorna `400 Bad Request`.

### 3.2. Camada de Service (Testes Unitários de Lógica de Negócio)

-   **Objetivo:** Validar as regras de negócio de forma isolada. Estes são os testes mais importantes para garantir a corretude da aplicação.
-   **Ferramentas:** JUnit 5 (`@ExtendWith(MockitoExtension.class)`), Mockito (`@Mock`, `@InjectMocks`).
-   **Escopo:** Testes de unidade puros, sem envolvimento do Spring. As dependências externas (ex: `Repository`) são mockadas para que o teste se concentre exclusivamente na lógica do serviço.
-   **Exemplo de Cenários:**
    -   Dado um CPF duplicado, o método `criarUsuario` deve lançar `CpfDuplicadoException`.
    -   Dado um ID inexistente, `buscarCidadePorId` deve lançar `RecursoNaoEncontradoException`.
    -   O método `calcularTotalPedido` deve retornar a soma correta dos itens.

### 3.3. Camada de Repository (Testes de Integração de Persistência)

-   **Objetivo:** Validar que o mapeamento JPA (`@Entity`) está correto e que as consultas (incluindo as customizadas com `@Query`) funcionam como esperado contra um banco de dados real.
-   **Ferramentas:** `@ActiveProfiles("test")`.
-   **Escopo:** Carrega o contexto de persistência e se conecta ao banco de dados H2. É um teste de integração focado na interação com o banco.
-   **Exemplo de Cenários:**
    -   Verificar se um `save()` persiste a entidade corretamente.
    -   Validar que uma consulta customizada `findByNomeContainingIgnoreCase` retorna os resultados esperados.

### 3.4. Camada de Model/Entidade (Testes de Validação de Dados)
-   **Objetivo:** Garantir a integridade do modelo de dados validando as restrições (`constraints`) definidas na entidade. Embora as entidades sejam frequentemente simples, testar suas validações previne a persistência de dados inconsistentes.
-   **Ferramentas:** JUnit 5, `jakarta.validation.Validator`.
-   **Escopo:** Testes de unidade puros que instanciam um validador padrão do Bean Validation.
-   **Exemplo de Cenários:**
    -   Uma entidade `Usuario` com um campo `email` nulo ou mal formatado deve falhar na validação.
    -   Um campo anotado com `@Size(min = 3)` deve falhar na validação se receber uma string de 2 caracteres.
    -   Um campo `@NotNull` deve falhar se for nulo.

## 4. Tabela de Estratégias

| Camada | Tipo de Teste | Foco | Ferramentas Chave | Velocidade |
| :--- | :--- | :--- | :--- | :--- |
| **Controller** | Integração Web | Contrato da API (HTTP/JSON) | `@WebMvcTest`, `MockMvc` | Rápida |
| **Service** | Unitário | Lógica e Regras de Negócio | JUnit 5, Mockito | Instantânea |
| **Repository** | Integração | Mapeamento e Consultas SQL/JPQL | `@DataJpaTest`, H2 | Lenta |

---
