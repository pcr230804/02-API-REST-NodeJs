# 02-api-rest-nodejs

Este projeto é uma API RESTful desenvolvida com Node.js, criada como um projeto de estudo a partir do conteúdo da Rocketseat, utilizando o framework Fastify, para gerenciar transações financeiras (crédito e débito). Ele oferece funcionalidades para criar, listar, detalhar e sumarizar transações, com um sistema de gerenciamento de sessão baseado em cookies para associar as transações a usuários específicos.

## Funcionalidades

- **Criação de Transações:** Permite registrar novas transações, especificando título, valor e tipo (crédito ou débito).
- **Listagem de Transações:** Exibe todas as transações associadas à sessão do usuário.
- **Visualização de Transação Única:** Detalha uma transação específica pelo seu ID.
- **Resumo de Transações:** Fornece um resumo do valor total (saldo) das transações da sessão.
- **Gerenciamento de Sessão:** Utiliza cookies para identificar e manter a sessão do usuário, garantindo que as transações sejam isoladas por sessão. Um `sessionId` é gerado automaticamente se não estiver presente.
- **Middleware de Autenticação Simples:** Um middleware verifica a existência do `sessionId` para rotas protegidas, garantindo que apenas sessões autorizadas possam acessar determinadas funcionalidades.

## Tecnologias Utilizadas

- **Node.js:** Ambiente de execução JavaScript.
- **Fastify:** Framework web rápido e de baixo overhead para Node.js.
- **Knex.js:** Construtor de queries SQL para interagir com o banco de dados.
- **SQLite3:** Banco de dados padrão para desenvolvimento.
- **PostgreSQL:** Banco de dados para produção (configurável).
- **TypeScript:** Linguagem de programação que adiciona tipagem estática ao JavaScript.
- **Zod:** Biblioteca para validação de esquemas de dados.
- **Vitest:** Framework de testes unitários.
- **Supertest:** Biblioteca para testar APIs HTTP.
- **Dotenv:** Para carregamento de variáveis de ambiente.
- **@fastify/cookie:** Plugin para Fastify que adiciona suporte a cookies.

## Como Rodar o Projeto

1.  **Instale as dependências:**
    ```bash
    npm install
    ```

2.  **Configure as variáveis de ambiente:**
    Crie um arquivo `.env` na raiz do projeto com base no `.env.example`.

3.  **Execute as migrations do banco de dados:**
    ```bash
    npm run knex migrate:latest
    ```

4.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```

    A API estará disponível em `http://localhost:3333`.

## Testes

Para executar os testes do projeto:
```bash
npm test
```