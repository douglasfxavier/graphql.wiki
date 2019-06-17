# Hello World

**Instalar pacote react globalmente**

`npm install -g create-react-app`

**Criar projeto React**

`npm init react-app my-app`

**Instalar servidor Express**
1. Criar pasta 'server' dentro do projeto: `mkdir server`

2. Executar: `npm init`

3. Enter para todos os parâmetros solicitados e no final responda _yes_

4. Executar: `npm install express`

5. Para rodar o servidor node sem interromper devido a exceções, atualizando automaticamente sempre que mudanças no projeto forem salvas:`npm install -g nodemon`

** Instalar pacotes do graphql ***

`npm install graphql express-graphql`

**Beck-end GraphQL**
1. Criar dentro da pasta server um arquivo app.js com o seguinte código:

> const express = require('express');
> const app = express();

> app.listen(4000,() => {
>    console.log("Listening na porta 4000")
> })


2. Executar 
`node app`
`nodemon app`

3. Adicione ao código de app.js

> const express = require('express');
> **const graphqlHTTP = \nrequire('express-graphql');**

> const app = express();

> **app.use('/graphql',graphqlHTTP({**

> **}))**;

> app.listen(4000,() => {
>     console.log("Listening na porta 4000")
> })

