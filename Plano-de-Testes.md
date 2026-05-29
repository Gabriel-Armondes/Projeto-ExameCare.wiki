# Plano de Testes

Este plano descreve testes manuais recomendados para validar a versao atual do ExameCare.

## Ambiente de teste

- Node.js instalado.
- PostgreSQL rodando localmente.
- `.env` configurado.
- Dependencias instaladas com `npm install`.
- Migracoes aplicadas com `npm run prisma:migrate`.
- Aplicacao iniciada com `npm run dev`.

URLs:

```text
Front-end: http://localhost:5173
API: http://localhost:3000/api
```

## Checklist principal

### CT01 - Cadastro de usuario

**Dado** que o usuario esta na tela de cadastro  
**Quando** informa nome, e-mail, senha com no minimo 8 caracteres, confirmacao igual e aceita a LGPD  
**Entao** a conta deve ser criada e o painel deve ser exibido.

### CT02 - E-mail duplicado

**Dado** que ja existe uma conta cadastrada  
**Quando** o usuario tenta criar nova conta com o mesmo e-mail  
**Entao** a API deve bloquear o cadastro.

### CT03 - Login

**Dado** que existe uma conta cadastrada  
**Quando** o usuario informa e-mail e senha corretos  
**Entao** o sistema deve autenticar e abrir o painel.

### CT04 - Logout

**Dado** que o usuario esta autenticado  
**Quando** aciona Sair  
**Entao** a sessao deve ser encerrada e a tela de login deve aparecer.

### CT05 - Recuperacao de senha

**Dado** que existe uma conta cadastrada  
**Quando** o usuario solicita recuperacao de senha  
**Entao** a API deve gerar um link de redefinicao por e-mail ou imprimir o link no terminal quando SMTP nao estiver configurado.

### CT06 - Redefinicao de senha

**Dado** que o usuario acessou um link com `resetToken` valido  
**Quando** informa nova senha e confirmacao igual  
**Entao** a senha deve ser alterada e o usuario deve conseguir entrar com a nova senha.

### CT07 - Cadastro de idoso

**Dado** que o usuario esta autenticado  
**Quando** cadastra um idoso com nome e data de nascimento  
**Entao** o idoso deve aparecer na lista lateral.

### CT08 - Agendamento de exame

**Dado** que existe um idoso selecionado  
**Quando** o usuario agenda exame com data, tipo, especialidade e local  
**Entao** o exame deve aparecer em exames e resultados.

### CT09 - Resultado de exame

**Dado** que existe um exame  
**Quando** o usuario preenche nome/resumo do resultado  
**Entao** o contador de resultados deve ser atualizado.

### CT10 - Consulta

**Dado** que existe um idoso selecionado  
**Quando** o usuario cria consulta com medico, especialidade, data, tipo e local  
**Entao** a consulta deve aparecer no modulo Consultas.

### CT11 - Perfil

**Dado** que o usuario esta autenticado  
**Quando** altera tema, cor, fonte, telefone, cidade ou foto  
**Entao** as preferencias devem ser refletidas na interface.

### CT12 - Contador de notificacoes

**Dado** que existe exame/consulta proximo ou exame realizado sem resultado  
**Quando** o painel e exibido  
**Entao** o card Notificacoes deve mostrar um numero calculado para a pessoa selecionada.

### CT13 - Ativar notificacoes push

**Dado** que `VITE_VAPID_PUBLIC_KEY`, `VAPID_PUBLIC_KEY` e `VAPID_PRIVATE_KEY` estao configuradas  
**Quando** o usuario clica em Ativar notificacoes e permite no navegador  
**Entao** a inscricao deve ser enviada para a API e uma notificacao de teste deve ser disparada.

## Criterio de aceite

A entrega pode ser considerada pronta para apresentacao quando CT01 a CT13 passarem sem falhas impeditivas.

**Ultima atualizacao:** 29 de maio de 2026.
