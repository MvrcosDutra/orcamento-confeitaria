# 🧑‍💻✅ Teste de Usabilidade — Orçamento Confeitaria

**Situação:** teste planejado. A execução com participantes **não foi realizada** até a entrega
(30/11/2026); por isso as seções de resultados abaixo estão vazias. Responsáveis pela condução:
Lavínia Oliveira Silva (facilitadora) e Frederico Carvalho Truocchio (observador).

***

### 🎯 Objetivo do teste

| Item                              | Preencher ✍️ |
| --------------------------------- | ------------ |
| 🎯 Objetivo                       | Avaliar se uma pessoa que nunca usou o sistema consegue, sem ajuda, fazer as tarefas principais de um atendente de confeitaria: entrar no sistema, cadastrar um produto, montar um orçamento, aprová-lo e corrigir o preço de um produto. |
| ✅ Hipóteses (o que esperamos)     | <p>(H1) Os participantes concluem cada tarefa sem ajuda e dentro do tempo alvo.<br>(H2) O menu numerado é fácil de entender e de navegar.<br>(H3) As mensagens de erro (data, distância, preço) explicam o que fazer.<br>(H4) O resumo do orçamento deixa claro como o total foi calculado.</p> |
| 📌 Escopo (telas/funcionalidades) | Login, cadastrar produto (opção 1), novo orçamento (opção 3), aprovar orçamento (opção 5) e editar produto (opção 6). |

***

### 2) 👥 Participantes (perfil)

Previsto: 3 participantes de fora do grupo, sem experiência com o sistema, de perfis variados
(por exemplo, alguém que trabalha com atendimento ou comércio, alguém que usa o computador só para
o básico e alguém mais acostumado com computador). Para preservar a privacidade, o registro seria
só do perfil, sem nomes.

> Execução não realizada: nenhum participante foi testado.

***

### ⚙️ Ambiente e preparação

| Item              | Descrição 🧰                        |
| ----------------- | ----------------------------------- |
| 💻 Dispositivo    | Notebook |
| 🌐 Ambiente       | Sala silenciosa |
| 🧪 Versão testada | `main` (sistema aberto com `mvn -q compile exec:java`, reiniciado a cada participante) |
| 🎥 Gravação       | Não previsto (somente anotações e prints) |
| 📎 Evidências     | Previstas: ficha de anotação de cada sessão e print da tela final da tarefa T3 (não geradas, pois o teste não foi executado) |

***

### 🧩 Tarefas (roteiro do teste)

> As tarefas são lidas para o participante como objetivos, sem dizer qual opção do menu usar.
> Antes da T3, se a T2 não tiver sido concluída, a facilitadora cadastra o produto.

| 🏷️ Tarefa | 📝 Descrição | 🎯 Sucesso (critério) | ⏱️ Tempo alvo | ⭐ Prioridade |
| ---------- | ------------ | --------------------- | ------------- | ------------ |
| T1         | Entrar no sistema com o usuário `admin` e a senha `confeitaria123`. | Aparece "Bem-vindo(a), admin!" e o menu. | 00:30 | 🔥 Alta |
| T2         | Cadastrar o produto "Brigadeiro gourmet", da categoria Doce, por R$ 3,50. | Aparece "Produto cadastrado com código ...". | 01:30 | 🔥 Alta |
| T3         | A cliente Carla Mendes, telefone (31) 98888-1234, quer 100 brigadeiros gourmet entregues daqui a 3 dias, a 8 km da loja. Monte o orçamento e diga o valor total. | Orçamento criado e o participante informa o total de R$ 352,50. | 03:00 | 🔥 Alta |
| T4         | A cliente aceitou. Registre que o orçamento da Carla foi aprovado. | Aparece "Orçamento nº 1 agora está APROVADO." | 01:00 | ⚠️ Média |
| T5         | O preço do Brigadeiro gourmet subiu para R$ 3,80. Atualize o produto. | Aparece "Produto atualizado." e a lista de produtos mostra R$ 3,80. | 01:30 | 🟦 Baixa |

***

### 📊 Resultados por participante e tarefa

Não há resultados: a execução não foi realizada. Para cada participante e tarefa seriam
registrados o status (✅ concluiu, ⚠️ concluiu com ajuda, ❌ não concluiu), o tempo, o número de
erros, as dificuldades observadas e os comentários, comparando o tempo com o tempo alvo acima.

***

### ⭐ Questionário rápido (pós-teste)

Não aplicado. Ao final de cada sessão, o participante daria notas de 0 a 10 para facilidade,
clareza e velocidade e diria o que mais gostou e o que melhoraria.

***

### 🧠 Achados e melhorias (priorização)

Sem execução, não há achados com dados de participantes. Pontos que o próprio grupo já
identificou ao preparar as tarefas e que o teste deveria verificar:

| 🧩 Ponto a verificar | 📍 Tarefa | ✅ O que observar |
| -------------------- | -------- | ---------------- |
| A opção de editar pede o código do produto sem mostrar a lista | T5 | Se o participante sabe onde descobrir o código (opção 2 ou 8) |
| A data de entrega é digitada no formato dd/mm/aaaa | T3 | Se o participante entende o formato sem ajuda |
| A distância é pedida só depois de escolher "Entrega" | T3 | Se o participante informa o número sem a unidade "km" |

***

### ✅ Conclusão e decisão

| Item                          | Resultado 📝 |
| ----------------------------- | ------------ |
| ✅ Principais pontos positivos | Não avaliados: o teste não foi executado. |
| ⚠️ Principais dificuldades    | Não avaliadas: o teste não foi executado. |
| 🛠️ Top 3 melhorias           | A definir com os resultados do teste. |
| 🟢 Go/No-Go para entrega      | Sem decisão baseada em usuários. A entrega se apoia nos testes automatizados (92 testes) e nos 6 roteiros executados. |
| 📎 Próximo passo              | Aplicar as 5 tarefas com 3 participantes, usando a ficha de anotação, e preencher este documento com os resultados reais. |
