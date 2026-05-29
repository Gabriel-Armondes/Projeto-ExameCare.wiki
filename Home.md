# Projeto Solucoes Computacionais

**Auxilio ao Cuidado Familiar Compartilhado da Saude de Idosos (ExameCare)**

Bem-vindo a Wiki oficial do ExameCare.

---

## Objetivo Geral

Desenvolver uma aplicacao web que permita aos familiares gerenciar exames, resultados e consultas medicas de idosos, com organizacao, historico, autenticacao segura e notificacoes.

## Objetivos Especificos

- Permitir cadastro e login de familiares responsaveis.
- Permitir recuperacao de senha por e-mail.
- Permitir cadastro, edicao, selecao e exclusao de idosos.
- Possibilitar agendamento e acompanhamento de exames.
- Possibilitar registro de resultados de exames.
- Possibilitar agendamento e acompanhamento de consultas medicas.
- Organizar historico de exames e consultas.
- Disponibilizar perfil personalizavel.
- Enviar notificacoes push reais no navegador.
- Usar API REST e banco relacional para evolucao do produto.

---

## Principais Funcionalidades

O sistema permite que a familia responsavel:

- Crie conta e acesse area protegida.
- Recupere senha por link enviado ao e-mail cadastrado.
- Cadastre e gerencie idosos.
- Agende exames com data, horario, local, tipo, especialidade e observacoes.
- Registre resultado de exames.
- Agende consultas com medico, especialidade, data, horario, local e motivo.
- Acompanhe indicadores do idoso selecionado.
- Veja contador de notificacoes por pessoa.
- Ative notificacoes push no navegador.
- Personalize nome, telefone, cidade, foto, tema, cor principal, tamanho da fonte e canal de notificacao.

---

## Stack Atual

- Front-end: React + Vite.
- Back-end: NestJS.
- API: REST JSON.
- ORM: Prisma.
- Banco: PostgreSQL por padrao, com possibilidade de MySQL.
- Autenticacao: JWT.
- Senhas: bcrypt.
- Recuperacao de senha: token temporario e e-mail.
- Notificacoes: Web Push com VAPID.

---

## Estrutura do Repositorio

```text
apps/
  api/      API REST NestJS
  web/      Front-end React/Vite
prisma/     Schema e migracoes do banco
```

Arquivos antigos da raiz (`index.html`, `styles.css`, `app.js`) pertencem ao MVP estatico inicial. A versao atual em uso fica em `apps/web` e `apps/api`.

---

## Paginas da Wiki

- [Home](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki)
- [Historias de Usuario](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio)
- [Objetivo Especifico](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Objetivo-Espec%C3%ADfico)
- [Objetivo Geral](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Objetivo-Geral)
- [Plano de Qualidade](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Plano-de-Qualidade)
- [Plano de Testes](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Plano-de-Testes)
- [Regras de Negocio](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Regras-de-Neg%C3%B3cio)
- [Requisitos Nao Funcionais](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Requisitos-N%C3%A3o-Funcionais)
- [Arquitetura do Sistema](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Arquitetura-do-Sistema)
- [Stack Tecnologica](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Stack-Tecnol%C3%B3gica)

---

## Status do Projeto

Status em 29/05/2026:

- Front-end React/Vite implementado.
- API NestJS implementada.
- Prisma e PostgreSQL configurados.
- Cadastro, login e recuperacao de senha disponiveis.
- Modulos de idosos, exames, resultados, consultas e perfil disponiveis.
- Notificacoes push com VAPID configuradas.
- Wiki atualizada para refletir a arquitetura atual.

---

**Grupo**  
Fabio Hudson Brito Mendes e Gabriel Mateus Armondes Marques Naves.

**Repositorio principal**: [github.com/Gabriel-Armondes/Projeto-ExameCare](https://github.com/Gabriel-Armondes/Projeto-ExameCare)

**Ultima atualizacao:** 29 de maio de 2026.
