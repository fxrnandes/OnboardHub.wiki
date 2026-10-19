# Qualidade e monitoramento

## Testes automatizados (TDD)

| | Ferramentas | Testes | Cobertura mínima exigida | Cobertura atual |
|---|---|---|---|---|
| Backend | Vitest + Supertest, contra PostgreSQL real | 115 | 75% | ~98% |
| Frontend | Vitest + Testing Library (jsdom) | 66 | 25% | ~95% |

- Os testes da API sobem a aplicação de verdade e usam um banco de teste recriado a cada execução, incluindo testes de **isolamento entre empresas**.
- Os testes das telas simulam o uso real: digitar, clicar e conferir o que aparece, com a API simulada.
- O CI falha se a cobertura ficar abaixo do mínimo.

## Análise estática — SonarCloud

Painel: https://sonarcloud.io/summary/overall?id=fxrnandes_OnboardHub

- Roda a cada push e em todo pull request, junto com a cobertura dos testes do backend e do frontend.
- Quality gate: **Sonar way**.
- Situação na configuração (18/10/2026): quality gate **aprovado**, nota **A** em segurança, confiabilidade e manutenibilidade, 0% de duplicação e 0 problemas bloqueantes ou graves.
- Na configuração inicial, os 7 apontamentos graves foram corrigidos: senha do banco de teste no pipeline, ações do GitHub sem versão fixa (agora presas ao commit) e uma ordenação sem comparador.

## Monitoramento — New Relic

- A API em produção roda com o agente oficial do New Relic (APM), carregado na inicialização do contêiner.
- Acompanha **tempo de resposta**, **vazão**, **taxa de erro** e **consultas ao PostgreSQL** por rota.
- Respostas 5xx são registradas como erro; respostas esperadas (como 401 de senha errada) não.
- O Docker consulta `/health` a cada 30 segundos, então o painel também mostra se a API está no ar.
- O agente só roda em produção e fica desligado se a chave de licença não estiver configurada.

## Segurança

- Senhas com hash **bcrypt**; sessão por **JWT** assinado.
- Validação de todas as entradas com **Zod**.
- SQL sempre parametrizado.
- Isolamento entre empresas no código e no banco (chaves estrangeiras compostas).
- Convites guardados como hash, com validade e revogação.
- HTTPS em produção; segredos apenas nos secrets do GitHub.
