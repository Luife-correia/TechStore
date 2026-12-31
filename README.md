# TechStore

<p align="center">
  <img src="./public/logo-branca.PNG" alt="TechStore" width="220">
</p>

<p align="center">
  Loja virtual de produtos de tecnologia desenvolvida com Angular.
</p>

## Sobre o projeto

**TechStore** é uma aplicação web para consulta e gerenciamento de produtos tecnológicos. O projeto oferece catálogo público, carrinho de compras, autenticação de demonstração e área administrativa protegida para cadastro, edição e exclusão de produtos.

Este projeto foi desenvolvido com Angular 21 e utiliza JSON Server como API REST local para persistência dos dados.

## Funcionalidades

- Listagem de produtos com imagens, descrição e informações de estoque
- Visualização individual dos produtos
- Carrinho de compras
- Cálculo de subtotal, frete e total
- Persistência do carrinho no `localStorage`
- Área de login
- Controle de acesso administrativo
- Cadastro de novos produtos
- Edição de produtos existentes
- Exclusão de produtos
- Layout responsivo
- Página inicial com destaques e categorias

## Tecnologias

- Angular 21
- TypeScript
- RxJS
- HTML5
- CSS3
- JSON Server
- Vitest
- Prettier

## Estrutura do projeto

```text
TechStore/
├── backend/
│   ├── db.json
│   └── packege.json
├── public/
│   ├── home.PNG
│   ├── logo-branca.PNG
│   └── favicon.ico
├── src/
│   └── app/
│       ├── componentes/
│       │   ├── carrinho/
│       │   ├── gerenciar-alterar-produtos/
│       │   ├── gerenciar-produtos-novos/
│       │   ├── gerenciar-produtos/
│       │   ├── home/
│       │   ├── login/
│       │   ├── produto-card/
│       │   └── produtos/
│       ├── core/
│       │   ├── guards/
│       │   ├── services/
│       │   └── types/
│       └── shared/
│           ├── footer/
│           └── navbar/
├── angular.json
├── package.json
└── README.md
