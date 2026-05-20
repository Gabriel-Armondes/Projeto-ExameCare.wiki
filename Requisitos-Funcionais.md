# Requisitos Funcionais

## RF01 - Cadastro de usuários
O sistema deve permitir o cadastro de familiares/cuidadores e profissionais de saúde com nome, e-mail, perfil, senha forte e aceite de consentimento para tratamento dos dados no MVP.

## RF02 - Autenticação de usuário
O sistema deve permitir login com e-mail e senha previamente cadastrados, restringindo o acesso às funcionalidades internas.

## RF03 - Recuperação de senha
O sistema deve permitir solicitação de recuperação de senha por e-mail. No MVP estático, a funcionalidade é simulada com mensagem neutra de segurança.

## RF04 - Cadastro de dados do idoso
O sistema deve permitir o cadastro de idosos vinculados ao familiar responsável, com nome completo, data de nascimento e CPF opcional.

## RF05 - Consulta de dados do idoso
O sistema deve permitir a visualização dos idosos cadastrados e seus dados principais.

## RF06 - Edição de dados do idoso
O sistema deve permitir a edição dos dados do idoso.

## RF07 - Exclusão de idoso
O sistema deve permitir a exclusão de um idoso. No MVP, os exames vinculados também são removidos após confirmação.

## RF08 - Agendamento de exames médicos
O sistema deve permitir o agendamento de exames para datas futuras, no formato `00/00/0000`, contendo data, local, tipo de exame e especialidade médica selecionados a partir de listas padronizadas. O exame deve iniciar com status `Agendado`.

## RF09 - Visualização de exames agendados
O sistema deve listar exames agendados em ordem cronológica crescente, exibindo data, horário, local, tipo, especialidade e observações.

## RF10 - Edição de exames agendados
O sistema deve permitir que apenas profissionais editem exames com status `Agendado`, desde que a data ainda não tenha ocorrido.

## RF11 - Cancelamento de exames agendados
O sistema deve permitir que apenas profissionais cancelem ou apaguem exames com status `Agendado` e data futura, mediante confirmação do usuário.

## RF12 - Confirmação de realização de exame
O sistema deve permitir que apenas profissionais marquem um exame agendado como `Realizado`. Após a confirmação, o exame deve ir para o histórico e ficar bloqueado para edição e cancelamento.

## RF13 - Histórico de exames realizados
O sistema deve permitir a consulta de exames realizados, em ordem cronológica decrescente.

## RF14 - Lembretes de exame
O sistema deve lembrar o familiar sobre exames agendados com 5 e 1 dias de antecedência. No MVP estático, esses lembretes aparecem como alertas visuais simulando o e-mail previsto.

## RF15 - Logout
O sistema deve permitir encerrar a sessão e retornar para a tela de login.

## RF16 - Resultado de exame
O sistema deve permitir que profissionais registrem um resumo e o nome do arquivo do resultado de exame.

## RF17 - Módulo de consultas
O sistema deve permitir agendar consultas por pessoa, com data, horário, especialidade, profissional, local, motivo e status.

## RF18 - Modo branco/preto
O sistema deve permitir alternar a interface entre modo branco e modo preto.

**Última atualização:** 13 de maio de 2026.
