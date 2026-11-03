# API

API REST em JSON. Em produção fica em `https://onboardhub-api.northcentralus.cloudapp.azure.com/api`; localmente, em `http://localhost:3333` (o frontend acessa por `/api`, que o Vite encaminha).

## Autenticação

Rotas protegidas exigem o cabeçalho `Authorization: Bearer <token>`. O token JWT é devolvido no cadastro, no login e no aceite de convite, e vale por 1 dia. A cada requisição o usuário é recarregado do banco, então mudanças de papel ou remoção valem na hora. Cada token carrega a versão de sessão do usuário; trocar a senha incrementa essa versão e invalida todos os tokens anteriores.

## Erros

Todas as respostas de erro seguem o mesmo formato:

```json
{ "error": { "code": "validation_error", "message": "Dados inválidos.", "details": [{ "field": "email", "message": "E-mail inválido." }] } }
```

| Status | Quando |
|---|---|
| 400 | Dados inválidos (`details` traz o erro de cada campo) ou regra de negócio violada |
| 401 | Sem token, token inválido ou credenciais erradas |
| 403 | Papel sem permissão para a ação |
| 404 | Recurso não existe ou é de outra empresa |
| 409 | Conflito (e-mail já cadastrado, cargo repetido, último master) |
| 410 | Convite expirado, aceito ou revogado |

## Rotas

Papéis: **M** = master · **G** = gestor · **C** = colaborador · — = pública

### Saúde e autenticação

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/health` | — | Verifica se a API está no ar |
| POST | `/auth/signup` | — | Cadastra empresa e usuário master |
| POST | `/auth/login` | — | Login por e-mail e senha |
| GET | `/auth/me` | M G C | Usuário e empresa da sessão |
| PATCH | `/auth/me` | M G C | Altera o próprio nome |
| PUT | `/auth/password` | M G C | Troca a senha (exige a atual), encerra as outras sessões e devolve um token novo |
| POST | `/auth/password-resets` | — | Envia por e-mail o link para criar uma nova senha. Responde `202` mesmo se o e-mail não tiver conta, para não revelar quem está cadastrado |
| GET | `/auth/password-resets/:token` | — | Mostra para qual e-mail é o link (`404` inexistente, `410` usado ou vencido) |
| POST | `/auth/password-resets/:token` | — | Define a nova senha, encerra as sessões antigas e devolve um token novo |

### Equipe

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/job-roles` | M G C | Lista cargos com a quantidade de pessoas |
| POST | `/job-roles` | M | Cria cargo |
| PATCH | `/job-roles/:id` | M | Renomeia cargo |
| DELETE | `/job-roles/:id` | M | Exclui cargo (as pessoas ficam sem cargo) |
| GET | `/members` | M G | Lista pessoas da empresa |
| PATCH | `/members/:id` | M | Altera papel e/ou cargo (não permite remover o último master) |
| DELETE | `/members/:id` | M | Remove pessoa (não permite remover a si mesmo) |
| GET | `/invites` | M | Lista convites com situação |
| POST | `/invites` | M | Cria convite e devolve o link |
| DELETE | `/invites/:id` | M | Revoga convite pendente |
| GET | `/invites/token/:token` | — | Prévia do convite (empresa, papel, cargo) |
| POST | `/invites/token/:token/accept` | — | Aceita o convite e cria a conta |

### Trilhas (gestão)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/trails` | M G | Lista trilhas com contagens e cargos |
| POST | `/trails` | M G | Cria trilha |
| GET | `/trails/:id` | M G | Trilha completa com módulos e passos |
| PATCH | `/trails/:id` | M G | Altera título e descrição |
| DELETE | `/trails/:id` | M G | Exclui trilha |
| POST | `/trails/:id/duplicate` | M G | Duplica como rascunho |
| POST | `/trails/:id/publish` | M G | Publica (exige ao menos um passo; avisa se não houver cargo) |
| POST | `/trails/:id/unpublish` | M G | Volta para rascunho |
| PUT | `/trails/:id/job-roles` | M G | Define os cargos da trilha |
| POST | `/trails/:id/modules` | M G | Adiciona módulo |
| PUT | `/trails/:id/modules/order` | M G | Reordena módulos |
| PATCH | `/modules/:id` | M G | Renomeia módulo |
| DELETE | `/modules/:id` | M G | Exclui módulo e seus passos |
| POST | `/modules/:id/steps` | M G | Adiciona passo (texto, link, vídeo ou imagem) |
| PUT | `/modules/:id/steps/order` | M G | Reordena passos |
| PATCH | `/steps/:id` | M G | Edita passo |
| DELETE | `/steps/:id` | M G | Exclui passo |

### Minhas trilhas e relatórios

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/my/trails` | M G C | Trilhas publicadas do cargo do usuário, com progresso |
| GET | `/my/trails/:id` | M G C | Trilha com passos concluídos e o passo para retomar |
| POST | `/my/steps/:id/complete` | M G C | Marca passo como concluído |
| DELETE | `/my/steps/:id/complete` | M G C | Desmarca passo |
| GET | `/reports/progress` | M G | Progresso por pessoa e resumo por trilha (`?trailId=` opcional) |
| GET | `/reports/progress.csv` | M G | Mesmo relatório em CSV |
