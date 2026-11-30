# Orçamento Confeitaria

Sistema para criação e gerenciamento de orçamentos de uma confeitaria. O atendente cadastra
os produtos (bolos, doces, salgados e adicionais) com seus preços e, ao receber um pedido,
monta o orçamento escolhendo produtos, quantidades e personalizações. O sistema calcula
automaticamente o valor estimado aplicando as regras comerciais da confeitaria (descontos
progressivos, taxa de entrega por distância e prazo mínimo de antecedência) e registra o
orçamento para acompanhamento até ser aprovado, recusado ou expirar.

## Problema e público-alvo

Confeitarias pequenas costumam calcular orçamentos manualmente, consultando preços em
lugares diferentes e refazendo contas a cada alteração do cliente, o que gera demora e erros
de preço. O sistema é voltado ao **atendente/proprietário da confeitaria**, que centraliza
preços e regras em um só lugar e produz orçamentos rápidos, padronizados e rastreáveis.

## Funcionalidades

| Funcionalidade | Sprint | Status |
|---|---|---|
| Cadastrar produto | 0 | ✅ Concluída |
| Listar produtos | 0 | ✅ Concluída |
| Criar orçamento com itens | 1 | ✅ Concluída |
| Calcular valor do orçamento (regras de negócio) | 1 | ✅ Concluída |
| Listar orçamentos, com filtro por status | 1 | ✅ Concluída |
| Editar / excluir produto | 2 | ✅ Concluída |
| Aprovar / recusar orçamento e expiração automática | 2 | ✅ Concluída |
| Autenticar atendente | 2 | ✅ Concluída |
| Buscar produto por nome/categoria | 2 | ✅ Concluída |
| Plano de teste e roteiros de teste executados | 3 | ✅ Concluída |
| Teste de usabilidade com 3 participantes | 3 | Planejado (não executado) |

**Regras de negócio:** desconto de 5% a partir de R$ 300,00 e de 10% a partir de R$ 600,00;
taxa de entrega de R$ 10,00 até 5 km e de R$ 20,00 até 15 km (acima disso, só retirada);
antecedência mínima de 2 dias (5 dias para bolo personalizado); orçamento pendente expira
depois de 7 dias.

Detalhes em [docs/requisitos/requisitos.md](docs/requisitos/requisitos.md) e
[docs/backlog/backlog.md](docs/backlog/backlog.md).

## Tecnologias

- Java 17
- Maven
- JUnit 5 (testes unitários)
- Cucumber 7 (testes BDD em Gherkin)
- JaCoCo (cobertura de testes)
- Interface em console (terminal)

## Como executar

Pré-requisitos: JDK 17+ e Maven 3.8+ instalados (ou um GitHub Codespace aberto neste repositório).

```bash
mvn compile exec:java
```

Ao abrir, o sistema pede login. Usuário de demonstração: **admin** / senha **confeitaria123**.

## Como rodar os testes

```bash
mvn test
```

Resultado esperado: **92 testes** (84 unitários e 8 cenários BDD), sem falhas. O relatório de
cobertura é gerado em `target/site/jacoco/index.html`; o pacote `service`, onde ficam as regras
de negócio, tem 98,9% das linhas cobertas.

## Documentação

| Documento | Conteúdo |
|---|---|
| [docs/requisitos/requisitos.md](docs/requisitos/requisitos.md) | Requisitos funcionais, não funcionais e regras de negócio |
| [docs/backlog/backlog.md](docs/backlog/backlog.md) | Histórias de usuário e critérios de aceitação |
| [docs/arquitetura.md](docs/arquitetura.md) | Camadas, classes e fluxo de um orçamento |
| [docs/sprints/](docs/sprints/) | Planejamento, revisão e retrospectiva de cada sprint |
| [docs/testes/plano-de-teste.md](docs/testes/plano-de-teste.md) | Estratégia de testes e rastreabilidade requisitos × testes |
| [docs/testes/roteiros-de-teste.md](docs/testes/roteiros-de-teste.md) | Roteiros manuais executados, com evidências em [docs/testes/evidencias/](docs/testes/evidencias/) |
| [docs/testes/usabilidade.md](docs/testes/usabilidade.md) | Planejamento do teste de usabilidade (3 participantes, 5 tarefas) |
| [slides/](slides/) | Apresentação final do projeto |

## Estrutura de pastas

```
src/main/java/br/com/confeitaria/
├── domain/    # entidades (Produto, Categoria, Cliente, Orcamento, ItemOrcamento, StatusOrcamento, Atendente)
├── service/   # regras de negócio (ProdutoService, OrcamentoService, CalculadoraOrcamento, AutenticacaoService)
├── infra/     # repositórios em memória (produtos, orçamentos e atendentes)
├── ui/        # interface de console (MenuConsole, TelaLogin e uma tela por funcionalidade)
└── App.java   # ponto de entrada
src/test/java/                # testes unitários e steps do Cucumber
src/test/resources/features/  # cenários BDD (Gherkin)
docs/
├── requisitos/   # requisitos funcionais, não funcionais e regras de negócio
├── backlog/      # backlog do produto (histórias de usuário)
├── sprints/      # planejamento e revisão de cada sprint
├── testes/       # plano de teste, roteiros, usabilidade e evidências
└── arquitetura.md
slides/           # apresentação final
```

## Equipe

| Integrante | GitHub | Papel | Responsabilidade na Sprint 3 |
|---|---|---|---|
| Marcos Gabriel Dutra | [@MvrcosDutra](https://github.com/MvrcosDutra) | Scrum Master / Desenvolvedor | Planejamento, apresentação final e fechamento da sprint |
| Lavínia Oliveira Silva | [@laviniaoliveira4](https://github.com/laviniaoliveira4) | Product Owner / Desenvolvedora | Teste de usabilidade |
| Isabella Castro Garcia | [@IsaGarcia02](https://github.com/IsaGarcia02) | Desenvolvedora / Testes | Plano de teste e execução dos roteiros |
| Frederico Carvalho Truocchio | [@fredericotru](https://github.com/fredericotru) | Desenvolvedor / Documentação | README, arquitetura e apoio ao teste de usabilidade |

## Gestão do projeto

O backlog e o andamento das sprints estão no quadro do GitHub Projects (colunas **Backlog**,
**Em Progresso**, **Em Revisão** e **Concluído**). Toda entrega é rastreável por issue e pull
request, e cada pull request é revisado por outro integrante antes do merge.

## Licença

Projeto acadêmico desenvolvido na disciplina Gestão e Qualidade de Software (UNA).
