# Arquitetura do Sistema

## Arquitetura do MVP atual

A versão implementada no repositório principal é um MVP frontend estático, executado diretamente no navegador.

Componentes atuais:
- `index.html`: ponto de entrada da aplicação.
- `styles.css`: camada visual responsiva e regras de acessibilidade.
- `app.js`: regras de negócio, renderização da interface, autenticação simulada, persistência local e auditoria local.
- `localStorage`: armazenamento temporário de usuários, idosos, exames e logs.
- `sessionStorage`: controle de sessão local.

## Fluxo principal

1. O familiar cria uma conta e aceita o consentimento de uso local dos dados.
2. O familiar acessa o painel autenticado.
3. O familiar cadastra um ou mais idosos.
4. O familiar agenda exames com data futura, tipo, especialidade e local.
5. O sistema permite edição/cancelamento apenas quando as regras de negócio permitem.
6. O familiar marca exames como realizados.
7. Exames realizados passam para o histórico e ficam imutáveis.

## Arquitetura futura prevista

A evolução prevista pelos documentos do projeto é uma arquitetura em camadas:

- Front-end família: React + Vite.
- Front-end gerenciamento: futuro módulo para clínicas/laboratórios.
- Backend: API REST centralizada.
- Banco relacional: PostgreSQL ou MySQL.
- ORM: Prisma.
- Segurança: HTTPS, hash de senha, autenticação JWT e autorização por perfil.
- Notificações: serviço real de e-mail ou push.

## Limitações conhecidas do MVP

- Não há backend real.
- Não há envio real de e-mails.
- Senhas ficam apenas no armazenamento local do navegador, sem hash.
- Dados persistem somente no navegador usado.
- A recuperação de senha é simulada.

**Última atualização:** 13 de maio de 2026.
