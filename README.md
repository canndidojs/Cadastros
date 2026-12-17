# Cadastros

Painel web para cadastrar pessoas e cidades, feito com React, TypeScript e Material UI. É um projeto de estudo: os dados vêm de uma API simulada com [json-server](https://github.com/typicode/json-server).

## O que tem

- **Página inicial** com o total de pessoas e de cidades.
- **Pessoas e cidades:** listagem com busca e paginação, cadastro, edição e exclusão.
- **Formulários** com validação (Yup e Unform) e mensagens em português.
- **Tema claro e escuro.**
- **Layout responsivo** com menu lateral.
- **Tela de login.**

## Tecnologias

React 17, TypeScript, Material UI 5, React Router 6, Axios, Unform, Yup e json-server.

## Como rodar

Você precisa do [Node.js](https://nodejs.org/) instalado.

```bash
git clone https://github.com/canndidojs/Cadastros.git
cd Cadastros
npm install
```

Abra dois terminais na pasta do projeto:

```bash
npm run mock    # API simulada em http://localhost:3333
```

```bash
npm start       # aplicação em http://localhost:3000
```

Para entrar, use qualquer e-mail válido e uma senha com 5 caracteres ou mais.

## Estrutura

```
mock/              dados da API simulada
src/
  pages/           telas (página inicial, pessoas, cidades, perfil)
  routes/          rotas
  shared/
    components/    menu lateral, barras de ferramentas e login
    contexts/      autenticação, tema e menu
    forms/         campos e validação
    services/api/  chamadas à API
    themes/        tema claro e escuro
```

## Limitações

- O login é simulado: a API não confere e-mail nem senha.
- "Esqueceu sua senha?" mostra a mensagem de envio, mas não envia e-mail.
- "Criar conta" é só a tela, sem cadastro.
- A foto de perfil ainda não foi implementada.

## Autor

Desenvolvido por [Candido](https://github.com/canndidojs).
