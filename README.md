# Address Management API

### API de Gerenciamento de Endereços

**Java 21 | Spring Boot | REST API | Spring Data JPA | MySQL**

[English](#english) | [Português](#português) | [API Documentation](#api-documentation)

---

## English

### About the Project

This REST API was developed as the final project of the Java Backend Development course at SENAI.

The application provides address management functionalities through CRUD operations, integrating a Java and Spring Boot backend with a MySQL relational database.

The frontend consumes the public ViaCEP API to retrieve Brazilian address information based on postal codes (CEP). Users can review and manage this information through the backend API.

The project demonstrates practical knowledge of REST API development, systems integration, data persistence and relational database management.

### Main Features

- Address registration
- Address listing
- Address updates
- Address deletion
- MySQL database persistence
- REST API integration
- Frontend integration
- Database credentials configured through environment variables

### Technologies

| Technology | Purpose |
|---|---|
| Java 21 | Backend development |
| Spring Boot 4.1.0 | Application framework |
| Spring Web MVC | REST API development |
| Spring Data JPA | Data persistence |
| Hibernate | Object-relational mapping |
| MySQL | Relational database |
| Maven | Dependency management |
| Git and GitHub | Version control |

### Frontend Repository

[Address Management Frontend](https://github.com/Rodrigo-TL/Projeto_Final_JAVA-Front-End)

---

## Português

### Sobre o Projeto

Esta API REST foi desenvolvida como projeto final do curso de Desenvolvedor Java Backend do SENAI.

A aplicação permite o gerenciamento de endereços por meio de operações CRUD, integrando um backend desenvolvido em Java e Spring Boot a um banco de dados relacional MySQL.

O frontend realiza consultas à API pública ViaCEP para obter informações de endereços brasileiros a partir do Código de Endereçamento Postal (CEP). O usuário pode conferir e gerenciar essas informações por meio da API backend.

O projeto demonstra conhecimentos práticos em desenvolvimento de APIs REST, integração de sistemas, persistência de dados e gerenciamento de bancos de dados relacionais.

### Principais Funcionalidades

- Cadastro de endereços
- Listagem de endereços
- Atualização de endereços
- Exclusão de endereços
- Persistência de dados no MySQL
- Integração com APIs REST
- Integração com o frontend
- Configuração de credenciais por variáveis de ambiente

### Tecnologias Utilizadas

| Tecnologia | Finalidade |
|---|---|
| Java 21 | Desenvolvimento backend |
| Spring Boot 4.1.0 | Framework da aplicação |
| Spring Web MVC | Desenvolvimento de APIs REST |
| Spring Data JPA | Persistência de dados |
| Hibernate | Mapeamento objeto-relacional |
| MySQL | Banco de dados relacional |
| Maven | Gerenciamento de dependências |
| Git e GitHub | Controle de versão |

### Repositório Frontend

[Gerenciador de Endereços — Frontend](https://github.com/Rodrigo-TL/Projeto_Final_JAVA-Front-End)

---

## Application Architecture | Arquitetura da Aplicação

```mermaid
flowchart TD
    A[User / Usuário] --> B[Frontend]
    B --> C[ViaCEP API]
    C --> B
    B --> D[Spring Boot REST API]
    D --> E[EnderecoController]
    E --> F[EnderecoRepository]
    F --> G[Spring Data JPA / Hibernate]
    G --> H[(MySQL)]
```

The application separates the HTTP request handling, data model and database access responsibilities.

A aplicação separa as responsabilidades de recebimento das requisições HTTP, representação dos dados e acesso ao banco de dados.

### Project Structure | Estrutura do Projeto

```text
src/main/
├── java/com/example/projetofinaljavabackend/
│   ├── controller/
│   │   └── EnderecoController.java
│   ├── model/
│   │   └── Endereco.java
│   ├── repository/
│   │   └── EnderecoRepository.java
│   └── ProjetoFinalJavaBackendApplication.java
└── resources/
    └── application.properties
```

---

## Getting Started | Como Executar o Projeto

### Prerequisites | Pré-requisitos

- Java JDK 21
- MySQL
- Git
- Maven Wrapper (included in the repository)

### 1. Clone the Repository | Clonar o Repositório

```bash
git clone https://github.com/Rodrigo-TL/Projeto_Final_JAVA_Back-End.git
```

```bash
cd Projeto_Final_JAVA_Back-End
```

### 2. Database Setup | Configuração do Banco de Dados

Create the MySQL database.

Crie o banco de dados no MySQL.

```sql
CREATE DATABASE IF NOT EXISTS projeto_final;
```

### 3. Environment Variables | Variáveis de Ambiente

Configure the following environment variables before running the application.

Configure as seguintes variáveis de ambiente antes de executar a aplicação.

| Variable | Description | Descrição |
|---|---|---|
| SPRING_DATASOURCE_USERNAME | MySQL username | Usuário do MySQL |
| SPRING_DATASOURCE_PASSWORD | MySQL password | Senha do MySQL |

Database configuration in `application.properties`.

Configuração do banco de dados no arquivo `application.properties`.

```properties
spring.application.name=projeto-final-java-backend

spring.datasource.url=jdbc:mysql://localhost:3306/projeto_final?createDatabaseIfNotExist=true
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

> Database credentials must be configured locally and kept out of version control.

> As credenciais do banco de dados devem ser configuradas localmente e mantidas fora do controle de versão.

### 4. Run the Application | Executar a Aplicação

**Windows PowerShell**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS**

```bash
sh ./mvnw spring-boot:run
```

Alternatively, run the main application class using IntelliJ IDEA.

Alternativamente, execute a classe principal utilizando o IntelliJ IDEA.

```java
ProjetoFinalJavaBackendApplication.java
```

---

## API Documentation

### Base URL

```text
http://localhost:8080/api/enderecos
```

### REST Endpoints

| Method | Endpoint | English | Português |
|---|---|---|---|
| GET | `/api/enderecos` | List all addresses | Listar endereços |
| POST | `/api/enderecos` | Create an address | Cadastrar endereço |
| PUT | `/api/enderecos/{id}` | Update an address | Atualizar endereço |
| DELETE | `/api/enderecos/{id}` | Delete an address | Excluir endereço |

### POST — Create Address | Cadastrar Endereço

```http
POST /api/enderecos
Content-Type: application/json
```

```json
{
  "cep": "01001-000",
  "logradouro": "Praça da Sé",
  "bairro": "Sé",
  "localidade": "São Paulo",
  "uf": "SP"
}
```

### GET — List Addresses | Listar Endereços

```http
GET /api/enderecos
```

### PUT — Update Address | Atualizar Endereço

```http
PUT /api/enderecos/1
Content-Type: application/json
```

```json
{
  "cep": "01310-100",
  "logradouro": "Avenida Paulista",
  "bairro": "Bela Vista",
  "localidade": "São Paulo",
  "uf": "SP"
}
```

### DELETE — Delete Address | Excluir Endereço

```http
DELETE /api/enderecos/1
```

Replace the example ID with an existing record ID.

Substitua o ID de exemplo pelo identificador de um registro existente.

---

## External API Integration | Integração com API Externa

The frontend integrates with ViaCEP to retrieve address information based on Brazilian postal codes.

O frontend realiza a integração com o ViaCEP para consultar informações de endereços a partir de CEPs brasileiros.

**ViaCEP API**

```text
https://viacep.com.br/ws/{cep}/json/
```

**Example | Exemplo**

```text
https://viacep.com.br/ws/01001000/json/
```

[ViaCEP Documentation](https://viacep.com.br/)

---

## Roadmap | Melhorias Futuras

### Completed | Implementado

- [x] REST API development
- [x] CRUD operations
- [x] MySQL integration
- [x] Spring Data JPA persistence
- [x] Frontend integration
- [x] Environment variable configuration
- [x] Bilingual documentation

### Planned Improvements | Melhorias Planejadas

- [ ] Service layer implementation
- [ ] Data Transfer Objects (DTOs)
- [ ] Input validation with Bean Validation
- [ ] Centralized exception handling
- [ ] HTTP status code standardization
- [ ] Automated tests with JUnit and Mockito
- [ ] API documentation with Swagger and OpenAPI
- [ ] Database migrations with Flyway
- [ ] Docker containerization
- [ ] Authentication and authorization with Spring Security

---

## Author | Autor

**Rodrigo Leandro**

Systems Analysis and Development | Software Engineering Student

IT Project Management | Business Process Management | Systems Integration | Java Backend Development

Brasília, Brazil

[LinkedIn](https://www.linkedin.com/in/rodrigo-leandro021/)

[GitHub](https://github.com/Rodrigo-TL)
