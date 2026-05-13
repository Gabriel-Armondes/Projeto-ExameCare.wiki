# Stack Tecnológica

## Stack atual

O MVP atual foi implementado com tecnologias nativas do navegador para permitir validação rápida:

- HTML5
- CSS3 responsivo
- JavaScript puro
- `localStorage`
- `sessionStorage`

Essa escolha reduz dependências iniciais e permite abrir o projeto diretamente pelo arquivo `index.html`.

## Stack prevista para evolução

Conforme os documentos de arquitetura e requisitos, a versão completa deve evoluir para:

- Front-end: React + Vite
- Linguagem: TypeScript
- Backend: NestJS
- API: REST JSON versionada
- ORM: Prisma
- Banco de dados: PostgreSQL ou MySQL
- Autenticação: JWT com refresh token
- Segurança de senha: hash com bcrypt ou equivalente
- Documentação de API: OpenAPI/Swagger
- Notificações: serviço de e-mail ou push notifications

## Como executar o MVP

Abra `index.html` diretamente no navegador.

Também é possível executar com servidor local:

```bash
python -m http.server 5173
```

Depois acesse:

```text
http://localhost:5173
```

**Última atualização:** 13 de maio de 2026.
