<div align="center">

# SGP — Sistema de Gestão de Pessoas

**Front-end** do sistema de gestão de pessoas da CONFRADAC — Confederação de Igrejas.

<img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
<img src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
<img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />

[**Demo**](https://sgp-front-one.vercel.app) · [Reportar problema](../../issues)

</div>

![Dashboard do SGP](assets/dashboard.png)

## Sobre

Interface administrativa para acompanhar a estrutura organizacional de uma confederação de igrejas: **regionais**, **igrejas**, **congregações**, **membros** e **ENOADs** (encontros). O painel reúne os indicadores gerais e dá acesso rápido a cada cadastro.

Este repositório contém apenas o front-end. A API é um serviço separado em Django REST (`SGP`), consumido via `wretch` com middleware de sessão.

## Funcionalidades

- Painel com total de membros, igrejas, grupos, regionais e ENOADs
- Hierarquia organizacional navegável (confederação → ENOAD → igreja → membro)
- Cadastro, edição, listagem e detalhe de regionais, igrejas, congregações, membros e ENOADs
- Busca de endereço por CEP (ViaCEP)
- Formulários com React Hook Form + Zod, notificações com react-hot-toast
- Autenticação por cookie de sessão, com estado global em Zustand e cache de dados em React Query

## Stack

| Camada | Tecnologia |
| --- | --- |
| Aplicação | Next.js 16 (App Router) e React 19 |
| Linguagem | TypeScript 5 |
| Interface | Tailwind CSS 4, Radix UI, Lucide Icons |
| Estado e dados | Zustand 5, React Query 5, Wretch 3 |
| Formulários | React Hook Form 7, Zod 4, react-imask |
| Deploy | Vercel |

## Como rodar

```bash
yarn install
cp .env.example .env.local   # se existir; senão crie o arquivo
yarn dev
```

Variáveis de ambiente esperadas em `.env.local`:

| Variável | Descrição |
| --- | --- |
| `NEXT_PUBLIC_DEV_API_URL` | URL da API em desenvolvimento |
| `NEXT_PUBLIC_PROD_API_URL` | URL da API em produção |
| `NEXT_PUBLIC_SESSION_COOKIE_KEY` | Nome do cookie que guarda o token de sessão |

A aplicação sobe em <http://localhost:3000>.

## Estrutura

```
src/
├── app/              # rotas (dashboard, church, congregation, member, regionals, enoads)
├── components/       # componentes de interface
├── config/           # constantes e cliente HTTP
├── service/          # chamadas de cada domínio (churches, congregation, people, enoads...)
└── shared/           # tipos, schemas, hooks e providers
```

## Licença

Uso privado — todos os direitos reservados.
