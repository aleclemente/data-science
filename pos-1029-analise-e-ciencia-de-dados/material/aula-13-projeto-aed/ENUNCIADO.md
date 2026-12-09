# Projeto AED — Aula 13 (enunciado do AVA)

Transcrito pelo Alexandre em 30/11/2026. Aberto em 30/11/2026, 00:00. **Vencimento no AVA: segunda-feira, 14/12/2026, 23:59** (o próprio texto do enunciado diz 11/12/2026, 23:59; vale a data das condições de conclusão do AVA, a confirmar com o professor).

**Projeto AED — Análise Exploratória de um Dataset Real (Avaliação da Unidade 3)**

Escolha um dataset real e público (Kaggle, IBGE, dados.gov.br ou outra fonte aberta) com pelo menos 500 linhas e 6 colunas, com variáveis numéricas e categóricas, e faça uma AED completa usando o notebook-modelo `Aula13_Projeto_AED_Modelo.ipynb` (no pacote da aula). Não vale usar o dataset do exemplo (aluguéis), os datasets das aulas nem datasets "de brinquedo" (Iris, Titanic, tips). Trabalho individual.

Requisitos e critérios (100 pontos):

- **Dataset e perguntas (10 pts):** fonte com link, licença, descrição, dicionário de dados e 2 a 4 perguntas norteadoras.
- **Diagnóstico e limpeza (20 pts):** tipos, faltantes (inclusive disfarçados), duplicatas, categorias e valores extremos; tabela de decisões justificadas; contagem antes × depois; pelo menos 3 `assert`.
- **Estatística descritiva (15 pts):** tendência central e dispersão (incluindo CV e IQR), comparação entre grupos e correlação (Pearson e/ou Spearman), com comentários.
- **Visualizações comentadas (30 pts):** pelo menos 5 gráficos de tipos diferentes, com título, eixos com unidade e legenda, cada um seguido de uma Leitura de 2 a 4 linhas com números.
- **Conclusões preliminares (15 pts):** achados (com números), hipóteses, limitações e próximos passos, sem confundir associação com causa.
- **Organização e reprodutibilidade (10 pts):** notebook executado do início ao fim sem erros, caminhos relativos, Markdown claro; dataset limpo e dicionário de dados exportados em `saida/`.

**O que enviar:** um arquivo .zip com (1) o notebook executado, com seu nome no arquivo (ex.: `ProjetoAED_MariaSilva.ipynb`); (2) a pasta `dados/` com o dataset original — ou, se passar de 20 MB, o link e as instruções para baixá-lo no início do notebook; (3) a pasta `saida/` com o dataset limpo e o dicionário de dados. Recomendado: link do repositório Git (GitHub/GitLab) no cabeçalho do notebook.

Detalhes, exemplo comentado e erros comuns: apostila da Aula 13 (Partes I a III), `Aula13_Projeto_AED_Apostila.pdf`.
