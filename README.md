# BomDia Ofertas

Projeto de vitrine de ofertas do dia, com integração futura com Amazon e Wix.

## Estrutura do Projeto

- `pages/` - páginas do Next.js
- `components/` - componentes React
- `pages/api/products.js` - endpoint de produtos
- `tailwind.config.js` - configuração do Tailwind
- `postcss.config.js` - configuração do PostCSS

## Rodando localmente

1. Instale as dependências:
```
npm install
```
2. Crie o arquivo `.env.local` com suas chaves Amazon e Wix:
```
AMAZON_ACCESS_KEY=...
AMAZON_SECRET_KEY=...
AMAZON_ASSOCIATE_TAG=...
WIX_TOKEN=...
WIX_USER_ID=...
```
3. Rode o projeto:
```
npm run dev
```
Acesse `http://localhost:3000`.

## Deploy

O projeto pode ser deployado no Vercel. Configure as variáveis de ambiente no painel do Vercel, sem subir `.env.local` para o GitHub.