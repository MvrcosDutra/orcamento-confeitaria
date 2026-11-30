# Sprint 3 — Estabilização e apresentação

**Objetivo da sprint:** comprovar a qualidade do sistema e preparar a entrega final: plano de
teste, roteiros de teste executados com evidências, teste de usabilidade com 3 participantes,
README e arquitetura atualizados, e a apresentação final com demonstração.

Nesta sprint não entram funcionalidades novas. O código só muda se o teste de usabilidade ou os
roteiros encontrarem um problema que precise de correção antes da entrega.

## Itens da sprint

| Item | Responsável | Status |
|---|---|---|
| Fechamento da Sprint 2 e planejamento da Sprint 3 | Marcos Gabriel Dutra | ✅ Concluído |
| Plano de teste (`docs/testes/plano-de-teste.md`) | Isabella Castro Garcia | ✅ Concluído |
| Execução dos roteiros RT-01 a RT-06 com evidências | Isabella Castro Garcia | ✅ Concluído (6 de 6 aprovados) |
| Teste de usabilidade com 3 participantes (`docs/testes/usabilidade.md`) | Lavínia Oliveira Silva e Frederico Carvalho Truocchio | ⚠️ Planejado, não executado |
| README final e documento de arquitetura atualizado | Frederico Carvalho Truocchio | ✅ Concluído |
| Apresentação final (`/slides`) e roteiro da demonstração | Marcos Gabriel Dutra | ✅ Concluído |
| Fechamento da Sprint 3 | Marcos Gabriel Dutra | Em andamento |

## Ordem de trabalho

1. O PR de fechamento da Sprint 2 entra no `main` primeiro (ele altera o README).
2. Depois dele, plano e roteiros, usabilidade e README/arquitetura são independentes: cada um
   mexe em arquivos diferentes.
3. A apresentação é montada por último, com os resultados dos testes e da usabilidade.

## Definição de pronto (DoD)

Documento no lugar indicado pela especificação, evidências salvas em `docs/testes/evidencias/`,
`mvn test` passando no `main` e PR aprovado por outro integrante antes do merge.

## Checklist de fechamento

- [x] Plano de teste preenchido
- [x] Pelo menos 5 roteiros de teste executados, com evidências
- [ ] Teste de usabilidade com 3 participantes e conclusões
- [x] README completo e atualizado
- [x] Slides na pasta `/slides` ([`apresentacao-final.pdf`](../../slides/apresentacao-final.pdf)) e roteiro da demonstração
- [x] `mvn test` passando no `main` e cobertura do pacote `service` ≥ 80%
- [x] Todas as issues da Sprint 3 fechadas
- [ ] Apresentação enviada no HUB

## Revisão da sprint

- **Entregue:** plano de teste; 6 roteiros de teste executados, todos aprovados, com print de cada um em `docs/testes/evidencias/`; README e documento de arquitetura atualizados; slides da apresentação final em `slides/`; planejamento completo do teste de usabilidade (objetivo, hipóteses, 5 tarefas, critérios de sucesso e tempos alvo). No `main`: 92 testes passando e 98,9% de cobertura no pacote `service`.
- **Não entregue / motivo:** a execução do teste de usabilidade com 3 participantes não foi realizada até a entrega; o documento registra o planejamento e deixa a execução como próximo passo. Por causa do prazo, os trabalhos desta sprint foram unidos ao `main` sem pull request revisado.

## Retrospectiva

- **Manter:** testes automatizados nas fronteiras das regras e roteiros manuais com evidência; divisão do trabalho por arquivos, que evita conflitos.
- **Parar:** deixar o trabalho da sprint para os últimos dias; copiar textos do PDF, o que voltou a quebrar a formatação de um arquivo; juntar trabalho no `main` sem revisão.
- **Começar:** combinar prazos internos com folga antes da entrega; agendar o teste de usabilidade logo no início da sprint; rodar os testes automaticamente em cada pull request.
