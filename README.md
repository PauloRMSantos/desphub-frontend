# DespHub — Frontend

Interface web do **DespHub**, um sistema de gestão para despachantes de trânsito. Centraliza a operação do escritório: consulta de veículos, ordens de serviço, orçamentos, clientes, geração de documentos (procurações e declarações) e o controle financeiro do negócio.

Este repositório contém **apenas o frontend**. Ele conversa com a API do backend através de um proxy interno (`/api/*`), configurado por variável de ambiente.

## Funcionalidades

- **Dashboard** — visão geral de OS, clientes, veículos e orçamentos.
- **Consulta de veículo** — consulta de dados do veículo (integração via backend).
- **Ordens de serviço** — criação e acompanhamento das OS, com serviços e despesas.
- **Orçamentos** — propostas com itens de serviço e controle de status.
- **Clientes e veículos** — cadastro e gestão da base.
- **Documentos** — modelos reutilizáveis, geração assistida por IA e histórico (procurações, declarações).
- **Financeiro** — receitas, despesas e resultado por período.
- **Escritórios e usuários** — administração de escritórios e permissões.
- **Autenticação** — login, redefinição de senha e controle de acesso por permissão.

## Tecnologias

| Camada | Stack |
| --- | --- |
| Framework | [Next.js 16](https://nextjs.org) (App Router, Turbopack, `output: standalone`) |
| Linguagem | [TypeScript 5](https://www.typescriptlang.org) |
| UI | [React 19](https://react.dev) |
| Estilo | [Tailwind CSS 4](https://tailwindcss.com) |
| Ícones | [lucide-react](https://lucide.dev) |
| Utilitários | `clsx`, `tailwind-merge` |
| Gerenciador de pacotes | npm |

A comunicação com o backend é feita por um *rewrite* do Next: toda chamada a `/api/:path*` é redirecionada para `BACKEND_URL` (ver [`next.config.ts`](next.config.ts)), evitando CORS e mantendo a URL do backend fora do bundle do navegador.

## Estrutura do projeto

```
src/
├── app/            # Rotas (App Router)
│   ├── (app)/      # Área autenticada: dashboard, clientes, veículos, orders,
│   │               # budgets, documents, finance, offices, users, settings, lookup
│   ├── login/
│   └── reset-password/
├── components/     # Componentes de UI e de domínio
├── config/         # Configurações (status, enums de apoio)
├── hooks/          # Hooks reutilizáveis
├── lib/            # Utilidades e camada de dados
│   └── data/       # Chamadas à API por domínio (clients, vehicles, orders, ...)
└── types/          # Tipos TypeScript compartilhados
```

## Pré-requisitos

- **Node.js 20+** e **npm**
- Uma instância do **backend do DespHub** acessível (por padrão em `http://localhost:8080/api`)

## Como rodar

**1. Instale as dependências**

```bash
npm install
```

**2. Configure as variáveis de ambiente**

Crie um arquivo `.env.local` a partir do exemplo:

```bash
cp .env.example .env.local
```

Ajuste a URL do backend se necessário:

```properties
BACKEND_URL=http://localhost:8080/api
```

**3. Inicie o servidor de desenvolvimento**

```bash
npm run dev
```

A aplicação ficará disponível em [http://localhost:3000](http://localhost:3000).

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Sobe o servidor de desenvolvimento (hot reload). |
| `npm run build` | Gera o build de produção. |
| `npm run start` | Sobe o servidor a partir do build de produção. |

## Build de produção

```bash
npm run build
npm run start
```

O projeto usa `output: "standalone"`, gerando uma saída autossuficiente em `.next/standalone` — adequada para empacotamento em container. Garanta que `BACKEND_URL` esteja definida no ambiente de execução.

## Variáveis de ambiente

| Variável | Obrigatória | Padrão | Descrição |
| --- | --- | --- | --- |
| `BACKEND_URL` | Não | `http://localhost:8080/api` | URL base da API do backend para onde `/api/*` é redirecionado. |
