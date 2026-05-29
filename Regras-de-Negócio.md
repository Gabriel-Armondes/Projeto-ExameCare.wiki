# Regras de Negocio

## RN01 - Acesso restrito

Apenas usuarios cadastrados e autenticados podem acessar as funcionalidades internas do sistema. Cadastro e recuperacao de senha sao excecoes.

## RN02 - Unicidade de e-mail

Cada e-mail pode estar associado a apenas uma conta de familiar responsavel.

## RN03 - Consentimento LGPD

O cadastro exige aceite do consentimento LGPD antes da criacao da conta.

## RN04 - Senha minima

A senha deve ter no minimo 8 caracteres e a confirmacao deve ser igual.

## RN05 - Senhas armazenadas com hash

Senhas nao devem ser armazenadas em texto puro. A API usa bcrypt para salvar o hash.

## RN06 - Recuperacao de senha por token

A recuperacao de senha deve gerar token temporario e permitir redefinicao apenas enquanto o token estiver valido e nao utilizado.

## RN07 - Agendamento para datas futuras

Exames e consultas devem ser agendados para data atual ou futura conforme validacao da interface. Em producao, a API tambem deve reforcar essa regra.

## RN08 - Campos obrigatorios do exame

Todo exame deve conter data, local, tipo de exame e especialidade medica. Horario e observacoes podem ser opcionais conforme regra de tela.

## RN09 - Campos obrigatorios da consulta

Toda consulta deve conter medico, especialidade, data, tipo de atendimento e local ou link.

## RN10 - Multiplos atendimentos por idoso

Um idoso pode ter varios exames e consultas cadastrados, em qualquer status.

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

Um exame pode receber nome de resultado, arquivo/link e resumo. O sistema deve indicar exames realizados sem resultado como pendencia de notificacao.

## RN14 - Notificacoes por pessoa

O contador de notificacoes deve considerar a pessoa selecionada e contabilizar:

- exames agendados proximos;
- consultas agendadas proximas;
- exames realizados ainda sem resultado.

## RN15 - Notificacoes push

O usuario pode ativar notificacoes push no navegador. A inscricao push deve ser salva vinculada ao usuario autenticado.

**Ultima atualizacao:** 29 de maio de 2026.
