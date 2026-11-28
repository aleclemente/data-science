# Atividade 04 — Laboratório NumPy e Pandas I

**Disciplina:** POS.1029 — Análise e Ciência de Dados · **Professor:** Plácido Neto · **Avaliada:** sim (exercício prático)

## Enunciado

Responder às 10 questões do laboratório sobre as matrículas do IFRN (dados sintéticos): leitura correta do CSV, inspeção, limpeza mínima, seleção com `iloc` e `loc`, filtragem booleana, valores ausentes, coluna derivada com NumPy, cruzamento com a planilha de campi e uma pergunta respondida com dados. O laboratório em branco, os dados e o roteiro da aula estão em [material/aula-04-numpy-pandas-i/](../../material/aula-04-numpy-pandas-i/).

**Critérios:** código correto e legível (60%), uso adequado de `loc`/`iloc` e filtragem (20%), interpretação escrita dos resultados (20%).

## Arquivos

- [atividade-04-numpy-pandas-i.ipynb](atividade-04-numpy-pandas-i.ipynb): a solução, executada, como foi entregue.

## Como rodar

O notebook lê os dados do próprio repositório, em `../../material/aula-04-numpy-pandas-i/dados/`, e roda a partir desta pasta, com o `.venv` da raiz ([INSTRUCOES_EXECUCAO.md](../../../INSTRUCOES_EXECUCAO.md)). No Colab, a primeira célula clona o repositório e entra nesta pasta, então o botão "Open in Colab" funciona sem o Google Drive.

A entrega rodou no Colab, lendo uma cópia dos dados no Google Drive (`/content/drive/MyDrive/aula04_laboratorio_dados/dados/`); em 28/11 o caminho passou a ser o do repositório, com os mesmos dados. As saídas salvas são as do Colab (pandas 2): rodando com o pandas 3 do `requirements.txt`, só muda a apresentação (o tipo `str` no lugar de `object` e o uso de memória), não os números.
