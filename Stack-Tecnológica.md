# Stack Tecnológica

## Stack atual

O ExameCare evoluiu de um MVP estático para uma aplicação web com front-end, API REST e banco relacional.

### Front-end

- React
- Vite
- JavaScript com JSX
- CSS responsivo
- Service Worker para notificações push
- `localStorage` apenas para preferências e dados demonstrativos de interface

Diretório principal:

```text
apps/web
```

### Back-end

- NestJS
- API REST JSON
- JWT para autenticação
- bcrypt para hash de senha
- Nodemailer para recuperação de senha por e-mail
- Web Push com VAPID para notificações reais

Diretório principal:

```text
apps/api
```

### Banco de dados

- Prisma ORM
- PostgreSQL por padrão
- MySQL como alternativa mediante troca do provider no Prisma

Arquivos principais:

```text
prisma/schema.prisma
.env
```

## Recursos implementados

- Cadastro e login de responsável.
- Recuperação de senha por link enviado ao e-mail cadastrado.
- Cadastro e seleção de idosos.
- Agendamento e acompanhamento de exames.
- Registro de resultados de exames.
- Módulo de consultas.
- Perfil personalizável.
- Contador de notificações por pessoa selecionada.
- Notificações push reais no navegador com VAPID.

## Como executar

Instale dependências:

```bash
npm install
```

Configure ambiente:

```bat
copy .env.example .env
```

Execute migrações:

```bash
npm run prisma:migrate
```

Inicie front-end e API:

```bash
npm run dev
```

URLs padrão:

```text
Front-end: http://localhost:5173
API: http://localhost:3000/api
```

**Última atualização:** 29 de maio de 2026.
