# Hello World - Node.js

Projeto desenvolvido para demonstrar a utilização de **Node.js, Docker e GitHub Actions**.

## Tecnologias utilizadas

- **Node.js:** criação e execução da aplicação.
- **Docker:** criação e execução de um container para a aplicação.
- **GitHub Actions:** automação da construção e publicação da imagem Docker.
- **Docker Hub:** armazenamento da imagem Docker.

## Como executar com Node.js

1. Instale o Node.js.
2. Abra o terminal na pasta do projeto.
3. Execute o comando:

```bash
npm start
```

4. Acesse http://localhost:3000 no navegador.

## Como executar com Docker

Para construir a imagem:

```bash
docker build -t hello-world-node .
```

Para executar o container:

```bash
docker run -d -p 3000:3000 --name hello-world hello-world-node
```

Acesse http://localhost:3000 no navegador.

## GitHub Actions

O projeto possui um workflow configurado em `.github/workflows/deploy.yml`, responsável por construir e publicar automaticamente a imagem Docker no Docker Hub sempre que alterações forem enviadas para a branch `main`.

## Resultado

Ao acessar a aplicação, será exibida a mensagem:

**Hello World**

Minha aplicação Node.js