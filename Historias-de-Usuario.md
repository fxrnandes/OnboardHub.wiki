# Histórias de usuário

Legenda: ✅ implementada · 🟡 parcial · ⏳ planejada

| ID | História | Critério de aceite | Situação |
|---|---|---|---|
| H01 | Como master, quero cadastrar minha empresa para começar a usar a plataforma. | Após o cadastro, a empresa existe e o usuário entra já autenticado como master. | ✅ |
| H02 | Como master, quero convidar pessoas por e-mail ou por link para que entrem sem eu criar senha para elas. | O convidado acessa o link, define a própria senha e passa a pertencer à empresa. | ✅ |
| H03 | Como master, quero cadastrar cargos para poder segmentar as trilhas depois. | É possível criar, renomear e excluir cargos, e atribuir um cargo a cada usuário. | ✅ |
| H04 | Como gestor, quero criar uma trilha com módulos e passos para organizar o conteúdo. | A trilha é salva com a estrutura montada e a ordem dos passos é preservada. | ✅ |
| H05 | Como gestor, quero subir um vídeo em um passo para explicar a função sem fazer reunião. | O vídeo é enviado, fica armazenado fora do banco e reproduz na visualização da trilha. | ✅ Vídeo por link do YouTube/Vimeo ou arquivo enviado (até 200 MB), guardado no Azure Blob Storage |
| H06 | Como gestor, quero publicar a trilha para que ela fique visível aos colaboradores. | Enquanto não publicada, a trilha não aparece para nenhum colaborador. | ✅ |
| H07 | Como gestor, quero atribuir a trilha a um cargo para que cada um veja o que lhe cabe. | O colaborador de outro cargo não vê a trilha na sua lista. | ✅ |
| H08 | Como colaborador, quero ver as trilhas atribuídas a mim para saber por onde começar. | A lista mostra apenas as trilhas publicadas e atribuídas ao cargo do usuário. | ✅ |
| H09 | Como colaborador, quero avançar pelos passos e marcar o que concluí. | O passo concluído fica registrado e o percentual da trilha é atualizado. | ✅ |
| H10 | Como colaborador, quero retomar de onde parei para não repetir conteúdo. | Ao reabrir a trilha, o sistema posiciona no primeiro passo não concluído. | ✅ |
| H11 | Como gestor, quero ver quem concluiu cada trilha para saber onde intervir. | O painel lista os usuários com o percentual concluído e a data da última atividade. | ✅ |
| H12 | Como usuário, quero trocar minha senha para manter minha conta segura. | A senha é alterada após confirmação e a sessão antiga deixa de valer. | ✅ |
| H13 | Como usuário, quero recuperar o acesso quando esquecer a senha. | Recebo por e-mail um link de uso único, válido por 1 hora, crio uma senha nova e as sessões antigas deixam de valer. | ✅ |
| H14 | Como usuário, quero excluir a minha conta para que meus dados deixem de existir na plataforma. | Depois de confirmar com a senha, a conta é apagada; o último administrador apaga a empresa inteira. | ✅ |
| H15 | Como master ou gestor, quero reenviar um convite para não precisar criar outro quando o link se perde. | O reenvio gera um link novo com mais 7 dias, o link antigo deixa de funcionar e o e-mail é enviado de novo. | ✅ |
| H16 | Como gestor, quero convidar colaboradores para não depender do administrador a cada contratação. | O gestor cria convites só com o papel colaborador e com cargo definido. | ✅ |
| H17 | Como master, quero corrigir o nome da empresa para que ele apareça certo para a equipe. | O nome novo aparece na hora no menu; o CNPJ não pode ser alterado. | ✅ |

## Rastreabilidade

| História | Requisitos | Onde está no código |
|---|---|---|
| H01 | RF01 | `backend/src/modules/auth`, `frontend/src/pages/SignupPage.tsx` |
| H02 | RF04 | `backend/src/modules/invites`, `frontend/src/pages/team/InvitesTab.tsx`, `frontend/src/pages/AcceptInvitePage.tsx` |
| H03 | RF05 | `backend/src/modules/job-roles`, `backend/src/modules/members`, `frontend/src/pages/team` |
| H04 | RF06, RF07 | `backend/src/modules/trails`, `frontend/src/pages/trails` |
| H05 | RF08, RF09 | `backend/src/modules/media`, `frontend/src/pages/trails/MediaPicker.tsx`, `frontend/src/pages/learning/StepContent.tsx` |
| H06, H07 | RF10, RF11 | `backend/src/modules/trails/trail.service.ts`, `frontend/src/pages/trails/TrailEditorPage.tsx` |
| H08–H10 | RF12–RF15 | `backend/src/modules/learning`, `frontend/src/pages/learning` |
| H11 | RF16, RF17 | `backend/src/modules/reports`, `frontend/src/pages/dashboard` |
| H12 | RF18 | `backend/src/modules/auth`, `frontend/src/pages/ProfilePage.tsx` |
| H13 | RF02 | `backend/src/modules/auth/password-reset.service.ts`, `backend/src/modules/mail`, `frontend/src/pages/ResetPasswordPage.tsx` |
| H14 | RF22 | `backend/src/modules/auth/auth.service.ts`, `frontend/src/pages/DeleteAccountSection.tsx` |
| H15, H16 | RF04 | `backend/src/modules/invites`, `frontend/src/pages/team/InvitesTab.tsx` |
| H17 | RF21 | `backend/src/modules/companies`, `frontend/src/pages/CompanySection.tsx` |
