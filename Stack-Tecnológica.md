# Stack Tecnologica

## Stack atual

O ExameCare evoluiu de um MVP estatico para uma aplicacao web com front-end, API REST e banco relacional.

### Front-end

- React
- Vite
- JavaScript com JSX
- CSS responsivo
- Service Worker para notificacoes push
- `localStorage` apenas para preferencias e dados demonstrativos de interface

Diretorio principal:

```text
apps/web
```

### Back-end

- NestJS
- API REST JSON
- JWT para autenticacao
- bcrypt para hash de senha
- Nodemailer para recuperacao de senha por e-mail
- Web Push com VAPID para notificacoes reais

Diretorio principal:

```text
apps/api
```

### Banco de dados

- Prisma ORM
- PostgreSQL por padrao
- MySQL como alternativa mediante troca do provider no Prisma

Arquivos principais:

```text
prisma/schema.prisma
.env
```

## Recursos implementados

- Cadastro e login de responsavel.
- Recuperacao de senha por link enviado ao e-mail cadastrado.
- Cadastro e selecao de idosos.
- Agendamento e acompanhamento de exames.
- Registro de resultados de exames.
- Modulo de consultas.
- Perfil personalizavel.
- Contador de notificacoes por pessoa selecionada.
- Notificacoes push reais no navegador com VAPID.

## Como executar

Instale dependencias:

```bash
npm install
```

Configure ambiente:

```bat
copy .env.example .env
```

Execute migracoes:

```bash
npm run prisma:migrate
```

Inicie front-end e API:

```bash
npm run dev
```

URLs padrao:

```text
Front-end: http://localhost:5173
API: http://localhost:3000/api
```

**Ultima atualizacao:** 29 de maio de 2026.
