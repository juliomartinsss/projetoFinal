# Primeira API - Spring Boot

Uma API REST simples desenvolvida com **Spring Boot 3.2.5** e **Java 21** para gerenciar dados de **Pessoas** e **Carros**.

## 🚀 Tecnologias

- **Spring Boot 3.2.5**
- **Java 21**
- **JPA/Hibernate**
- **H2 Database** (em memória)
- **Maven 3.9.11**

## 📋 Funcionalidades

### Pessoas
- ✅ Listar todas as pessoas
- ✅ Buscar pessoa por ID
- ✅ Criar nova pessoa
- ✅ Atualizar pessoa
- ✅ Deletar pessoa
- ✅ Validação de CPF duplicado

### Carros
- ✅ Listar todos os carros
- ✅ Buscar carro por ID
- ✅ Criar novo carro
- ✅ Atualizar carro
- ✅ Deletar carro

## 🔧 Como Executar

### Pré-requisitos
- Java 21+
- Maven 3.6+

### Passos

1. **Clone ou baixe o projeto**
   ```bash
   cd primeiraapi
   ```

2. **Compile o projeto**
   ```bash
   ./mvnw clean install
   ```

3. **Execute a aplicação**
   ```bash
   ./mvnw spring-boot:run
   ```

4. **A API estará disponível em**
   ```
   http://localhost:8080
   ```

5. **Acesse o console H2**
   ```
   http://localhost:8080/h2-console
   ```

## 📡 Endpoints

### Pessoas
| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/pessoas` | Listar todas |
| GET | `/api/pessoas/{id}` | Buscar por ID |
| POST | `/api/pessoas` | Criar nova |
| PUT | `/api/pessoas/{id}` | Atualizar |
| DELETE | `/api/pessoas/{id}` | Deletar |

### Carros
| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/carros` | Listar todos |
| GET | `/api/carros/{id}` | Buscar por ID |
| POST | `/api/carros` | Criar novo |
| PUT | `/api/carros/{id}` | Atualizar |
| DELETE | `/api/carros/{id}` | Deletar |

## 📝 Exemplo de Requisição

### POST - Criar Pessoa
```json
POST http://localhost:8080/api/pessoas
Content-Type: application/json

{
  "nome": "João Silva",
  "dataNascimento": "1990-05-15",
  "cpf": "12345678901",
  "telefone": "(84)99999-0000",
  "email": "joao@example.com"
}
```

### POST - Criar Carro
```json
POST http://localhost:8080/api/carros
Content-Type: application/json

{
  "marca": "Toyota",
  "modelo": "Corolla",
  "ano": 2023,
  "cor": "Preto",
  "placa": "ABC1234"
}
```

## 🏗️ Estrutura do Projeto

```
primeiraapi/
├── src/
│   ├── main/
│   │   ├── java/com/primeiraapi/
│   │   │   ├── PrimeiraapiApplication.java
│   │   │   ├── controller/
│   │   │   │   ├── TesteController.java
│   │   │   │   └── CarroController.java
│   │   │   ├── model/
│   │   │   │   ├── Pessoa.java
│   │   │   │   └── Carro.java
│   │   │   ├── repository/
│   │   │   │   ├── PessoaRepository.java
│   │   │   │   └── CarroRepository.java
│   │   │   ├── service/
│   │   │   │   ├── PessoaService.java
│   │   │   │   └── CarroService.java
│   │   │   └── exception/
│   │   │       └── ApiExceptionHandler.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/primeiroapi/
├── pom.xml
└── README.md
```

## 🛠️ Dependências Principais

- `spring-boot-starter-web` - API REST
- `spring-boot-starter-data-jpa` - ORM
- `spring-boot-starter-validation` - Validações
- `h2` - Banco de dados em memória
- `spring-boot-devtools` - Auto-reload

## 📄 Arquivo de Testes

Use o arquivo `src/teste.http` com extensões como REST Client (VSCode) ou Postman para testar os endpoints.

## ⚠️ Notas Importantes

- O banco de dados H2 é **em memória** - os dados serão perdidos ao reiniciar
- Para usar um banco de dados persistente (MySQL, PostgreSQL), atualize `application.properties`
- Validações estão ativadas via `@NotBlank`, `@Email`, etc.

## 📧 Contato

Para dúvidas ou sugestões sobre o projeto, abra uma issue.

---

**Desenvolvido com ❤️ usando Spring Boot**
"# projetoFinal" 
