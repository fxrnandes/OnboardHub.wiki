# Como rodar localmente

## Pré-requisitos

- Node.js 22 ou superior
- Docker Desktop (para o PostgreSQL)
- Git

## 1. Banco de dados

Na raiz do projeto:

```bash
docker compose up -d
```

Sobe um PostgreSQL 16 em `localhost:5432` (usuário, senha e banco `onboardhub`, apenas para desenvolvimento).

## 2. API

```bash
cd backend
cp .env.example .env      # ajuste JWT_SECRET para um texto longo e aleatório
npm install
npm run db:migrate        # cria as tabelas
npm run dev               # API em http://localhost:3333
```

| Variável | Para que serve |
|---|---|
| `PORT` | Porta da API (padrão 3333) |
| `DATABASE_URL` | Conexão com o PostgreSQL |
| `JWT_SECRET` | Chave que assina os tokens de sessão |
| `APP_URL` | Endereço do frontend, usado nos links de convite |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` | Envio de e-mails (opcional). Sem `SMTP_HOST`, o e-mail aparece no terminal da API |
| `AZURE_STORAGE_CONNECTION_STRING`, `AZURE_STORAGE_CONTAINER` | Armazenamento de mídia (opcional). Sem eles, os arquivos ficam na pasta `MEDIA_DIR` (`./uploads`) |

## 3. Frontend

Em outro terminal:

```bash
cd frontend
npm install
npm run dev               # interface em http://localhost:5173
```

As chamadas para `/api` são encaminhadas para `http://localhost:3333`.

## 4. Primeiro acesso

Abra http://localhost:5173, clique em **Criar conta** e cadastre uma empresa: você entra como administrador. Para testar o colaborador, crie um cargo, gere um convite em **Equipe → Convites** e abra o link numa janela anônima.

## Testes

| Comando | Onde | O que faz |
|---|---|---|
| `npm test` | `backend/` | Testes da API contra um banco de teste real (`onboardhub_test`, recriado a cada execução) |
| `npm run test:coverage` | `backend/` | Testes com relatório de cobertura (mínimo de 75%) |
| `npm test` | `frontend/` | Testes das telas com Testing Library |
| `npm run test:coverage` | `frontend/` | Testes com relatório de cobertura (mínimo de 25%) |
