# Plano de Testes

Este plano descreve testes manuais recomendados para validar a versão atual do ExameCare.

## Ambiente de teste

- Node.js instalado.
- PostgreSQL rodando localmente.
- `.env` configurado.
- Dependências instaladas com `npm install`.
- Migrações aplicadas com `npm run prisma:migrate`.
- Aplicação iniciada com `npm run dev`.

URLs:

```text
Front-end: http://localhost:5173
API: http://localhost:3000/api
```

## Checklist principal

### CT01 - Cadastro de usuário

**Dado** que o usuário está na tela de cadastro  
**Quando** informa nome, e-mail, senha com no mínimo 8 caracteres, confirmação igual e aceita a LGPD  
**Então** a conta deve ser criada e o painel deve ser exibido.

### CT02 - E-mail duplicado

**Dado** que já existe uma conta cadastrada  
**Quando** o usuário tenta criar nova conta com o mesmo e-mail  
**Então** a API deve bloquear o cadastro.

### CT03 - Login

**Dado** que existe uma conta cadastrada  
**Quando** o usuário informa e-mail e senha corretos  
**Então** o sistema deve autenticar e abrir o painel.

### CT04 - Logout

**Dado** que o usuário está autenticado  
**Quando** aciona Sair  
**Então** a sessão deve ser encerrada e a tela de login deve aparecer.

### CT05 - Recuperação de senha

**Dado** que existe uma conta cadastrada  
**Quando** o usuário solicita recuperação de senha  
**Então** a API deve gerar um link de redefinição por e-mail ou imprimir o link no terminal quando SMTP não estiver configurado.

### CT06 - Redefinição de senha

**Dado** que o usuário acessou um link com `resetToken` válido  
**Quando** informa nova senha e confirmação igual  
**Então** a senha deve ser alterada e o usuário deve conseguir entrar com a nova senha.

### CT07 - Cadastro de idoso

**Dado** que o usuário esta autenticado  
**Quando** cadastra um idoso com nome e data de nascimento  
**Então** o idoso deve aparecer na lista lateral.

### CT08 - Agendamento de exame

**Dado** que existe um idoso selecionado  
**Quando** o usuário agenda exame com data, tipo, especialidade e local  
**Então** o exame deve aparecer em exames e resultados.

### CT09 - Resultado de exame

**Dado** que existe um exame  
**Quando** o usuário preenche nome/resumo do resultado  
**Então** o contador de resultados deve ser atualizado.

### CT10 - Consulta

**Dado** que existe um idoso selecionado  
**Quando** o usuário cria consulta com médico, especialidade, data, tipo e local  
**Então** a consulta deve aparecer no modulo Consultas.

### CT11 - Perfil

**Dado** que o usuário está autenticado  
**Quando** altera tema, cor, fonte, telefone, cidade ou foto  
**Então** as preferências devem ser refletidas na interface.

### CT12 - Contador de notificações

**Dado** que existe exame/consulta próximo ou exame realizado sem resultado  
**Quando** o painel é exibido  
**Então** o card Notificações deve mostrar um número calculado para a pessoa selecionada.

### CT13 - Ativar notificações push

**Dado** que `VITE_VAPID_PUBLIC_KEY`, `VAPID_PUBLIC_KEY` e `VAPID_PRIVATE_KEY` estão configuradas  
**Quando** o usuário clica em Ativar notificações e permite no navegador  
**Então** a inscrição deve ser enviada para a API e uma notificação de teste deve ser disparada.

**Última atualização:** 29 de maio de 2026.
