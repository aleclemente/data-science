# Atividade 09 — Qualidade de dados e limpeza

**Disciplina:** POS.1029 — Análise e Ciência de Dados · **Professor:** Plácido Neto · **Avaliada:** não (exercício de treino; a avaliação da aula foi um formulário)

## Enunciado

Limpar 64 registros sintéticos de triagem de um pronto atendimento, em 8 passos: diagnóstico, duplicatas, padronização da classificação de risco, outliers pelo IQR, correção por regras de domínio, ausentes, normalização e padronização, e conferência. O ponto de partida está em [material/aula-09-qualidade-limpeza/](../../material/aula-09-qualidade-limpeza/).

## Arquivos

- [atividade-09-qualidade-limpeza.ipynb](atividade-09-qualidade-limpeza.ipynb): a solução, como foi feita.

## Como rodar

O notebook lê os dados do próprio repositório, em `../../material/aula-09-qualidade-limpeza/dados/`, e roda a partir desta pasta, com o `.venv` da raiz ([INSTRUCOES_EXECUCAO.md](../../../INSTRUCOES_EXECUCAO.md)). No Colab, a primeira célula clona o repositório e entra nesta pasta, então o botão "Open in Colab" funciona sem o Google Drive. É um exercício de treino com partes por fazer: o notebook roda os Passos 1 a 3 e para no Passo 4, porque a função dos outliers (`outliers_iqr`) ainda é um `TODO`.

A entrega rodou no Colab, lendo uma cópia dos dados no Google Drive (`/content/drive/MyDrive/aula09_qualidade_limpeza/dados/`); em 28/11 o caminho passou a ser o do repositório, com os mesmos dados. As saídas salvas são as do Colab (pandas 2): rodando com o pandas 3 do `requirements.txt`, só muda a apresentação (o tipo `str` no lugar de `object` e o uso de memória), não os números.
