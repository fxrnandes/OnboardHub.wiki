# OnboardHub

Plataforma SaaS para pequenas e médias empresas estruturarem o onboarding de quem chega: trilhas organizadas em módulos e passos, segmentadas por cargo, com progresso salvo para cada pessoa e um painel para quem gerencia.

> Trabalho de Conclusão de Curso — Engenharia de Software, Centro Universitário Católica de Santa Catarina, 2026.
> Autor: **Vinicius Fernandes Carvalho**

| | |
|---|---|
| **Aplicação publicada** | https://onboardhub-api.northcentralus.cloudapp.azure.com |
| **API (health check)** | https://onboardhub-api.northcentralus.cloudapp.azure.com/api/health |
| **Análise estática** | [SonarCloud — OnboardHub](https://sonarcloud.io/summary/overall?id=fxrnandes_OnboardHub) |
| **Repositório** | https://github.com/fxrnandes/OnboardHub |
| **Versões** | https://github.com/fxrnandes/OnboardHub/releases |

## O problema

Em empresas pequenas, o onboarding depende de reuniões repetidas e de quem já está no time parar para explicar sistemas e processos. O conhecimento fica espalhado, cada pessoa nova recebe uma versão diferente da mesma explicação e ninguém sabe ao certo o que quem chegou já viu.

## A solução

- **Trilhas por cargo:** o administrador monta trilhas com passos em texto, vídeo, imagem ou link, edita em **lista** ou visualiza como **fluxo**, e publica para os cargos certos.
- **No ritmo de cada pessoa:** o colaborador vê só as trilhas do seu cargo, marca os passos concluídos e retoma de onde parou.
- **Acompanhamento:** o gestor vê quem concluiu, quem está em andamento e quem está parado há mais de uma semana, e exporta o relatório em CSV.

## Fluxos de negócio

1. **Estruturar a empresa:** cadastrar a empresa → criar cargos → convidar pessoas por e-mail ou link (com papel e cargo) → a pessoa aceita e cria a própria senha.
2. **Montar e publicar o onboarding:** criar a trilha → organizar módulos e passos → atribuir cargos → publicar.
3. **Fazer o onboarding:** o colaborador abre "Minhas trilhas" → percorre os passos → conclui → o progresso é salvo e retomado.
4. **Acompanhar:** o gestor abre o painel → filtra por trilha, situação ou pessoa → exporta o CSV.

## Páginas

- [[Requisitos]] — perfis, requisitos funcionais e não funcionais, com a situação de cada um
- [[Histórias de usuário|Historias-de-Usuario]] — histórias, critérios de aceite e situação
- [[Arquitetura]] — diagramas C4, modelo de dados e decisões técnicas
- [[API]] — rotas da API REST
- [[Como rodar localmente|Como-Rodar]]
- [[Deploy e infraestrutura|Deploy]]
- [[Qualidade e monitoramento|Qualidade-e-Monitoramento]] — testes, cobertura, SonarCloud e New Relic
- [[Design System|Design-System]]
