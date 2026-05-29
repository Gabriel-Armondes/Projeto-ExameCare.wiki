# Plano de Qualidade

## 1. Atributos de qualidade

Os principais atributos de qualidade considerados para o ExameCare sao:

- Funcionalidade
- Usabilidade
- Acessibilidade
- Desempenho
- Seguranca
- Manutenibilidade
- Confiabilidade dos dados

## 2. Metas de qualidade

- Funcionalidade: fluxos principais de cadastro, login, recuperacao de senha, idosos, exames, resultados, consultas, perfil e notificacoes devem funcionar sem erros impeditivos.
- Usabilidade: o usuario deve conseguir cadastrar um idoso e registrar um exame ou consulta com poucos passos.
- Acessibilidade: a interface deve ter labels, foco visivel, contraste adequado e tamanho de fonte ajustavel.
- Desempenho: acoes comuns devem responder em ate 2 segundos em ambiente local adequado.
- Seguranca: rotas internas devem exigir JWT, senhas devem usar hash bcrypt e dados sensiveis devem trafegar por HTTPS em producao.
- Manutenibilidade: front-end, API e schema devem seguir organizacao por modulos.

## 3. Metricas

- Execucao do checklist do Plano de Testes.
- Build do front-end com `npm run build -w apps/web`.
- Build da API com `npm run build -w apps/api`.
- Validacao do Prisma com `npm run prisma:generate` e migracoes aplicadas.
- Conferencia visual em desktop e mobile.
- Revisao de regras de negocio contra a Wiki.

## 4. Ferramentas de medicao

- Navegador Chrome ou Edge.
- Ferramentas de desenvolvedor do navegador.
- Terminal com Node.js e npm.
- PostgreSQL local.
- Prisma CLI.
- Checklist dos casos de aceite.

## 5. Controles implementados

- Autenticacao JWT.
- Hash de senha com bcrypt.
- Consentimento LGPD no cadastro.
- Recuperacao de senha por token temporario.
- Banco relacional com Prisma.
- Configuracao de HTTPS para producao.
- Web Push com VAPID.

## 6. Pontos pendentes

- Testes automatizados.
- Auditoria completa em banco para acoes criticas.
- Swagger/OpenAPI.
- Jobs automaticos para lembretes de 5 dias e 1 dia.
- Politicas completas de LGPD, como exportacao, portabilidade e exclusao definitiva por solicitacao.

**Ultima atualizacao:** 29 de maio de 2026.
