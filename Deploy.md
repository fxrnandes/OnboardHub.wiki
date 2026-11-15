# Deploy e infraestrutura

O deploy é **100% automático**: todo push na branch `main` passa pelos testes e pela análise do SonarCloud e, se tudo passar, a nova versão sobe para produção. Não existe deploy manual.

## Infraestrutura

| Item | Configuração |
|---|---|
| Nuvem | Microsoft Azure (Azure for Students) |
| Máquina | VM `onboardhub-vm`, Ubuntu 24.04, B2ats_v2, região North Central US |
| Endereço | `onboardhub-api.northcentralus.cloudapp.azure.com` (rótulo DNS do IP público) |
| Portas abertas | 22 (SSH, usado só pelo pipeline), 80 e 443 |
| Contêineres | `web` (Caddy + React), `api` (Node.js), `db` (PostgreSQL 16 com volume) — arquivo `deploy/docker-compose.prod.yml` |
| HTTPS | Certificado automático do Caddy (Let's Encrypt) e cabeçalhos de segurança (HSTS, CSP, `X-Frame-Options`, `nosniff`, `Referrer-Policy`) — arquivo `deploy/Caddyfile` |
| Mídia | Azure Blob Storage, contêiner privado; a API gera links temporários de leitura |
| Preparação da VM | `deploy/cloud-init.yml` instala o Docker e cria a pasta `/opt/onboardhub` |

## Pipeline (GitHub Actions)

Arquivo: `.github/workflows/ci.yml`

```mermaid
flowchart LR
    push["push na main"] --> back["Backend<br/>tipos · testes · cobertura ≥ 75% · build"]
    push --> front["Frontend<br/>tipos · testes · cobertura ≥ 25% · build"]
    back --> sonar["SonarCloud<br/>análise estática + cobertura"]
    front --> sonar
    sonar --> deploy["Deploy na Azure"]
    deploy --> build["Monta as imagens<br/>onboardhub-api e onboardhub-web<br/>e publica no GHCR"]
    build --> vm["Copia o compose para a VM<br/>docker compose pull + up"]
    vm --> check["Confere /api/health<br/>e a página inicial"]
```

Em pull requests, só os testes e a análise rodam; o deploy acontece apenas na `main`.

## Segredos e variáveis

Cadastrados em **Settings → Secrets and variables → Actions** do repositório. Nenhum valor fica no código.

| Nome | Tipo | Para que serve |
|---|---|---|
| `AZURE_VM_HOST` | Secret | Endereço da VM |
| `AZURE_VM_USER` | Secret | Usuário SSH da VM |
| `AZURE_VM_SSH_KEY` | Secret | Chave privada SSH usada pelo pipeline |
| `POSTGRES_PASSWORD` | Secret | Senha do banco de produção |
| `JWT_SECRET` | Secret | Chave que assina os tokens de sessão |
| `SONAR_TOKEN` | Secret | Envio da análise para o SonarCloud |
| `NEW_RELIC_LICENSE_KEY` | Secret | Envio de métricas para o New Relic |
| `SMTP_PASS` | Secret | Senha do servidor de e-mail (opcional) |
| `AZURE_STORAGE_CONNECTION_STRING` | Secret | Acesso ao Azure Blob Storage, onde ficam imagens e vídeos enviados |
| `AZURE_STORAGE_CONTAINER` | Variável | Nome do contêiner de mídia, padrão `media` |
| `API_DOMAIN` | Variável | Domínio público usado pelo Caddy |
| `APP_URL` | Variável | Endereço do site, usado nos links de convite |
| `DEPLOY_ENABLED` | Variável | Liga ou desliga o job de deploy |
| `SMTP_HOST` | Variável | Servidor SMTP que envia os e-mails (opcional) |
| `SMTP_PORT` | Variável | Porta do SMTP, padrão `587` |
| `SMTP_USER` | Variável | Usuário do SMTP |
| `MAIL_FROM` | Variável | Remetente, ex.: `OnboardHub <nao-responda@exemplo.com>` |

Sem `SMTP_HOST`, a API não envia e-mails: o conteúdo é escrito no log do contêiner, o que serve para desenvolvimento.

Sem `AZURE_STORAGE_CONNECTION_STRING`, os arquivos enviados ficam em um volume do contêiner da API.

## Atualização sem derrubar requisições

Ao receber o sinal de parada do Docker, a API para de aceitar conexões novas, termina as requisições em andamento (até 8 segundos) e só então fecha o banco. As migrações rodam antes de a versão nova começar a atender.

## Disponibilidade

| O que confere | Como | Frequência |
|---|---|---|
| `/api/health` (API e banco) | Monitor sintético do New Relic, a partir de 3 locais (Washington, Columbus e Londres), com alerta por e-mail quando mais da metade das checagens falha | a cada 5 minutos |
| `/api/health` e página inicial | Workflow `Disponibilidade` do GitHub Actions (`.github/workflows/uptime.yml`), como reserva | agendado para 15 minutos; na prática o GitHub executa a cada poucas horas |
| Depois de cada deploy | O próprio pipeline espera a API e o site responderem | a cada deploy |

## Recriar o ambiente do zero

1. Criar uma VM Ubuntu na Azure com as portas 22, 80 e 443 abertas, usando o conteúdo de `deploy/cloud-init.yml` em **Dados personalizados**.
2. Definir um rótulo DNS no IP público da VM.
3. Cadastrar os secrets e variáveis acima no GitHub.
4. Fazer um push na `main`. O pipeline monta as imagens, sobe os contêineres e as migrações do banco rodam sozinhas quando a API inicia.
