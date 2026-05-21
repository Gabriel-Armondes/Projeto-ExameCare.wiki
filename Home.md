# Projeto Soluções Computacionais

**Auxílio ao Cuidado Familiar Compartilhado da Saúde de Idosos (ExameCare)**

Bem-vindo à Wiki oficial do projeto desenvolvido na disciplina de Soluções Computacionais.

---

### Objetivo Geral
Desenvolver um aplicativo que permita aos familiares gerenciar e acompanhar os exames e consultas médicas de idosos, possibilitando o agendamento, consulta, organização e histórico de exames e consultas de forma simples e acessível.

### Objetivo Específico
- Permitir o cadastro de familiares responsáveis.
- Permitir o cadastro, edição, seleção e exclusão de idosos.
- Possibilitar o agendamento de exames médicos.
- Possibilitar o agendamento de consultas médicas com profissionais especializados.
- Permitir a consulta, edição, cancelamento e confirmação de exames.
- Permitir a consulta e edição de informações da consulta, e também o cancelamento da mesma.
- Armazenar data, horário, local, tipo de exame, especialidade médica e observações (EXAME).
- Armazenar data, horário, local, especialidade médica, nome do médico e observações (CONSULTA MÉDICA). 
- Facilitar o acompanhamento da rotina médica do idoso pelos familiares.
- Organizar o histórico de exames e consultas realizados.
- Simular lembretes de e-mail no MVP estático para 5 e 1 dias antes do exame.

---

### Principais Funcionalidades

O sistema permite que a **família responsável**:
- Cadastre sua conta e acesse a área protegida.
- Escolha perfil de familiar/cuidador ou profissional de saúde.
- Cadastre e gerencie múltiplos idosos.
- Agende exames com data futura, tipo padronizado, especialidade médica, horário opcional e local.
- Use datas brasileiras no formato `00/00/0000`, com validação de data real.
- Visualize exames por pessoa.
- Restrinja edição, cancelamento, exclusão, confirmação e resultado de exames ao profissional.
- Suba resultado de exames no prontuário do exame.
- Agende e acompanhe consultas no módulo de consultas.
- Marque exames como realizados e consulte o histórico.
- Veja lembretes visuais que representam os e-mails previstos nos requisitos não funcionais.
- Alterne entre modo branco e modo preto.

**Fora do MVP atual**: front-end de gerenciamento para clínicas/laboratórios, backend real, API REST, autenticação JWT, persistência em banco e envio real de e-mails.

---

### Páginas da Wiki

- [Home](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki)
- [Casos De Aceite](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Casos-De-Aceite)
- [Histórias de Usuário](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Histórias-de-Usuário)
- [Objetivo Específico](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Objetivo-Específico)
- [Objetivo Geral](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Objetivo-Geral)
- [Plano de Qualidade](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Plano-de-Qualidade)
- [Plano de Testes](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Plano-de-Testes)
- [Regras de Negócio](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Regras-de-Negócio)
- [Requisitos Funcionais](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Requisitos-Funcionais)
- [Requisitos Não Funcionais](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Requisitos-Não-Funcionais)
- [Arquitetura do Sistema](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Arquitetura-do-Sistema)
- [Stack Tecnológica](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Stack-Tecnológica)

**Páginas futuras**:
- Requisitos do front-end de gerenciamento para clínicas/laboratórios.
- Diagramas de casos de uso, componentes e sequência.

---

### Status do Projeto (13/05/2026)
- Documentação base criada na Wiki.
- MVP frontend estático implementado em HTML, CSS e JavaScript.
- Persistência local via `localStorage` para validação rápida.
- Regras principais implementadas: autenticação simulada, senha forte, data futura, campos obrigatórios, permissões por perfil, cancelamento restrito e imutabilidade de exames realizados.
- Próximos passos: criar backend/API, trocar `localStorage` por banco relacional, implementar envio real de e-mails e testes automatizados.

---

### Tema do Projeto
**Tecnologias para auxílio ao cuidado familiar compartilhado da saúde de idosos**  
Sistema simples, focado no gerenciamento de exames médicos por familiares responsáveis.

**Componentes previstos**:
- Front-end do usuário/família: implementado como MVP estático.
- Front-end de gerenciamento do serviço: futuro.
- Servidor backend: futuro.
- API para comunicação entre front-ends e backend: futuro.

---

**Grupo**  
Fábio Hudson Brito Mendes e Gabriel Mateus Armondes Marques Naves.

**Repositório principal**: [github.com/Gabriel-Armondes/Projeto-ExameCare](https://github.com/Gabriel-Armondes/Projeto-ExameCare)

---

**Última atualização**: 13 de maio de 2026
