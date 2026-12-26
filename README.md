# Fruit Shop

Loja de frutas feita com Next.js (App Router). O catálogo vem do Stripe e o pagamento é feito pelo Stripe Checkout. A interface está disponível em português e em inglês.

## Stack

- [Next.js 16](https://nextjs.org/) (App Router, `use cache`) e React 19
- [Tailwind CSS 3](https://tailwindcss.com/)
- [Zustand](https://zustand-demo.pmnd.rs/) para o carrinho e o idioma
- [Stripe](https://stripe.com/docs) para catálogo (produtos e preços) e checkout

## Pré-requisitos

- Node.js 22.x
- Uma conta Stripe (o modo de teste basta) com alguns produtos e preços ativos

## Como rodar

1. Instale as dependências:

   ```bash
   npm install
   ```

2. Crie um arquivo `.env.local` na raiz com a chave secreta do Stripe:

   ```bash
   STRIPE_SECRET=sk_test_...
   ```

   Sem uma chave válida, o catálogo, o `npm run build` e o checkout falham (sem a variável o erro é `STRIPE_SECRET is not configured`). O arquivo `.env.local` é ignorado pelo Git.

3. Inicie o servidor de desenvolvimento e abra [http://localhost:3000](http://localhost:3000):

   ```bash
   npm run dev
   ```

## Scripts

| Comando         | O que faz                              |
| --------------- | -------------------------------------- |
| `npm run dev`   | Servidor de desenvolvimento            |
| `npm run build` | Build de produção (exige uma `STRIPE_SECRET` válida) |
| `npm start`     | Serve o build de produção              |
| `npm run lint`  | Roda o ESLint                          |

## Como funciona

- `app/lib/catalog.js` busca os preços ativos no Stripe e mantém o resultado em cache.
- `app/api/checkout/route.js` valida o carrinho (apenas preços do catálogo, quantidade de 1 a 10) e cria a sessão do Stripe Checkout.
- `app/lib/i18n.js` concentra os textos em português e inglês.

## Deploy

O projeto roda na [Vercel](https://vercel.com/). Defina `STRIPE_SECRET` nas variáveis de ambiente do projeto antes do deploy.
