# Node Express TypeScript Boilerplate

Boilerplate pronto para produção com Node.js, Express, TypeScript, ESLint, Prettier e Husky.

## Stack

- **Runtime:** Node.js + Express
- **Language:** TypeScript
- **Linting:** ESLint 9 (flat config) + Prettier
- **Git Hooks:** Husky + lint-staged
- **Build:** tsup
- **Dev:** tsx (hot reload)

## Estrutura

```
src/
├── config/        # Variáveis de ambiente e configurações
├── controllers/   # Controllers das rotas
├── middlewares/    # Middlewares (error handler, auth, etc.)
├── routes/        # Definição de rotas
├── services/      # Regras de negócio
├── utils/         # Utilitários (AppError, helpers)
├── app.ts         # Setup do Express
└── server.ts      # Entry point
```

## Quick Start

```bash
# Clonar e instalar
git clone https://github.com/SEU_USER/node-express-ts-boilerplate.git
cd node-express-ts-boilerplate
npm install

# Configurar env
cp .env.example .env

# Rodar em dev
npm run dev

# Build
npm run build
npm start
```

## Scripts

| Comando          | Descrição                        |
| ---------------- | -------------------------------- |
| `npm run dev`    | Dev server com hot reload        |
| `npm run build`  | Build para produção              |
| `npm start`      | Roda o build                     |
| `npm run lint`   | Lint + auto fix                  |
| `npm run format` | Formata com Prettier             |

## Endpoints

- `GET /api/health` — Health check

## Usando como Template

1. No GitHub, clique em **"Use this template"**
2. Ou clone e remova o `.git`:
   ```bash
   git clone https://github.com/SEU_USER/node-express-ts-boilerplate.git meu-projeto
   cd meu-projeto
   rm -rf .git
   git init
   ```

## License

MIT
