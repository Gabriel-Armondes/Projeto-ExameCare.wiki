# Arquitetura do Sistema

## Visão geral

O ExameCare usa uma arquitetura em camadas, com front-end React/Vite, API REST em NestJS e persistência relacional via Prisma.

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

Diretório:

```text
apps/web
```

Responsabilidades:

- Renderizar telas de login, cadastro e recuperação de senha.
- Exibir painel de exames, resultados, consultas, idosos e perfil.
- Permitir personalização de perfil.
- Registrar service worker para notificações push.
- Enviar inscrição push para a API.
- Exibir contador de notificações por pessoa selecionada.

### API REST

Diretório:

```text
apps/api
```

Responsabilidades:

- Cadastro e login de usuários.
- Hash de senha com bcrypt.
- Emissão de JWT.
- Recuperação de senha por token.
- CRUD base de pacientes, exames e consultas.
- Upload/lógica de resultado de exame.
- Registro e teste de notificações push.

### Banco relacional

Diretório:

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

## Fluxo de autenticação

1. O familiar cria uma conta e aceita o consentimento LGPD.
2. A API salva a senha com hash bcrypt.
3. A API retorna um JWT.
4. O front-end salva a sessão localmente.
5. Rotas protegidas usam `Authorization: Bearer <token>`.

## Fluxo de recuperação de senha

1. O usuário informa o e-mail.
2. A API cria um token temporário.
3. A API envia e-mail via SMTP ou imprime o link no terminal quando SMTP não esta configurado.
4. O usuário acessa o link `?resetToken=...`.
5. O front-end exibe a tela de nova senha.
6. A API troca a senha e invalida o token.

## Fluxo de notificações push

1. O usuário clica em ativar notificações.
2. O navegador solicita permissão.
3. O service worker é registrado.
4. O navegador cria uma inscrição push usando `VITE_VAPID_PUBLIC_KEY`.
5. A inscrição é enviada para `/api/notifications/subscribe`.
6. A API salva a inscrição e pode enviar notificações via Web Push.

## Limitações atuais

- Algumas telas ainda usam dados demonstrativos locais para pacientes, exames e consultas.
- Nao há Swagger/OpenAPI configurado.
- Nao há jobs agendados para envio automatico de lembretes em 5 dias e 1 dia.
- Nao há modulo separado para clinicas/laboratorios.

**Última atualização:** 29 de maio de 2026.
