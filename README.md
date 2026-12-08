# PBE - Aula 06 | MVC

## Sobre o projeto

Este projeto foi desenvolvido como atividade da disciplina de Programação Back-End (PBE), com o objetivo de praticar a arquitetura MVC (Model-View-Controller) utilizando Node.js e Express.

A aplicação permite realizar o gerenciamento de bens, disponibilizando funcionalidades para cadastrar, listar e consultar informações dos itens registrados.

## Tecnologias utilizadas

- Node.js
- Express
- JavaScript
- JSON
- Thunder Client

## Funcionalidades

- Rota inicial para verificar se o servidor está funcionando.
- Cadastro de bens.
- Listagem de bens cadastrados.
- Consulta e gerenciamento de informações dos bens.
- Organização do código utilizando o padrão MVC.

## Estrutura do projeto

```text
pbe_aula06_mvc/
│
├── controllers/
├── src/
│   └── controllers/
├── bens.json
├── server.js
├── cadastrar_bem.png
├── listar_bens.png
├── rota_inicial.png
├── thunder-collection_bens.json
└── README.md
```

## Prints da aplicação

### Rota inicial

Verificação do funcionamento do servidor.

![Rota inicial](rota_inicial.png)

### Listagem de bens

Tela responsável por apresentar os bens cadastrados.

![Listagem de bens](listar_bens.png)

### Cadastro de bens

Requisição utilizada para cadastrar novos bens.

![Cadastro de bens](cadastrar_bem.png)

## Como executar o projeto

1. Clone este repositório:

```bash
git clone https://github.com/leticiaguarizotolloto/pbe_aula06_mvc.git
```

2. Entre na pasta do projeto:

```bash
cd pbe_aula06_mvc
```

3. Instale as dependências:

```bash
npm install
```

4. Inicie o servidor:

```bash
node server.js
```

5. Acesse a rota inicial:

```text
http://localhost:3000
```
## Prints da aplicação

### Rota inicial
![Rota inicial](./rota_inicial.png)

### Listagem de bens
![Listagem de bens](./listar_bens.png)

### Cadastro de bens
![Cadastro de bens](./cadastrar_bem.png)
