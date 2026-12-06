# Frontend de Livros (React + Vite)

## Objetivo
Interface em React que consulta a API Flask de livros. Ao clicar no botão "Buscar Livros", a aplicação faz uma requisição GET para a rota /livros e exibe os três livros retornados (ID, título, autor e ano), com mensagens de carregamento e de erro.

## Pré-requisito
API Flask em execução na porta 5000 (repositório: api-livros-flask).

## Instalação
npm install

## Execução
npm run dev

Depois abra http://localhost:5173/ no navegador.

## Observação
O arquivo vite.config.js possui um proxy: as chamadas feitas para /api/livros são encaminhadas para http://127.0.0.1:5000/livros.