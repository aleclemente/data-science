# Atividade 05 — Laboratório Pandas II: agrupamentos e joins

**Disciplina:** POS.1029 — Análise e Ciência de Dados · **Professor:** Plácido Neto · **Avaliada:** sim (exercício prático)

## Enunciado

Responder às 10 questões do laboratório sobre as mesmas matrículas sintéticas do IFRN da Aula 04: `groupby` simples e com várias colunas, `agg` com *named aggregation*, `pivot_table`, `merge` muitos-para-um, `how="left"` × `how="inner"`, `apply` com `lambda` e com `axis=1`, *method chaining* e uma pergunta respondida com dados. O laboratório em branco e os dados estão em [material/aula-05-pandas-ii-agrupamentos-joins/](../../material/aula-05-pandas-ii-agrupamentos-joins/).

**Critérios:** código correto e legível (60%), uso adequado de `groupby`/`agg`/`pivot_table`/`merge` (20%), interpretação escrita dos resultados (20%).

## Arquivos

- [atividade-05-pandas-ii-agrupamentos-joins.ipynb](atividade-05-pandas-ii-agrupamentos-joins.ipynb): a solução, executada, como foi entregue.

## Como rodar

O notebook lê os dados do próprio repositório, em `../../material/aula-05-pandas-ii-agrupamentos-joins/dados/`, e roda a partir desta pasta, com o `.venv` da raiz ([INSTRUCOES_EXECUCAO.md](../../../INSTRUCOES_EXECUCAO.md)). No Colab, a primeira célula clona o repositório e entra nesta pasta, então o botão "Open in Colab" funciona sem o Google Drive.

A entrega rodou no Colab, lendo uma cópia dos dados no Google Drive (`/content/drive/MyDrive/aula05_laboratorio_dados/dados/`); em 28/11 o caminho passou a ser o do repositório, com os mesmos dados. As saídas salvas são as do Colab (pandas 2): rodando com o pandas 3 do `requirements.txt`, só muda a apresentação (o tipo `str` no lugar de `object` e o uso de memória), não os números.
