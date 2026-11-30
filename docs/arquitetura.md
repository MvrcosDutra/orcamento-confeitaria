# Arquitetura

Aplicação Java de console organizada em 4 camadas. Cada camada só depende da camada abaixo dela.

```
┌─────────────────────────────────────────────────────────────────────┐
│ ui        MenuConsole, TelaLogin, TelaNovoOrcamento,                │  lê entradas e
│           TelaListaOrcamentos, TelaStatusOrcamento,                 │  exibe resultados
│           TelaEditarProduto, TelaExcluirProduto, TelaBuscarProduto  │
├─────────────────────────────────────────────────────────────────────┤
│ service   ProdutoService, OrcamentoService,                         │  casos de uso e
│           CalculadoraOrcamento, AutenticacaoService                 │  regras de negócio
├─────────────────────────────────────────────────────────────────────┤
│ infra     ProdutoRepository, OrcamentoRepository,                   │  persistência
│           AtendenteRepository (e implementações em memória)         │  (em memória)
├─────────────────────────────────────────────────────────────────────┤
│ domain    Produto, Categoria, Cliente, Orcamento, ItemOrcamento,    │  entidades do
│           StatusOrcamento, Atendente                                │  negócio
└─────────────────────────────────────────────────────────────────────┘
```

| Camada | Pacote | Responsabilidade |
|---|---|---|
| domain | `br.com.confeitaria.domain` | Entidades do negócio. O `Orcamento` também guarda as regras do próprio ciclo de vida (RN04: só sai de `PENDENTE`; RN05: vence depois de 7 dias). Não depende de nenhuma outra camada. |
| service | `br.com.confeitaria.service` | Validações e regras de negócio (RN00 a RN05) e autenticação do atendente. É onde se concentram os testes unitários (98,9% de cobertura de linhas). |
| infra | `br.com.confeitaria.infra` | Interfaces de repositório e suas implementações em memória. A implementação pode ser trocada (arquivo, banco de dados) sem alterar o `service`. |
| ui | `br.com.confeitaria.ui` | Menu de console e uma tela por funcionalidade. Não contém regra de negócio: só lê a entrada, chama o `service` e mostra o resultado ou a mensagem de erro. |

O `App` monta as dependências (repositórios → serviços → telas), cadastra o atendente de
demonstração, pede o login e só então abre o menu.

## Decisões de projeto

- **Relógio injetado:** o `OrcamentoService` recebe um `Clock` no construtor. Em produção é usado
  o relógio do sistema; nos testes, um relógio fixo. Assim as regras de antecedência (RN03) e de
  expiração (RN05) são testadas sem depender da data em que o teste roda.
- **Senha com hash:** o `AutenticacaoService` guarda apenas o hash SHA-256 da senha (RNF07). A
  `TelaLogin` encerra o sistema depois de 3 tentativas incorretas.
- **Cálculo isolado:** a `CalculadoraOrcamento` concentra as regras de valor e de prazo (RN01, RN02
  e RN03), o que permite testar cada fronteira de desconto, distância e antecedência separadamente.

## Fluxo de um orçamento

1. `TelaNovoOrcamento` lê o cliente, os itens, a data de entrega e a forma de recebimento.
2. `OrcamentoService` pede à `CalculadoraOrcamento` a validação da antecedência (RN03), o
   subtotal, o desconto (RN01) e a taxa de entrega (RN02).
3. O orçamento é salvo como `PENDENTE` no `OrcamentoRepository` e a tela mostra o resumo.
4. Pela `TelaStatusOrcamento`, o atendente aprova ou recusa o orçamento (RN04). Ao listar,
   pendentes com mais de 7 dias passam a `EXPIRADO` (RN05).

## Classes por sprint

| Sprint | domain | service | infra | ui / App |
|---|---|---|---|---|
| 0 | `Produto`, `Categoria` | `ProdutoService` | `ProdutoRepository`, `ProdutoRepositoryEmMemoria` | `MenuConsole`, `App` |
| 1 | `Cliente`, `Orcamento`, `ItemOrcamento`, `StatusOrcamento` | `CalculadoraOrcamento`, `OrcamentoService` | `OrcamentoRepository`, `OrcamentoRepositoryEmMemoria` | `TelaNovoOrcamento`, `TelaListaOrcamentos` |
| 2 | `Atendente` | `AutenticacaoService` | `AtendenteRepository`, `AtendenteRepositoryEmMemoria` | `TelaLogin`, `TelaStatusOrcamento`, `TelaEditarProduto`, `TelaExcluirProduto`, `TelaBuscarProduto` |

Total: 26 classes autorais em 4 camadas.
