# Requisitos Não Funcionais (Ordenados por prioridade)

## RNF01 – Responsividade e Suporte Mobile
* Classificação: Não Funcional
- Descrição: O sistema deve ser responsivo (mobile-first) e funcionar corretamente em smartphones Android e iOS nas versões mais recentes, bem como em navegadores web modernos (Chrome, Firefox, Safari e Edge) em suas versões estáveis mais recentes.
- Referência: Público-alvo principal (familiares de idosos).

## RNF02 – Desempenho
* Classificação: Não Funcional
- Descrição: O tempo de resposta para agendamento, visualização, edição e cancelamento de exames deve ser inferior a 2 segundos em 95% das requisições.
- Referência: Experiência de usuário fluida.

## RNF03 – Acessibilidade
* Classificação: Não Funcional
- Descrição: A interface deve seguir os padrões de acessibilidade WCAG 2.1 nível AA, com suporte a alto contraste, tamanho de fonte ajustável e compatibilidade com leitores de tela.
- Referência: Inclusão de usuários idosos ou com limitações.

## RNF04 – Segurança dos Dados
* Classificação: Não Funcional
- Descrição: Os dados pessoais e de saúde (pacientes e exames) devem ser armazenados com criptografia em repouso e em trânsito (HTTPS).
- Referência: Proteção de informações sensíveis.

## RNF05 – Conformidade Legal (LGPD)
* Classificação: Não Funcional
- Descrição: O sistema deve estar em total conformidade com a LGPD, garantindo consentimento, direito ao esquecimento, transparência e portabilidade dos dados.
- Referência: Tratamento de dados pessoais e de saúde.

## RNF06 – Autenticação e Recuperação de Acesso
* Classificação: Não Funcional
- Descrição: O sistema deve oferecer autenticação segura via e-mail e senha, com funcionalidade de recuperação de senha por e-mail.
- Referência: HU02 e HU03.

## RNF07 – Notificações
* Classificação: Não Funcional
- Descrição: O sistema deve enviar notificações por e-mail para lembrar o familiar sobre exames e consultas agendados, com dois disparos automáticos: 5 dias antes e 1 dia antes da data do exame/consulta. O e-mail deve conter os dados completos do exame/consulta. Caso o exame/consulta seja cancelado ou editado, os lembretes pendentes devem ser cancelados ou reagendados automaticamente.
- Referência: ####.
- Status no MVP: simulado por alerta visual no painel principal, pois a versão atual ainda não possui backend ou serviço real de e-mail.

## RNF08 – Funcionamento Offline
* Classificação: Não Funcional
- Descrição: O aplicativo deve permitir a visualização dos exames/consultas já sincronizados mesmo sem conexão com a internet, com sincronização automática ao reconectar.
- Referência: Usabilidade em locais com internet instável.

## RNF09 – Auditoria e Logs
* Classificação: Não Funcional
- Descrição: Todas as ações críticas (agendamento, edição, cancelamento e marcação como realizado) devem ser registradas em logs de auditoria.
- Referência: Rastreabilidade e compliance.
- Status no MVP: ações críticas são registradas em estrutura local no `localStorage`.

## RNF10 – Disponibilidade
* Classificação: Não Funcional
- Descrição: O sistema deve manter disponibilidade mínima de 99% (exceto em manutenções planejadas).
- Referência: Confiança no agendamento de exames médicos.

---

**Última atualização:** 25 de maio de 2026.
