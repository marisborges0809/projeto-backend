# 🚀 API de Usuários com Node.js, Sequelize e JWT

Este projeto é uma API RESTful desenvolvida com **Node.js**, utilizando **Express**, **Sequelize** e autenticação com **JWT**. A aplicação permite o gerenciamento de usuários com operações completas de CRUD e autenticação segura.

---

## 📌 Funcionalidades

* ✅ Cadastro de usuários
* ✅ Login com geração de token JWT
* ✅ Autenticação protegida
* ✅ CRUD completo de usuários
* ✅ Integração com banco de dados (PostgreSQL - Supabase)
* ✅ Documentação com Swagger

---

## 🛠️ Tecnologias utilizadas

* Node.js
* Express
* Sequelize
* PostgreSQL
* JWT (jsonwebtoken)
* Bcrypt
* Swagger (swagger-ui-express, swagger-jsdoc)
* Dotenv

---

## 📂 Estrutura do projeto

```
src/
 ├── config/
 ├── controllers/
 ├── models/
 ├── routes/
 ├── middlewares/
 └── server.js
```

---

## ⚙️ Configuração do ambiente

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repo.git
cd seu-repo
```

---

### 2. Instale as dependências

```bash
npm install
```

---

### 3. Configure o arquivo `.env`

Crie um arquivo `.env` na raiz do projeto:

```env
PORT=3001
DB_URL=postgres://USER:PASSWORD@HOST:PORT/DATABASE
JWT_SECRET=sua_chave_secreta
```

---

## ▶️ Executando o projeto

### Modo desenvolvimento:

```bash
npm run dev
```

### Modo produção:

```bash
npm start
```

---

## 🌐 Acesso à aplicação

* Servidor:

```
http://localhost:3001
```

* Documentação Swagger:

```
http://localhost:3001/api-docs
```

---

## 🔐 Autenticação

A autenticação é feita via **JWT**. Após o login, utilize o token nas requisições protegidas:

```
Authorization: Bearer SEU_TOKEN
```

---

## 📬 Rotas principais

| Método | Rota       | Descrição         |
| ------ | ---------- | ----------------- |
| POST   | /login     | Autentica usuário |
| POST   | /users     | Cria usuário      |
| GET    | /users     | Lista usuários    |
| GET    | /users/:id | Busca usuário     |
| PUT    | /users/:id | Atualiza usuário  |
| DELETE | /users/:id | Deleta usuário    |

---

## 🧠 Aprendizados

Este projeto aborda conceitos importantes como:

* Arquitetura de APIs REST
* Autenticação e segurança com JWT
* ORM com Sequelize
* Boas práticas com variáveis de ambiente
* Documentação de API com Swagger

---

## 👩‍💻 Autor(a)

Desenvolvido por Mariana Borges no curso FULL STACK - GERAÇÃO TECH