# Atividade 02 — Lidando com o desbalanceamento de classes (vinho)

**Disciplina:** POS.1036 — Introdução ao Aprendizado de Máquina · **Professor:** Alexandre Lima · **Avaliada:** sim

## Enunciado

Está na última célula do [estudo de caso do vinho](../../material/estudo_de_caso_wine_dataset.ipynb), no material do professor. Em resumo:

- aplicar, só no conjunto de treino, 2 estratégias de sobreamostragem: **A)** replicação aleatória (*Random Oversampling*) e **B)** SMOTE;
- comparar com o baseline, por validação cruzada: acurácia geral, Macro F1 e recall das notas 3, 4, 8 e 9, e a matriz de confusão;
- entregar como notebook Jupyter ou Colab.

## Arquivos

- [atividade-02-desbalanceamento-vinho.ipynb](atividade-02-desbalanceamento-vinho.ipynb): o ponto de partida, uma cópia do estudo de caso do professor. A resolução (as duas estratégias, com conclusões) está no fim.

## Como rodar

O notebook baixa o dataset do UCI pelo `ucimlrepo` (id 186). O SMOTE e o *Random Oversampling* vêm do pacote `imbalanced-learn`.
