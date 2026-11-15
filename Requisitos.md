# Requisitos

Legenda da situação: ✅ implementado · 🟡 parcial · ⏳ planejado · ➖ fora do escopo deste semestre

## Perfis de usuário

| Perfil | Na interface | O que pode fazer |
|---|---|---|
| `master` | Administrador | Dono da conta. Gerencia pessoas, cargos e convites, monta trilhas e acompanha o painel. |
| `gestor` | Gestor | Monta e publica trilhas, convida colaboradores, vê a equipe e acompanha o painel. Não gerencia a conta. |
| `colaborador` | Colaborador | Percorre as trilhas do seu cargo e registra o próprio progresso. |

Qualquer perfil com cargo atribuído também vê as trilhas do seu cargo em "Minhas trilhas".

## Requisitos funcionais

Priorização pelo método MoSCoW.

| ID | Requisito | Prioridade | Situação |
|---|---|---|---|
| RF01 | Cadastrar empresa e criar a conta do usuário master | Deve ter | ✅ |
| RF02 | Autenticar usuários por e-mail e senha, com recuperação de senha | Deve ter | ✅ Link por e-mail válido por 1 hora e de uso único |
| RF03 | Controlar o acesso por papel (master, gestor, colaborador) | Deve ter | ✅ Validado na API e na interface |
| RF04 | Convidar usuários por link ou e-mail | Deve ter | ✅ Convite por e-mail (SMTP) ou por link, com papel, cargo (obrigatório para colaborador), validade de 7 dias, reenvio e revogação. O gestor convida colaboradores |
| RF05 | Cadastrar cargos dentro da empresa | Deve ter | ✅ |
| RF06 | Criar, editar, duplicar e excluir trilhas | Deve ter | ✅ |
| RF07 | Organizar a trilha em módulos e passos, com ordenação | Deve ter | ✅ Modos Lista e Fluxo |
| RF08 | Adicionar ao passo conteúdo em vídeo, imagem, texto e link | Deve ter | ✅ Vídeo do YouTube/Vimeo incorporado ou arquivo enviado |
| RF09 | Fazer upload de mídia com validação de formato e tamanho | Deve ter | ✅ Imagem até 10 MB e vídeo até 200 MB, formato conferido pelo conteúdo do arquivo, limite de 2 GB por empresa, armazenados no Azure Blob Storage |
| RF10 | Publicar e despublicar uma trilha | Deve ter | ✅ Não publica trilha sem passos |
| RF11 | Atribuir uma trilha a um ou mais cargos | Deve ter | ✅ |
| RF12 | Exibir ao colaborador apenas as trilhas atribuídas ao seu cargo | Deve ter | ✅ |
| RF13 | Percorrer a trilha com navegação entre os passos | Deve ter | ✅ |
| RF14 | Marcar um passo como concluído e registrar o progresso | Deve ter | ✅ Inclui desmarcar |
| RF15 | Retomar a trilha a partir do último passo visto | Deveria ter | ✅ Abre no primeiro passo pendente |
| RF16 | Exibir ao gestor um painel de progresso por pessoa e por trilha | Deve ter | ✅ Indicadores, filtros e alerta de quem está parado |
| RF17 | Exportar o relatório de conclusão em CSV | Poderia ter | ✅ |
| RF18 | Editar o próprio perfil e trocar a senha | Deveria ter | ✅ Ao trocar a senha, as outras sessões são encerradas |
| RF19 | Emitir certificado de conclusão da trilha | Não terá agora | ➖ |
| RF20 | Comentar ou tirar dúvidas dentro de um passo | Não terá agora | ➖ |
| RF21 | Ver e editar os dados da empresa | Deveria ter | ✅ O administrador altera o nome; o CNPJ identifica a empresa e não muda |
| RF22 | Excluir a própria conta | Deve ter | ✅ Pede a senha; o último administrador exclui a empresa inteira, com os arquivos |

## Requisitos não funcionais

| ID | Requisito | Situação |
|---|---|---|
| RNF01 | Interface responsiva, funcionando em desktop e celular | ✅ No celular, listas e tabelas viram cartões e o índice da trilha fica recolhido |
| RNF02 | Os dados de uma empresa não podem ser acessíveis a outra | ✅ Toda consulta filtra por empresa e as chaves estrangeiras compostas `(company_id, id)` impedem ligar registros de empresas diferentes; coberto por testes de isolamento |
| RNF03 | Telas principais carregando em menos de três segundos | 🟡 API responde em poucos milissegundos (New Relic); medição das telas com Lighthouse planejada |
| RNF04 | Vídeos nunca armazenados no banco de dados | ✅ Arquivos enviados ficam no Azure Blob Storage (contêiner privado, links temporários de 3 horas) ou são referenciados por URL; o banco guarda só os metadados |
| RNF05 | Senhas nunca armazenadas em texto plano | ✅ Hash bcrypt; sessão por JWT (HS256, 1 dia); limite de tentativas no login e na recuperação de senha |
| RNF06 | Custo de infraestrutura zero durante o desenvolvimento | ✅ Azure for Students, GitHub Actions, SonarCloud e New Relic em planos gratuitos |
| RNF07 | Código versionado em Git, com histórico de commits | ✅ |
| RNF08 | Interface em português do Brasil | ✅ |
| RNF09 | Acessibilidade mínima: contraste e navegação por teclado | 🟡 Rótulos, foco visível e atributos ARIA nos formulários; revisão completa planejada |
| RNF10 | Coletar só os dados necessários e permitir excluir a conta (LGPD) | ✅ Coleta mínima (nome, e-mail, senha); a pessoa exclui a própria conta em Meu perfil |

## Fora do escopo deste semestre

Certificado de conclusão (RF19), comentários no passo (RF20), módulo institucional de RH, SDK para embutir trilhas em outros sistemas, aplicativo mobile nativo e cobrança por planos.
