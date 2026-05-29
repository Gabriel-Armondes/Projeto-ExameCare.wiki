# Projeto Soluções Computacionais

**Auxilio ao Cuidado Familiar Compartilhado da Saude de Idosos (ExameCare)**

Bem-vindo a Wiki oficial do ExameCare.

---

## Objetivo Geral

Desenvolver uma aplicação web que permita aos familiares gerenciar exames, resultados e consultas médicas de idosos, com organização, histórico, autenticação segura e notificações.

## Objetivos Específicos

- Permitir cadastro e login de familiares responsáveis.
- Permitir recuperação de senha por e-mail.
- Permitir cadastro, edição, seleção e exclusão de idosos.
- Possibilitar agendamento e acompanhamento de exames.
- Possibilitar registro de resultados de exames.
- Possibilitar agendamento e acompanhamento de consultas médicas.
- Organizar historico de exames e consultas.
- Disponibilizar perfil personalizavel.
- Enviar notificações push reais no navegador.
- Usar API REST e banco relacional para evolução do produto.

---

## Principais Funcionalidades

O sistema permite que a familia responsável:

- Crie conta e acesse área protegida.
- Recupere senha por link enviado ao e-mail cadastrado.
- Cadastre e gerencie idosos.
- Agende exames com data, horário, local, tipo, especialidade e observações.
- Registre resultado de exames.
- Agende consultas com médico, especialidade, data, horário, local e motivo.
- Acompanhe indicadores do idoso selecionado.
- Veja contador de notificações por pessoa.
- Ative notificações push no navegador.
- Personalize nome, telefone, cidade, foto, tema, cor principal, tamanho da fonte e canal de notificação.

---

## Stack Atual

- Front-end: React + Vite.
- Back-end: NestJS.
- API: REST JSON.
- ORM: Prisma.
- Banco: PostgreSQL por padrão, com possibilidade de MySQL.
- Autenticação: JWT.
- Senhas: bcrypt.
- Recuperação de senha: token temporário e e-mail.
- Notificações: Web Push com VAPID.

---

## Estrutura do Repositório

```text
apps/
  api/      API REST NestJS
  web/      Front-end React/Vite
prisma/     Schema e migrações do banco
```

---

## Paginas da Wiki

- [Home](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki)
- [Histórias de Usuário](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio)
- [Objetivo Específico](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Objetivo-Espec%C3%ADfico)
- [Objetivo Geral](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Objetivo-Geral)
- [Plano de Qualidade](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Plano-de-Qualidade)
- [Plano de Testes](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Plano-de-Testes)
- [Regras de Negócio](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Regras-de-Neg%C3%B3cio)
- [Requisitos Não Funcionais](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Requisitos-N%C3%A3o-Funcionais)
- [Arquitetura do Sistema](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Arquitetura-do-Sistema)
- [Stack Tecnológica](https://github.com/Gabriel-Armondes/Projeto-ExameCare/wiki/Stack-Tecnol%C3%B3gica)

---

## Status do Projeto

Status em 29/05/2026:

- Front-end React/Vite implementado.
- API NestJS implementada.
- Prisma e PostgreSQL configurados.
- Cadastro, login e recuperação de senha disponíveis.
- Módulos de idosos, exames, resultados, consultas e perfil disponíveis.
- Notificações push com VAPID configuradas.
- Wiki atualizada para refletir a arquitetura atual.

---

**Grupo**  
Fabio Hudson Brito Mendes e Gabriel Mateus Armondes Marques Naves.

**Repositório principal**: [github.com/Gabriel-Armondes/Projeto-ExameCare](https://github.com/Gabriel-Armondes/Projeto-ExameCare)

**Ultima atualização:** 29 de maio de 2026.
