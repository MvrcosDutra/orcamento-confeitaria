# Sprint 2 — Incremento

**Objetivo da sprint:** deixar o código do sistema completo e funcionando: aprovar e recusar
orçamentos (com expiração automática dos pendentes antigos), editar, excluir e buscar produtos e
exigir login do atendente; refinar a tela de orçamento; e entregar o Relatório do Projeto e o Pitch
no Ânima HUB.

Recado da professora (12/11): o código precisa estar pronto e funcionando nesta sprint; os testes
(plano, roteiros executados e usabilidade) ficam para a Sprint 3. Por isso a US09 voltou para esta
sprint e a documentação de testes foi para a próxima.

## Itens da sprint

| Item | Responsável | Issue | Status |
|---|---|---|---|
| Fechamento da Sprint 1 e planejamento da Sprint 2 | Marcos Gabriel Dutra | — | ✅ Concluído |
| Base: novas opções do menu (5 a 8) e telas vazias | Marcos Gabriel Dutra | — | ✅ Concluído |
| US08 — Aprovar ou recusar orçamento (RN04) e expiração automática (RN05) | Lavínia Oliveira Silva | #8 | ✅ Concluído |
| Cenários BDD de status do orçamento | Lavínia Oliveira Silva | #8 | ✅ Concluído |
| Refinamento: valores com vírgula e datas dd/mm/aaaa na tela de orçamento | Lavínia Oliveira Silva | #20 | ✅ Concluído |
| US06 — Editar produto | Frederico Carvalho Truocchio | #6 | ✅ Concluído |
| US07 — Excluir produto | Frederico Carvalho Truocchio | #7 | ✅ Concluído |
| US09 — Buscar produto | Frederico Carvalho Truocchio | #9 | ✅ Concluído |
| US10 — Autenticar atendente | Isabella Castro Garcia | #10 | ✅ Concluído |
| Verificação final: todas as opções do menu funcionando | Marcos Gabriel Dutra | — | ✅ Concluído |
| Relatório do Projeto e Pitch (HUB) | Marcos Gabriel Dutra | — | ✅ Concluído |

## Ordem de trabalho

1. A base entra no `main` primeiro.
2. Depois dela, US06/US07/US09, US08 e US10 são independentes e podem entrar em qualquer ordem.
3. Com tudo no `main`, a verificação final passa por todas as opções do menu antes da entrega.

## Definição de pronto (DoD)

Compila, `mvn test` passa, tem teste das regras implementadas, a issue é fechada pelo PR e **o PR
só é mesclado depois de aprovado por outro integrante** (ação da retrospectiva da Sprint 1).

## Checklist de fechamento

- [x] Issues #6, #7, #8, #9 e #10 fechadas por PR, cada PR aprovado por outra pessoa
- [x] `mvn test` passando no `main`
- [x] Cobertura do pacote `service` ≥ 80%
- [x] 8 cenários BDD passando
- [x] Verificação final feita: todas as opções do menu (0 a 8), com entradas certas e erradas
- [x] README atualizado
- [x] Relatório do Projeto e Pitch enviados no HUB

## Revisão da sprint

- **Entregue:** todos os itens planejados. US06, US07 e US09 (PR #22); US08 com expiração automática e refinamento da tela de orçamento (PR #21); US10 (PR #23); base da sprint (PR #18) e planejamento (PR #19). No `main`: 92 testes passando, 8 cenários BDD e 98,9% de cobertura no pacote `service`. A verificação final passou por todas as opções do menu, com entradas certas e erradas. Relatório do Projeto e Pitch enviados no HUB.
- **Não entregue / motivo:** nada.

## Retrospectiva

- **O que funcionou:** todos os PRs foram revisados e mesclados por outro integrante, cumprindo a ação da Sprint 1. Com a base no `main` primeiro, as três histórias foram feitas em paralelo, sem conflito.
- **O que melhorar:** a sprint começou tarde e o código foi todo feito perto da entrega. Houve também um problema de acesso ao PR da base, que atrasou a revisão.
- **Ação para a Sprint 3:** começar logo no início da sprint, conferir as datas na página da professora e confirmar que todos têm acesso ao repositório antes de abrir PRs.
