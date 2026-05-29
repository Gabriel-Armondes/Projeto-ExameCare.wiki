# Plano de Qualidade

## 1. Atributos de qualidade

Os principais atributos de qualidade considerados para o ExameCare são:

- Funcionalidade
- Usabilidade
- Acessibilidade
- Desempenho
- Segurança
- Manutenibilidade
- Confiabilidade dos dados

## 2. Metas de qualidade

- Funcionalidade: fluxos principais de cadastro, login, recuperaçao de senha, idosos, exames, resultados, consultas, perfil e notificações devem funcionar sem erros impeditivos.
- Usabilidade: o usuário deve conseguir cadastrar um idoso e registrar um exame ou consulta com poucos passos.
- Acessibilidade: a interface deve ter labels, foco visível, contraste adequado e tamanho de fonte ajustável.
- Desempenho: ações comuns devem responder em até 2 segundos em ambiente local adequado.
- Segurança: rotas internas devem exigir JWT, senhas devem usar hash bcrypt e dados sensíveis devem trafegar por HTTPS em produção.
- Manutenibilidade: front-end, API e schema devem seguir organização por módulos.

## 3. Métricas

- Execução do checklist do Plano de Testes.
- Build do front-end com `npm run build -w apps/web`.
- Build da API com `npm run build -w apps/api`.
- Validação do Prisma com `npm run prisma:generate` e migrações aplicadas.
- Conferência visual em desktop e mobile.
- Revisão de regras de negócio contra a Wiki.

## 4. Ferramentas de medição

- Navegador Chrome ou Edge.
- Ferramentas de desenvolvedor do navegador.
- Terminal com Node.js e npm.
- PostgreSQL local.
- Prisma CLI.
- Checklist dos casos de aceite.

## 5. Controles implementados

- Autenticação JWT.
- Hash de senha com bcrypt.
- Consentimento LGPD no cadastro.
- Recuperação de senha por token temporário.
- Banco relacional com Prisma.
- Configuração de HTTPS para produção.
- Web Push com VAPID.

## 6. Pontos pendentes

- Testes automatizados.
- Auditoria completa em banco para ações críticas.
- Swagger/OpenAPI.
- Jobs automáticos para lembretes de 5 dias e 1 dia.
- Políticas completas de LGPD, como exportação, portabilidade e exclusão definitiva por solicitação.

**Última atualização:** 29 de maio de 2026.
