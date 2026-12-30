# Finance

Controle financeiro pessoal, feito durante a Full Stack Week. Projeto de estudo, incompleto e sem manutenção.

## O que faz

- Entra com conta pelo [Clerk](https://clerk.com/).
- Cadastra e edita transações: depósito, despesa ou investimento, com categoria e forma de pagamento.
- Resume o mês com saldo, gráfico por tipo e gastos por categoria.

## O que falta

- A página de assinatura existe, mas está vazia. Não há cobrança.
- Não há recurso de inteligência artificial, apesar do nome original do projeto.
- O resumo e a página de transações usam os dados de todos os usuários, sem filtrar por quem entrou. Corrija isso antes de usar com dados reais.

## Tecnologias

Next.js 14, TypeScript, Prisma, PostgreSQL, Clerk, Tailwind CSS, shadcn/ui, Recharts e Zod.

## Como rodar

Você precisa do Node.js, do Docker e de uma conta no Clerk. Crie um arquivo `.env` na raiz:

| Variável | Para que serve |
| --- | --- |
| `DATABASE_URL` | Conexão com o PostgreSQL; usuário, senha e banco estão no `docker-compose.yml` |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` e `CLERK_SECRET_KEY` | Chaves do Clerk |

```bash
docker compose up -d
npm install
npx prisma migrate dev
npm run dev
```

O site abre em `http://localhost:3000`.
