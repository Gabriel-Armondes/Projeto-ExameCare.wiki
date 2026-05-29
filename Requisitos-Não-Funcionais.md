# Requisitos Nao Funcionais

## RNF01 - Responsividade e suporte mobile

O sistema deve ser responsivo e funcionar em navegadores modernos, incluindo Chrome, Edge, Firefox e Safari.

Status atual: implementado no front-end React/Vite com CSS responsivo.

## RNF02 - Desempenho

As telas principais devem responder rapidamente para cadastro, login, agendamento, consulta e atualizacao de dados.

Meta: respostas de operacoes comuns em ate 2 segundos em ambiente adequado.

## RNF03 - Acessibilidade

A interface deve buscar conformidade com WCAG 2.1 nivel AA, com contraste adequado, navegacao por teclado e tamanho de fonte ajustavel.

Status atual: ha personalizacao de tamanho de fonte e tema, mas ainda falta auditoria completa de acessibilidade.

## RNF04 - Seguranca dos dados

Dados sensiveis devem trafegar por HTTPS em producao. Senhas devem ser armazenadas com hash.

Status atual:

- bcrypt implementado para senhas.
- JWT implementado para autenticacao.
- HTTPS preparado por variaveis `HTTPS_KEY_PATH` e `HTTPS_CERT_PATH`.

## RNF05 - Conformidade LGPD

O sistema deve registrar consentimento no cadastro e tratar dados pessoais e de saude com transparencia.

Status atual: consentimento registrado no cadastro. Ainda faltam rotinas completas de exportacao, portabilidade e direito ao esquecimento.

## RNF06 - Autenticacao e recuperacao de acesso

O sistema deve oferecer autenticacao por e-mail/senha e recuperacao de senha por e-mail.

Status atual: implementado com JWT, bcrypt, token temporario e Nodemailer.

## RNF07 - Notificacoes

O sistema deve oferecer notificacoes sobre eventos relevantes de exames e consultas.

Status atual:

- contador de notificacoes por pessoa selecionada no painel;
- Web Push com VAPID configurado;
- service worker no front-end;
- inscricao push salva na API.

Pendente: rotinas agendadas para disparos automaticos em 5 dias e 1 dia antes.

## RNF08 - Funcionamento offline

O sistema deve evoluir para permitir visualizacao offline de dados ja sincronizados.

Status atual: nao implementado como PWA completo. Ha service worker apenas para push.

## RNF09 - Auditoria e logs

Acoes criticas devem ser rastreaveis em producao.

Status atual: nao ha modulo completo de auditoria no backend atual.

## RNF10 - Disponibilidade

Em producao, o sistema deve buscar alta disponibilidade e rotinas de backup do banco.

Status atual: aplicacao local/desenvolvimento.

**Ultima atualizacao:** 29 de maio de 2026.
