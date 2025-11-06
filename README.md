# 📝 Lista de Tarefas Full-Stack (Spring Boot & Vue.js)

Este é um projeto completo de uma aplicação "To-Do List" (Lista de Tarefas) que demonstra a integração entre um backend Java com **Spring Boot** e um frontend reativo com **Vue.js 3**.

O foco do projeto é a criação de uma API REST seguindo boas práticas (camadas de Serviço, Repositório e Controller), a comunicação segura entre diferentes portas (CORS) e um frontend desacoplado que consome essa API.

---

## 🛠️ Tecnologias Utilizadas

O projeto é dividido em duas partes principais:

### 🖥️ Backend (Pasta: `/backend`)
* **Java 21**
* **Spring Boot 3**: Framework principal para a criação da API.
* **Spring Data JPA**: Para persistência de dados de forma simplificada.
* **Maven**: Gerenciador de dependências.
* **H2 Database**: Banco de dados em memória, ideal para desenvolvimento e testes.
* **Lombok**: Para reduzir código boilerplate (getters, setters, etc.).

### 🎨 Frontend (Pasta: `/frontend`)
* **Vue.js 3**: Framework JavaScript reativo (usando Composition API e `<script setup>`).
* **Vite**: Ferramenta de build e servidor de desenvolvimento local ultrarrápido.
* **JavaScript (ES6+)**
* **Axios**: Cliente HTTP para consumir a API REST do backend.
* **ESLint & Prettier**: Para garantir a qualidade e a padronização do código.

---

## 🚀 Como Executar o Aplicativo

Para rodar o projeto completo, você precisará de dois terminais: um para o backend e outro para o frontend.

### Pré-requisitos
* [Java JDK 21](https://www.oracle.com/java/technologies/downloads/) (ou superior)
* [Apache Maven](https://maven.apache.org/download.cgi)
* [Node.js (LTS)](https://nodejs.org/en/) (que inclui o `npm`)

---

### 1. Executando o Backend (Spring Boot)

1.  Abra seu primeiro terminal e navegue até a pasta do backend:
    ```bash
    cd projeto-listatarefas_spring_vue_cors/backend
    ```

2.  Execute a aplicação Spring Boot usando o Maven:
    ```bash
    mvn spring-boot:run
    ```

3.  O servidor backend estará em execução em: `http://localhost:8088/api`

> **Nota:** Você pode acessar o console do banco de dados H2 em: `http://localhost:8088/api/h2-console`.
> Use a URL JDBC: `jdbc:h2:mem:tarefasdb`

---

### 2. Executando o Frontend (Vue.js)

1.  Abra um **novo terminal** (mantenha o primeiro rodando o backend).

2.  Navegue até a pasta do frontend:
    ```bash
    cd projeto-listatarefas_spring_vue_cors/frontend
    ```

3.  Instale as dependências do projeto (só é necessário na primeira vez):
    ```bash
    npm install
    ```

4.  Inicie o servidor de desenvolvimento do Vite:
    ```bash
    npm run dev
    ```

5.  A aplicação frontend estará disponível em: `http://localhost:5173`

**Pronto!** Agora basta abrir `http://localhost:5173` no seu navegador para usar a aplicação.

---

## 🐞 Diário de Erros (Troubleshooting)

Durante o desenvolvimento, alguns erros comuns na integração front-back foram observados e resolvidos.

### 1. Erro: Falha de Conexão (Porta Incorreta)

* **Sintoma:** O frontend exibia a mensagem "Falha ao carregar tarefas" e o console do navegador mostrava um erro de rede (ex: `ERR_CONNECTION_REFUSED`).
* **Observação:** O backend foi configurado para rodar na porta `8088` (em `application.properties`), mas o frontend (`tarefaService.js`) estava tentando fazer chamadas para a porta `8080`.
* **Solução:** Corrigir a `baseURL` no arquivo de serviço do frontend.

    **Arquivo:** `frontend/src/services/tarefaService.js`
    ```javascript
    // ANTES (Incorreto)
    const apiClient = axios.create({
      baseURL: "http://localhost:8080/api", 
    });

    // DEPOIS (Correto)
    const apiClient = axios.create({
      baseURL: "http://localhost:8088/api", // Porta corrigida
    });
    ```

### 2. Erro: Bloqueio por Política de CORS

* **Sintoma:** Mesmo com a porta correta, o navegador bloqueava a requisição com um erro no console similar a: `Access to XMLHttpRequest at 'http://localhost:8088/api/tarefas' from origin 'http://localhost:5173' has been blocked by CORS policy...`
* **Observação:** O navegador, por segurança, impede que um domínio (`localhost:5173`) faça requisições para outro (`localhost:8088`), a menos que o servidor (`8088`) autorize explicitamente.
* **Solução:** Criar uma classe de configuração global de CORS no backend Spring Boot.

    **Arquivo:** `backend/src/main/java/br/com/tarefas/api/config/WebConfig.java`
    ```java
    @Configuration
    public class WebConfig implements WebMvcConfigurer {

        @Override
        public void addCorsMappings(CorsRegistry registry) {
            registry.addMapping("/**") // Aplica a todos os endpoints
                .allowedOrigins("http://localhost:5173") // Permite o frontend
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true);
        }
    }
    ```

### 3. Erro: `404 Not Found` (Duplicação de Rota)

* **Sintoma:** O erro de CORS desapareceu, mas todas as requisições à API retornavam `404 Not Found`.
* **Observação:** O problema era uma duplicidade no caminho da URL.
    1.  No `application.properties`, definimos um prefixo global: `server.servlet.context-path=/api`
    2.  No `TarefaController.java`, o mapeamento também tinha `/api`: `@RequestMapping("/api/tarefas")`
    * **Resultado:** O Spring combinou os dois, e o endpoint real ficou: `/api/api/tarefas`.
* **Solução:** Remover o prefixo `/api` do Controller, deixando apenas o prefixo global do `application.properties` fazer esse trabalho.

    **Arquivo:** `backend/src/main/java/br/com/tarefas/api/controller/TarefaController.java`
    ```java
    // ANTES (Incorreto)
    @RestController
    @RequestMapping("/api/tarefas") // <-- /api duplicado
    public class TarefaController { /* ... */ }

    // DEPOIS (Correto)
    @RestController
    @RequestMapping("/tarefas") // <-- Correção: /api removido
    public class TarefaController { /* ... */ }
    ```
