# Regras de Negócio

## RN01 - Acesso restrito
Apenas usuários cadastrados e autenticados podem acessar as funcionalidades do sistema. Cadastro e recuperação de senha são exceções.

## RN02 - Agendamento para datas futuras
Um exame ou uma consulta só poderão ser agendado ou editado para uma data futura.

## RN03 - Campos obrigatórios do exame
Todo exame deve conter data, local, hora, tipo de exame e especialidade médica solicitante. As observações são opcionais.

## RN04 - Campos obrigatórios da consulta
Toda consulta deve conter data, local, hora, especialidade médica e nome do médico. As observações são opcionais.

## RN05 - Cancelamento antes da data agendada
Um exame ou uma consulta pode ser cancelado apenas antes da data agendada e enquanto estiver com status `Agendado`.

## RN06 - Múltiplos atendimentos por idoso
Um idoso pode ter vários exames e consultas cadastrados, em qualquer status.

## RN07 - Imutabilidade de exames realizados
Um exame marcado como `Realizado` não pode ser editado, cancelado ou revertido.

## RN08 - Imutabilidade de consultas médicas feitas
Uma consulta marcada como `feita` não pode ser editada, cancelada ou revertida.

## RN09 - Unicidade de e-mail
Cada e-mail pode estar associado a apenas uma conta de familiar responsável.

## RN10 - Senha forte
O cadastro deve exigir senha com no mínimo 10 caracteres, contendo letra maiúscula, letra minúscula, número e símbolo. A confirmação deve ser exatamente igual.

## RN11 - Datas reais
Datas devem ser informadas no formato `00/00/0000` e validadas como datas reais.

**Status no MVP atual:** regras implementadas no frontend com persistência em `localStorage`.

**Última atualização:** 13 de maio de 2026.
