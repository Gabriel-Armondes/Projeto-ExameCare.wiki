# Regras de Negócio

## RN01 - Acesso restrito
Apenas usuários cadastrados e autenticados podem acessar as funcionalidades do sistema. Cadastro e recuperação de senha são exceções.

## RN02 - Agendamento para datas futuras
Um exame só poderá ser agendado ou editado para uma data futura.

## RN03 - Campos obrigatórios do exame
Todo exame deve conter data, local, tipo de exame e especialidade médica solicitante. O horário e as observações são opcionais.

## RN04 - Cancelamento antes da data agendada
Um exame pode ser cancelado apenas antes da data agendada e enquanto estiver com status `Agendado`.

## RN05 - Múltiplos exames por idoso
Um idoso pode ter vários exames cadastrados, em qualquer status.

## RN06 - Imutabilidade de exames realizados
Um exame marcado como `Realizado` não pode ser editado, cancelado ou revertido.

## RN07 - Unicidade de e-mail
Cada e-mail pode estar associado a apenas uma conta de familiar responsável.

## RN08 - Senha forte
O cadastro deve exigir senha com no mínimo 10 caracteres, contendo letra maiúscula, letra minúscula, número e símbolo. A confirmação deve ser exatamente igual.

## RN09 - Permissões do profissional
Apenas usuários com perfil `Profissional de saúde` podem editar, cancelar, apagar, marcar exames como realizados e subir resultados.

## RN10 - Datas reais
Datas devem ser informadas no formato `00/00/0000` e validadas como datas reais.

## RN11 - Consultas
Consultas devem ser vinculadas a uma pessoa e conter data, especialidade e local.

**Status no MVP atual:** regras implementadas no frontend com persistência em `localStorage`.

**Última atualização:** 13 de maio de 2026.
