# Arquitetura do Sistema

## Visao geral

O ExameCare usa uma arquitetura em camadas, com front-end React/Vite, API REST em NestJS e persistencia relacional via Prisma.

```text
Navegador
  |
  | React + Vite
  |
API REST NestJS
  |
Prisma ORM
  |
PostgreSQL / MySQL
```

## Componentes atuais

### Front-end

Diretorio:

```text
apps/web
```

Responsabilidades:

- Renderizar telas de login, cadastro e recuperacao de senha.
- Exibir painel de exames, resultados, consultas, idosos e perfil.
- Permitir personalizacao de perfil.
- Registrar service worker para notificacoes push.
- Enviar inscricao push para a API.
- Exibir contador de notificacoes por pessoa selecionada.

### API REST

Diretorio:

```text
apps/api
```

Responsabilidades:

- Cadastro e login de usuarios.
- Hash de senha com bcrypt.
- Emissao de JWT.
- Recuperacao de senha por token.
- CRUD base de pacientes, exames e consultas.
- Upload/logica de resultado de exame.
- Registro e teste de notificacoes push.

### Banco relacional

Diretorio:

```text
prisma
```

Principais entidades:

- `User`
- `Patient`
- `Exam`
- `Consultation`
- `PushSubscription`
- `AuthToken`

## Fluxo de autenticacao

1. O familiar cria uma conta e aceita o consentimento LGPD.
2. A API salva a senha com hash bcrypt.
3. A API retorna um JWT.
4. O front-end salva a sessao localmente.
5. Rotas protegidas usam `Authorization: Bearer <token>`.

## Fluxo de recuperacao de senha

1. O usuario informa o e-mail.
2. A API cria um token temporario.
3. A API envia e-mail via SMTP ou imprime o link no terminal quando SMTP nao esta configurado.
4. O usuario acessa o link `?resetToken=...`.
5. O front-end exibe a tela de nova senha.
6. A API troca a senha e invalida o token.

## Fluxo de notificacoes push

1. O usuario clica em ativar notificacoes.
2. O navegador solicita permissao.
3. O service worker e registrado.
4. O navegador cria uma inscricao push usando `VITE_VAPID_PUBLIC_KEY`.
5. A inscricao e enviada para `/api/notifications/subscribe`.
6. A API salva a inscricao e pode enviar notificacoes via Web Push.

## Limitacoes atuais

- Algumas telas ainda usam dados demonstrativos locais para pacientes, exames e consultas.
- Nao ha Swagger/OpenAPI configurado.
- Nao ha jobs agendados para envio automatico de lembretes em 5 dias e 1 dia.
- Nao ha modulo separado para clinicas/laboratorios.

**Ultima atualizacao:** 29 de maio de 2026.
