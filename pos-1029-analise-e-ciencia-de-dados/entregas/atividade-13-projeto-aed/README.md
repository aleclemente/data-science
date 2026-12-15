# Atividade 13 — Projeto AED: venda e falta de itens num restaurante

> Entregue em 09/12/2026. Corrigido depois da entrega: o README dizia 954 dias; a análise usa 816 dias de operação. O notebook é o entregue.

**Disciplina:** POS.1029 — Análise e Ciência de Dados · **Professor:** Plácido Neto · **Avaliada:** sim (trabalho final, individual, 100 pontos) · **Entregue em:** 09/12/2026

## Enunciado

Análise exploratória de dados (AED) de um dataset real, no formato do professor: apresentação do dataset e das perguntas, dicionário de dados, limpeza, ao menos 5 gráficos comentados e checagens automáticas de qualidade.

## O que foi feito

Notebook com a AED das vendas e dos cancelamentos por falta de item de um restaurante real, de abr/2024 a nov/2026 (62.967 linhas item × dia, 546 itens; a análise usa 816 dias de operação):

- proveniência, limpeza e dicionário de dados;
- 7 gráficos comentados (histograma e boxplot da receita, linha no tempo, Pareto dos itens com falta, dispersão, heatmap de Spearman, movimento por hora), em [figuras/](figuras/);
- checagens automáticas que param o notebook se um número estiver fora do esperado;
- as tabelas limpas, em [saida/](saida/).

Os mesmos dados e as mesmas regras de limpeza servem ao trabalho final de [POS.1035](../../../pos-1035-estatistica-aplicada/entregas/atividade-03-venda-perdida-por-falta/).

## Arquivos

- [ProjetoAED_AlexandreClemente.ipynb](ProjetoAED_AlexandreClemente.ipynb): o notebook entregue, com as saídas.
- [06-notebook-unico.ipynb](06-notebook-unico.ipynb): o notebook único das duas disciplinas (AED e Estatística), salvo com as saídas. Importa o módulo auxiliar `comum`, do pipeline do autor, que não está aqui: serve para leitura, não para rodar neste repositório.
- [dados/](dados/): tabelas base e validações, **pseudonimizadas** (nomes de atendentes viram códigos `AT-xxxxxx`); os arquivos brutos do sistema não estão no repositório.
- [figuras/](figuras/) e [saida/](saida/): gráficos e tabelas geradas.

## Como rodar

Crie o ambiente a partir do [requirements.txt](../../../requirements.txt) (passo a passo em [INSTRUCOES_EXECUCAO.md](../../../INSTRUCOES_EXECUCAO.md)) e rode o notebook **a partir desta pasta**, porque ele lê `dados/` e grava em `figuras/` e `saida/` por caminho relativo.

## Dados

Dados do próprio restaurante, pseudonimizados e publicados por decisão do autor, com uso acadêmico autorizado pelo dono. Sem licença aberta.
