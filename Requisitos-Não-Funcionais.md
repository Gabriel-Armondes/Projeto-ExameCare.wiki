# Requisitos Não Funcionais

## RNF01 - Responsividade e suporte mobile

O sistema deve ser responsivo e funcionar em navegadores modernos, incluindo Chrome, Edge, Firefox e Safari.

Status atual: implementado no front-end React/Vite com CSS responsivo.

## RNF02 - Desempenho

As telas principais devem responder rapidamente para cadastro, login, agendamento, consulta e atualização de dados.

Meta: respostas de operações comuns em até 2 segundos em ambiente adequado.

## RNF03 - Acessibilidade

A interface deve buscar conformidade com WCAG 2.1 nível AA, com contraste adequado, navegação por teclado e tamanho de fonte ajustável.

Status atual: há personalização de tamanho de fonte e tema, mas ainda falta auditoria completa de acessibilidade.

## RNF04 - Segurança dos dados

Dados sensíveis devem trafegar por HTTPS em produção. Senhas devem ser armazenadas com hash.

Status atual:

- bcrypt implementado para senhas.
- JWT implementado para autenticação.
- HTTPS preparado por variaveis `HTTPS_KEY_PATH` e `HTTPS_CERT_PATH`.

## RNF05 - Conformidade LGPD

O sistema deve registrar consentimento no cadastro e tratar dados pessoais e de saúde com transparência.

Status atual: consentimento registrado no cadastro. Ainda faltam rotinas completas de exportação, portabilidade e direito ao esquecimento.

## RNF06 - Autenticação e recuperação de acesso

O sistema deve oferecer autenticação por e-mail/senha e recuperação de senha por e-mail.

Status atual: implementado com JWT, bcrypt, token temporário e Nodemailer.

## RNF07 - Notificações

O sistema deve oferecer notificações sobre eventos relevantes de exames e consultas.

Status atual:

- contador de notificações por pessoa selecionada no painel;
- Web Push com VAPID configurado;
- service worker no front-end;
- inscrição push salva na API.

Pendente: rotinas agendadas para disparos automáticos em 5 dias e 1 dia antes.

## RNF08 - Funcionamento offline

O sistema deve evoluir para permitir visualização offline de dados ja sincronizados.

Status atual: nao implementado como PWA completo. Há service worker apenas para push.

## RNF09 - Auditoria e logs

Ações críticas devem ser rastreáveis em produção.

Status atual: não há módulo completo de auditoria no backend atual.

## RNF10 - Disponibilidade

Em produção, o sistema deve buscar alta disponibilidade e rotinas de backup do banco.

Status atual: aplicação local/desenvolvimento.

**Última atualização:** 29 de maio de 2026.
