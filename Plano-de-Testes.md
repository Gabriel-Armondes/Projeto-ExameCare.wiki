# Plano de Testes

Este plano descreve os testes manuais recomendados para validar o MVP atual do ExameCare.

## Ambiente de teste

- Navegador moderno: Chrome, Edge, Firefox ou Safari.
- Execução direta por `index.html` ou servidor local com `python -m http.server 5173`.
- Dados armazenados no navegador via `localStorage`.

## Checklist principal

### CT01 - Cadastro de usuário
**Dado** que o usuário está na tela de cadastro  
**Quando** informa nome, e-mail, perfil, senha forte, confirmação exatamente igual e aceita o consentimento  
**Então** a conta deve ser criada e o painel principal deve ser exibido.

### CT01.1 - Senha fraca
**Dado** que o usuário está na tela de cadastro  
**Quando** informa senha sem maiúscula, minúscula, número, símbolo ou 10 caracteres  
**Então** o sistema deve bloquear o cadastro.

### CT02 - E-mail duplicado
**Dado** que já existe uma conta cadastrada  
**Quando** o usuário tenta criar nova conta com o mesmo e-mail  
**Então** o sistema deve impedir o cadastro e exibir mensagem de erro.

### CT03 - Login
**Dado** que existe uma conta cadastrada  
**Quando** o usuário informa e-mail e senha corretos  
**Então** o sistema deve autenticar e abrir o painel.

### CT04 - Logout
**Dado** que o usuário está autenticado  
**Quando** aciona a opção de sair  
**Então** a sessão deve ser encerrada e a tela de login deve aparecer.

### CT05 - Cadastro de idoso
**Dado** que o usuário está autenticado  
**Quando** cadastra um idoso com nome e data de nascimento  
**Então** o idoso deve aparecer na lista lateral.

### CT06 - Edição de idoso
**Dado** que existe um idoso cadastrado  
**Quando** o usuário edita nome, data ou CPF  
**Então** os dados atualizados devem aparecer no painel.

### CT07 - Exclusão de idoso
**Dado** que existe um idoso cadastrado  
**Quando** o usuário confirma a exclusão  
**Então** o idoso e seus exames vinculados devem ser removidos.

### CT08 - Agendamento de exame
**Dado** que existe um idoso cadastrado  
**Quando** o usuário agenda exame com data futura no formato `00/00/0000`, tipo, especialidade e local  
**Então** o exame deve ser salvo com status `Agendado`.

### CT09 - Validação de campos obrigatórios
**Dado** que o usuário está agendando um exame  
**Quando** deixa data, tipo, especialidade ou local em branco  
**Então** o sistema deve impedir o salvamento.

### CT10 - Validação de data futura
**Dado** que o usuário está agendando ou editando um exame  
**Quando** escolhe data igual ou anterior à data atual  
**Então** o sistema deve impedir o salvamento.

### CT11 - Edição de exame agendado
**Dado** que existe um exame `Agendado` com data futura e usuário profissional autenticado  
**Quando** o profissional altera os dados e salva  
**Então** o exame deve aparecer atualizado.

### CT12 - Cancelamento de exame
**Dado** que existe um exame `Agendado` com data futura  
**Quando** o usuário confirma o cancelamento  
**Então** o exame deve mudar para status `Cancelado` e sair da aba de agenda.

### CT13 - Confirmação de realização
**Dado** que existe um exame `Agendado` e usuário profissional autenticado  
**Quando** o profissional marca como realizado  
**Então** o exame deve ir para o histórico com status `Realizado`.

### CT13.1 - Resultado de exame
**Dado** que existe um exame e usuário profissional autenticado  
**Quando** o profissional salva resumo ou arquivo de resultado  
**Então** o resultado deve aparecer no card do exame.

### CT14 - Imutabilidade do histórico
**Dado** que existe um exame `Realizado`  
**Quando** o usuário visualiza o histórico  
**Então** as ações de editar e cancelar devem estar indisponíveis.

### CT15 - Lembretes
**Dado** que existe um exame agendado para 5 ou 1 dias à frente  
**Quando** o usuário acessa o painel  
**Então** o sistema deve exibir alerta visual simulando o e-mail de lembrete.

### CT16 - Alto contraste
**Dado** que o usuário está autenticado  
**Quando** alterna entre modo branco e modo preto  
**Então** a interface deve mudar entre os dois temas.

### CT17 - Módulo de consultas
**Dado** que existe uma pessoa cadastrada  
**Quando** o usuário agenda uma consulta com data, especialidade e local  
**Então** a consulta deve aparecer no módulo de consultas.

## Critério de aceite da entrega

O MVP pode ser considerado pronto para apresentação quando todos os testes CT01 a CT17 forem executados sem falhas impeditivas.

**Última atualização:** 13 de maio de 2026.
