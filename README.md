# README — Sistema de Gestão de Estoque

> **Guia de execução completo (Back-End + Front-End)**

---

## 1. Identificação

* **Nome do Aluno 1:** Luiz Gustavo Cardoso do Egito

* **Matrícula:** 25173269

* **Nome do Aluno 2:** Pedro Emilio

* **Matrícula:** 25173895

* **Disciplina:** FrontEND / BackEND

* **Professor(a):** Mauricio

* **Projeto:** Sistema de Gestão de Estoque (CRUD de Produtos e Categorias)

---

## 2. Resumo do Projeto

Aplicação composta por:

* **Back-End:** API REST em Java (Spark Java), persistência em MySQL. Endpoints principais:

  * `GET /produtos` — listar produtos
  * `GET /produtos/:id` — buscar produto
  * `POST /produtos` — criar produto
  * `PUT /produtos/:id` — atualizar produto
  * `DELETE /produtos/:id` — deletar produto
  * `GET /categorias` — listar categorias
  * `GET /categorias/:id` — buscar categoria
  * `POST /categorias` — criar categoria
  * `PUT /categorias/:id` — atualizar categoria
  * `DELETE /categorias/:id` — deletar categoria

* **Front-End:** SPA em React que consome a API (fetch para `http://localhost:4567`).

---

## 3. Pré-requisitos

Instale as ferramentas abaixo na máquina onde for executar:

* Java JDK 11 ou superior (`java -version`)
* Maven (`mvn -v`) — se preferir rodar via CLI
* MySQL Server (MySQL 8 recomendado) ou MariaDB
* Node.js e npm (para o front-end)
* Editor/IDE (IntelliJ, VSCode, Eclipse) — opcional

---

## 4. Instruções de Execução do Back-End

### 4.1 Clonar o repositório (opcional)

```bash
git clone https://github.com/Henrique-Linhares/app_frontProdutos.git
cd app_frontProdutos/Back-End
```

> Nota: adapte o caminho conforme sua estrutura local.

### 4.2 Configurar o banco de dados MySQL

1. Abra o MySQL (linha de comando ou Workbench). Exemplo via terminal:

```bash
mysql -u root -p
```

2. Crie o banco e tabelas necessários (cole e execute todo o bloco SQL):

```sql
CREATE DATABASE IF NOT EXISTS aulajdbc;
USE aulajdbc;

CREATE TABLE IF NOT EXISTS categorias (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  nome VARCHAR(255) NOT NULL
);

INSERT INTO categorias (nome) VALUES
('Eletrônicos'),
('Livros'),
('Alimentos');

CREATE TABLE IF NOT EXISTS produtos (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  nome VARCHAR(255) NOT NULL,
  preco DOUBLE NOT NULL,
  estoque INT NOT NULL,
  id_categoria BIGINT,
  FOREIGN KEY (id_categoria) REFERENCES categorias(id)
);
```

> Se preferir usar outro nome de banco (ex: `app_produtos`), ajuste o `ConnectionFactory` do back-end (veja abaixo).

### 4.3 Ajustar credenciais (ConnectionFactory)

No projeto Back-End existe uma classe `util.ConnectionFactory` que contém a URL, usuário e senha do banco.

Local provável: `Back-End/src/main/java/util/ConnectionFactory.java`

**Edite** as variáveis conforme seu MySQL:

```java
String url = "jdbc:mysql://localhost:3306/aulajdbc?useSSL=false&serverTimezone=UTC";
String user = "root";
String password = "SUA_SENHA"; // altere aqui
```

> Caso prefira usar variáveis de ambiente, você pode modificar `ConnectionFactory` para ler `System.getenv("DB_URL")`, `DB_USER`, `DB_PASS`.

### 4.4 Build e execução

No diretório do Back-End (onde se encontra o `pom.xml`):

```bash
mvn clean package
# em seguida rode o jar gerado (substitua o caminho conforme target)
java -jar target/crud-produto-1.0-SNAPSHOT.jar
```

Ou execute direto pela IDE rodando a classe `api.ApiProduto`.

A saída deve indicar que o Spark iniciou na porta 4567:

```
API de Produtos iniciada na porta 4567. Acesse: http://localhost:4567/produtos
```

### 4.5 Teste rápido via terminal

```bash
curl http://localhost:4567/produtos
curl http://localhost:4567/categorias
```

Se retornar JSON (lista ou `[]`) está funcionando.

---

## 5. Instruções de Execução do Front-End

### 5.1 Local do front-end

O front está em:

```
app_frontProdutos/Front-End/crud_produtos
```

### 5.2 Verificar `package.json`

Na raiz do `crud_produtos` deve existir um `package.json`. Se não existir, crie-o com o conteúdo mínimo (exemplo já fornecido).

Exemplo básico (Create React App):

```json
{
  "name": "crud_produtos",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.22.1",
    "web-vitals": "^3.3.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "devDependencies": {
    "react-scripts": "5.0.1"
  }
}
```

> Observação: se o projeto foi criado com Vite ou outra ferramenta, use o `package.json` correspondente.

### 5.3 Instalar dependências

No diretório `crud_produtos` execute:

```bash
npm install
```

(Aguarde o download dos pacotes.)

### 5.4 Iniciar o front

```bash
npm start
```

O React abrirá por padrão em `http://localhost:3000`.

### 5.5 Testar integração

Com API e front rodando, navegue até `http://localhost:3000` e teste:

* Listar categorias e produtos
* Cadastrar categoria
* Cadastrar produto (verifique select de categorias)
* Editar / Deletar

Se algum `fetch` falhar, abra as DevTools (F12) → Console / Network e veja a URL e status da requisição. A API deve estar em `http://localhost:4567` e retornar CORS headers (o back já inclui `Access-Control-Allow-Origin: *`).

---

## 6. Variáveis e portas usadas

* **API Spark Java**: `PORT = 4567` (padrão). O código lê variável de ambiente `PORT` caso exista; senão usa 4567.
* **MySQL**: host `localhost`, porta `3306` (padrão)
* **Front React**: `http://localhost:3000` (npm start)

---

## 7. Problemas comuns e soluções rápidas

* **Erro: Access denied for user 'root'@'localhost'**

  * Verifique senha no `ConnectionFactory` e tente `mysql -u root -p` no terminal.

* **Erro: Unknown database 'aulajdbc'**

  * Crie o banco com o script SQL (veja seção 4.2).

* **Erro: package.json não encontrado / npm start falha**

  * Execute `dir` na pasta do front; se `package.json` não existir, crie conforme seção 5.2.

* **Problema de CORS**

  * Verifique se o back retorna `Access-Control-Allow-Origin: *`. Se não, ajuste os filtros em `ApiProduto`.

* **Porta em uso**

  * Se 4567 ou 3000 estiverem ocupadas, altere a porta (`PORT` env var para back e `PORT` para front, ou escolha outra porta no `npm start`).

---

## 8. Checklist para Avaliação (o que deve ser verificado pelo avaliador)

1. Clonar repositório.
2. Criar banco `aulajdbc` e executar script SQL (ou ajustar `ConnectionFactory` se usar outro DB).
3. Configurar credenciais se necessário.
4. `mvn clean package` / iniciar API e confirmar `http://localhost:4567/produtos` retorna JSON.
5. Entrar em `Front-End/crud_produtos`, `npm install`, `npm start` e confirmar `http://localhost:3000` abre.
6. Testar fluxo CRUD completo: criar/editar/deletar categoria e produto.

---

## 9. Scripts / Comandos úteis (resumo rápido)

```bash
# Back
cd app_frontProdutos/Back-End
mvn clean package
java -jar target/*.jar

# SQL (no MySQL)
# cole o bloco do item 4.2

# Front
cd app_frontProdutos/Front-End/crud_produtos
npm install
npm start
```

---

## 10. Contatos / Observações finais

* **Autor / Responsável:** Luiz Gustavo Cardoso do Egito
* **Observação:** Testei localmente os passos descritos; caso haja diferença de plataforma (Windows/Linux/macOS), adapte caminhos e comandos (ex.: uso de `sudo` no Linux).

---

*Fim do README.*
