# Plano de Qualidade

## 1. Atributos de qualidade

Os principais atributos de qualidade considerados para o ExameCare são:

- Funcionalidade
- Usabilidade
- Acessibilidade
- Desempenho
- Segurança
- Manutenibilidade

## 2. Metas de qualidade

- Funcionalidade: fluxos principais de cadastro, login, idosos, exames e consultas devem funcionar sem erros conhecidos.
- Usabilidade: o usuário deve conseguir cadastrar um idoso e agendar um exame ou uma consulta em menos de 1 minuto.
- Acessibilidade: a interface deve ter labels, foco visível, contraste adequado e opção de alto contraste.
- Desempenho: ações locais do MVP devem responder em menos de 2 segundos.
- Segurança: funcionalidades internas devem exigir sessão autenticada. Na versão futura, senhas devem ser hasheadas e dados sensíveis protegidos por HTTPS e banco seguro.
- Manutenibilidade: regras de negócio devem estar explícitas e alinhadas com a Wiki.

## 3. Métricas

- Testes manuais dos casos de aceite.
- Verificação sintática com `node --check app.js`.
- Tempo médio para completar tarefas principais.
- Conferência visual em tela desktop e mobile.
- Revisão das regras de negócio implementadas contra a Wiki.

## 4. Ferramentas de medição

- Navegador web.
- Ferramentas de desenvolvedor do navegador.
- Terminal com Node.js.
- Checklist dos casos de aceite.

## 5. Limitações do MVP

O MVP atual usa `localStorage`, autenticação simulada e lembretes visuais. Portanto, não substitui os controles de produção previstos: backend, hash de senhas, banco relacional, envio real de e-mails, HTTPS e logs centralizados.

**Última atualização:** 25 de maio de 2026.
