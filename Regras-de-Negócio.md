# Regras de Negócio

## RN01 - Acesso restrito

Apenas usuários cadastrados e autenticados podem acessar as funcionalidades internas do sistema. Cadastro e recuperação de senha sao exceções.

## RN02 - Unicidade de e-mail

Cada e-mail pode estar associado a apenas uma conta de familiar responsável.

## RN03 - Consentimento LGPD

O cadastro exige aceite do consentimento LGPD antes da criação da conta.

## RN04 - Senha mínima

A senha deve ter no mínimo 8 caracteres e a confirmação deve ser igual.

## RN05 - Senhas armazenadas com hash

Senhas não devem ser armazenadas em texto puro. A API usa bcrypt para salvar o hash.

## RN06 - Recuperacao de senha por token

A recuperação de senha deve gerar token temporário e permitir redefinição apenas enquanto o token estiver válido e nao utilizado.

## RN07 - Agendamento para datas futuras

Exames e consultas devem ser agendados para data atual ou futura conforme validação da interface. Em produção, a API tambem deve reforçar essa regra.

## RN08 - Campos obrigatórios do exame

Todo exame deve conter data, local, tipo de exame e especialidade médica. Horário e observações podem ser opcionais conforme regra de tela.

## RN09 - Campos obrigatórios da consulta

Toda consulta deve conter médico, especialidade, data, tipo de atendimento e local ou link.

## RN10 - Múltiplos atendimentos por idoso

Um idoso pode ter vários exames e consultas cadastrados, em qualquer status.

## RN11 - Status de exame

Um exame pode estar em um dos seguintes estados:

- `Agendado`
- `Realizado`
- `Cancelado`

## RN12 - Status de consulta

Uma consulta pode estar em um dos seguintes estados:

- `Agendada`
- `Realizada`
- `Cancelada`

## RN13 - Resultado de exame

Um exame pode receber nome de resultado, arquivo/link e resumo. O sistema deve indicar exames realizados sem resultado como pendência de notificação.

## RN14 - Notificações por pessoa

O contador de notificações deve considerar a pessoa selecionada e contabilizar:

- exames agendados próximos;
- consultas agendadas próximas;
- exames realizados ainda sem resultado.

## RN15 - Notificações push

O usuário pode ativar notificações push no navegador. A inscrição push deve ser salva vinculada ao usuario autenticado.

**Última atualização:** 29 de maio de 2026.
