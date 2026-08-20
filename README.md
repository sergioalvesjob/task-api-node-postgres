# Task API - Node.js, Express, PostgreSQL 

API REST para gerenciamento de tarefas com autenticação de usuários.
Projeto de estudo/portifólio, parte da minha transição para desenvolvedor back-end.

> Projeto em desenvolvimento

## Tecnologias
- Node.js
- Express
- PostgreSQL (via Docker)
- Prisma ORM
- JWT Autenticação
- bcrypt (hash de senhas)
- Zod (Validação)

## Como Rodar localmente

### Pré-requisitos
- Node.js
- Docker

## Passos

1. Clone o repositório
```bash
git clone https://github.com/sergioalvesjob/task-api-node-postgres.git
cd task-api-node-postgres
```

2. Instale as dependências
```bash
npm install
```

3. Suba o banco de dados (PostgreSQL via Docker)
```bash
docker compose up -d
```

4. Rode o servidor em modo desenvolvimento
```bash
npm run dev
```

5. Acesse: `http://localhost:3000`

## Status do desenvolvimento

- [x] Setup do projeto (Node, Express, Docker)
- [x] PostgreSQL configurado via Docker
- [ ] Conexão com Prisma
- [ ] CRUD de tarefas
- [ ] Autenticação (JWT + bcrypt)
- [ ] Validação (Zod)
- [ ] Deploy

## Autor

Sergio Alves