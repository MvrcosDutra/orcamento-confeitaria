    # 🧪✅ Plano de Teste — Orçamento Confeitaria

    ### 📋 Convenções e status

    | Item            | Padrão ✅                                                            |
    | --------------- | ------------------------------------------------------------------- |
    | 🏷️ ID do teste | **UT-XX** (unitário) • **BDD-XX** (cenário BDD) • **RT-XX** (roteiro manual) |
    | 📌 Status       | 🟡 Planejado • 🔵 Em execução • 🟢 Passou • 🔴 Falhou • ⚫ Bloqueado |
    | ⭐ Prioridade    | 🔥 Alta • ⚠️ Média • 🟦 Baixa                                       |
    | 📎 Evidência    | Print / log / vídeo / link do PR/Issue                              |

    ***

    ### 🆔📖 Identificação e contexto

    | Campo                                       | Preencher ✍️ |
    | ------------------------------------------- | ------------ |
    | 🧩 Nome do projeto                          | Orçamento Confeitaria |
    | 📝 Objetivo do sistema (resumo)             | Montar orçamentos de confeitaria com cálculo automático do valor (desconto progressivo, taxa de entrega por distância e prazo mínimo de entrega) e acompanhar cada orçamento por status. |
    | 🎯 Público-alvo                             | Atendentes e proprietários de pequenas confeitarias. |
    | 💻 Plataforma/Tipo (console/web/mobile/API) | Console (aplicação Java em terminal). |
    | 🔗 Repositório                              | https://github.com/MvrcosDutra/orcamento-confeitaria |
    | 👥 Time/Grupo                               | Marcos Gabriel Dutra, Lavínia Oliveira Silva, Isabella Castro Garcia, Frederico Carvalho Truocchio |

    ***

    ### 🎯🧪 Objetivo do teste

    | Item                                 | Descrição 🗒️ |
    | ------------------------------------ | ------------- |
    | ✅ Objetivo geral                     | Garantir que as regras de negócio (RN00 a RN05) e as funcionalidades do sistema funcionam conforme os requisitos, que os erros de entrada são tratados com mensagens claras e que o sistema é fácil de usar pelo atendente. |
    | 📊 Metas de cobertura (se aplicável) | Mínimo de 80% das linhas nas classes do pacote `service` (relatório JaCoCo); toda regra de negócio com teste unitário nas fronteiras (análise de valor-limite); mínimo de 5 cenários BDD; mínimo de 5 roteiros manuais executados com evidência. |

    ***

    ### 📦📌 Escopo

    | Categoria                               | ✅ Em escopo | 🚫 Fora de escopo |
    | --------------------------------------- | ----------- | ----------------- |
    | 🧩 Funcionalidades                      | Login do atendente; cadastrar, listar, editar, excluir e buscar produto; criar orçamento; calcular valor; listar orçamentos; aprovar e recusar orçamento. | Sugestão de quantidades para festas (US11, opcional); emissão de PDF; envio por WhatsApp. |
    | 🧠 Regras de negócio                    | RN00 (validação de produto), RN01 (desconto progressivo), RN02 (taxa de entrega), RN03 (antecedência mínima), RN04 (ciclo de vida do orçamento), RN05 (expiração em 7 dias). | Regras configuráveis pelo proprietário. |
    | 🔌 Integrações                          | Não há integrações externas. | — |
    | 🗃️ Dados                               | Dados em memória durante a execução. | Persistência em banco de dados. |
    | 🧑‍💻 Não-funcionais (usabilidade etc.) | Usabilidade do menu (3 participantes); mensagens de erro em português; senha não guardada em texto puro (RNF07). | Desempenho e carga. |

    ***

    ### 🧰🖥️ Ambiente e ferramentas

    | Item                            | Especificação ⚙️ |
    | ------------------------------- | ---------------- |
    | 🖥️ SO                          | Windows 10/11 e Linux (GitHub Codespaces) |
    | ☕ Linguagem/Runtime             | Java 17 |
    | 🧑‍💻 IDE                       | IntelliJ IDEA Community e VS Code (GitHub Codespaces) |
    | 🧱 Build                        | Maven 3.9 |
    | ✅ Framework de testes unitários | JUnit 5.10.2 + JaCoCo 0.8.12 (cobertura) |
    | 🥒 BDD (se houver)              | Cucumber 7.18.0 (Gherkin em português) |
    | 🤖 CI (se houver)               | Não há. Os testes rodam com `mvn test` antes de cada pull request. |
    | 🗄️ Banco/Dados (se houver)     | Não há. Repositórios em memória. |

    ***

    ### 🧪🧱 Estratégia de testes (por tipo)

    | Tipo de teste         | 🎯 Objetivo | 📌 Escopo | 🛠️ Ferramenta | 👤 Responsável | 📎 Saída/Evidência |
    | --------------------- | ----------- | --------- | -------------- | -------------- | ------------------ |
    | ✅ Unitário            | Validar cada regra de negócio e validação, incluindo as fronteiras. | Classes dos pacotes `service` e `domain`. | JUnit 5 + JaCoCo | Autor de cada história | Resultado do `mvn test` e relatório `target/site/jacoco/index.html` |
    | 🌐 Sistema/End-to-End | Validar os fluxos completos pelo menu, como o atendente usa. | Roteiros RT-01 a RT-06. | Execução manual no terminal | Isabella Castro Garcia | Prints em `docs/testes/evidencias/` |
    | 🥒 BDD                | Descrever e automatizar o comportamento esperado em linguagem de negócio. | Cadastro de produto, cálculo do orçamento e status do orçamento. | Cucumber | Isabella Castro Garcia e Lavínia Oliveira Silva | Saída do `mvn test` (cenários passando) |
    | 🧑‍💻 Usabilidade     | Verificar se um atendente consegue usar o sistema sem ajuda. | Login, cadastro de produto, novo orçamento, aprovação e edição de produto. | Teste com 3 participantes | Lavínia Oliveira Silva e Frederico Carvalho Truocchio | `docs/testes/usabilidade.md` |

    ***

    ### 🧷🧭 Rastreabilidade (Requisitos x Testes)

    | ID Req | Requisito/Funcionalidade | ⭐ Prioridade     | 🔗 Fonte (Issue/PR) | 🧪 IDs de testes (UT/BDD/RT) | 📌 Status                   |
    | ------ | ------------------------ | ---------------- | ------------------- | ---------------------------- | --------------------------- |
    | RF01  | Cadastrar produto | 🔥 Alta | Issue #1 | UT-01 / BDD-01, BDD-02 / RT-03 | 🟢 Passou |
    | RF02  | Listar produtos | 🔥 Alta | Issue #2 | UT-01 / RT-03 | 🟢 Passou |
    | RF03  | Editar produto | 🔥 Alta | Issue #6 • PR #22 | UT-02 | 🟢 Passou |
    | RF04  | Excluir produto | ⚠️ Média | Issue #7 • PR #22 | UT-03 | 🟢 Passou |
    | RF05  | Buscar produto | ⚠️ Média | Issue #9 • PR #22 | UT-10 | 🟢 Passou |
    | RF06  | Criar orçamento | 🔥 Alta | Issue #3 • PRs #13 e #15 | UT-04 / RT-01, RT-06 | 🟢 Passou |
    | RF07  | Calcular valor do orçamento | 🔥 Alta | Issue #4 • PRs #14 e #16 | UT-05 / BDD-03, BDD-04, BDD-05 / RT-01, RT-05 | 🟢 Passou |
    | RF08  | Listar orçamentos | 🔥 Alta | Issue #5 • PR #17 | UT-06 / RT-02 | 🟢 Passou |
    | RF09  | Aprovar/recusar orçamento e expiração | 🔥 Alta | Issue #8 • PR #21 | UT-07 / BDD-06, BDD-07, BDD-08 / RT-02 | 🟢 Passou |
    | RF10  | Autenticar atendente | ⚠️ Média | Issue #10 • PR #23 | UT-08 / RT-04 | 🟢 Passou |

    > 🏷️ Convenção usada:
    >
    > * ✅ **UT-XX** (classe de teste unitário): UT-01 `ProdutoServiceTest`, UT-02 `ProdutoServiceEdicaoTest`, UT-03 `ProdutoServiceExclusaoTest`, UT-04 `OrcamentoServiceTest`, UT-05 `CalculadoraOrcamentoTest`, UT-06 `OrcamentoServiceListagemTest`, UT-07 `OrcamentoStatusTest` e `OrcamentoServiceStatusTest`, UT-08 `AutenticacaoServiceTest`, UT-09 `OrcamentoTest`, UT-10 `ProdutoServiceBuscaTest`
    > * 🥒 **BDD-XX** (cenário): BDD-01 e BDD-02 em `cadastro_produto.feature`, BDD-03 a BDD-05 em `calculo_orcamento.feature`, BDD-06 a BDD-08 em `status_orcamento.feature`
    > * 📝 **RT-XX** (roteiro manual): ver [roteiros-de-teste.md](roteiros-de-teste.md)

    ***

    ### 🧾🧪 Casos de teste planejados (resumo)

    | ID     | 🧪 Tipo    | 🏷️ Título | 🔐 Pré-condição | 📥 Entrada | ✅ Resultado esperado | ⭐ Prioridade | 🤖 Automatizado? |
    | ------ | ---------- | ---------- | --------------- | ---------- | -------------------- | ------------ | ---------------- |
    | UT-05  | ✅ Unitário | Desconto nas fronteiras (RN01) | — | Subtotais 299,99 / 300,00 / 599,99 / 600,00 | Descontos 0,00 / 15,00 / 30,00 / 60,00 | Alta | Sim |
    | UT-05  | ✅ Unitário | Taxa de entrega nas fronteiras (RN02) | — | Retirada, 5, 5,01, 15, 15,01 e −1 km | 0,00 / 10,00 / 20,00 / 20,00 / erro / erro | Alta | Sim |
    | UT-07  | ✅ Unitário | Expiração após 7 dias (RN05) | Orçamento pendente | Criado há 7 e há 8 dias | 7 dias continua PENDENTE; 8 dias vira EXPIRADO | Alta | Sim |
    | UT-08  | ✅ Unitário | Senha não fica em texto puro (RNF07) | — | Cadastro com senha "segredo1" | Hash de 64 caracteres, diferente da senha | Média | Sim |
    | BDD-03 | 🥒 BDD     | Desconto de 5% a partir de R$ 300 | — | 4 bolos de R$ 80, retirada | Desconto 16,00 e total 304,00 | Alta | Sim |
    | BDD-07 | 🥒 BDD     | Orçamento recusado não pode ser aprovado | Orçamento recusado | Aprovar | Mensagem de bloqueio | Alta | Sim |
    | RT-01  | 📝 Manual  | Criar orçamento com entrega | Login feito e produto cadastrado | 4 bolos de R$ 80, entrega a 10 km | Total R$ 324,00, status PENDENTE | Alta | Não |
    | RT-04  | 📝 Manual  | Bloqueio após 3 senhas erradas | Sistema aberto | 3 senhas incorretas | "Acesso bloqueado" e o sistema encerra | Média | Não |

    ***

    ### 🗃️🧪 Dados de teste

    | ID    | 🧺 Conjunto | 📝 Descrição | 🧪 Como criar | 📍 Onde armazenar | 💡 Observações |
    | ----- | ----------- | ------------ | ------------- | ----------------- | -------------- |
    | DT-01 | Produtos padrão | Bolo de chocolate (Bolo, R$ 80,00) e Brigadeiro (Doce, R$ 2,50) | Opção 1 do menu | Em memória | Cadastrar no início de cada execução, porque os dados somem ao fechar o sistema. |
    | DT-02 | Cliente padrão | Ana Souza, (31) 99999-0000 | Digitado na opção 3 | Em memória | — |
    | DT-03 | Login de demonstração | Usuário `admin`, senha `confeitaria123` | Criado automaticamente ao iniciar | `App.java` | — |
    | DT-04 | Datas de entrega | Hoje + 3 dias (pedido comum); hoje + 4 e hoje + 5 dias (bolo personalizado) | Calcular no dia da execução | — | Usar o formato dd/mm/aaaa. |
    | DT-05 | Distâncias de entrega | 5; 5,01; 10; 15; 15,01 km | Digitado na opção 3 | — | Fronteiras da RN02. |

    ***

    ### 📈✅ Resumo da execução

    | Tipo | Resultado | Evidência |
    | ---- | --------- | --------- |
    | ✅ Unitários + 🥒 BDD | 92 testes executados (84 unitários e 8 cenários BDD), 0 falhas | Saída do `mvn test` no `main` |
    | 📊 Cobertura | Pacote `service`: 98,9% das linhas • `domain`: 96,6% • `infra`: 100% | Relatório JaCoCo (`target/site/jacoco/index.html`) |
    | 📝 Roteiros manuais | 6 de 6 roteiros executados e aprovados (RT-01 a RT-06) | [roteiros-de-teste.md](roteiros-de-teste.md) e prints em [evidencias/](evidencias/) |
    | 🧑‍💻 Usabilidade | 3 participantes | [usabilidade.md](usabilidade.md) |
