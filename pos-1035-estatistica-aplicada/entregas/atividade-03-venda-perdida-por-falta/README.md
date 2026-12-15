# Atividade 03 — Trabalho final: venda perdida por falta de itens

> Entregue em 07/12/2026: só a apresentação (slides). O notebook é material de apoio e não foi entregue.

**Disciplina:** POS.1035 — Estatística Aplicada à Ciência de Dados · **Professor:** João Maria Filgueira · **Avaliada:** sim (trabalho final, individual) · **Entregue no SUAP em:** 07/12/2026

## Enunciado

Trabalho final com um dataset real, com 3 requisitos de conteúdo do professor: medidas de posição e dispersão (média, mediana, moda e desvio padrão), análises descritas, interpretadas e comentadas, e comparação de médias da mesma variável em grupos diferentes.

## O que foi feito

Pergunta: dá para estimar quanto de venda um restaurante perde quando falta item, usando só os registros do sistema de vendas?

- **H1 (confirmada):** nos 10 itens que mais faltam, a venda perdida fica entre um piso (o que o sistema registra) e um teto, com estimativa central de R$ 10,1 mil (intervalo de confiança de 95%: R$ 9,0 mil a R$ 11,3 mil), cerca de 1,9 vez o piso.
- **H2 (não confirmada):** comparando o mesmo dia da semana, os dias com falta não têm mais movimento; a falta se concentra no fim de semana, que vende cerca de 3 vezes mais.

Métodos: distribuição de frequência, medidas por grupo, intervalos de confiança, teste de permutação e correção de Holm.

## Arquivos

- [pos-1035-notebook-executado.ipynb](pos-1035-notebook-executado.ipynb): o notebook do trabalho, salvo com as saídas.
- [pos-1035-venda-perdida-por-falta.pptx](pos-1035-venda-perdida-por-falta.pptx): os slides entregues; [a versão curta](pos-1035-venda-perdida-por-falta-curta.pptx) tem letra maior.

## Como rodar

O notebook foi salvo com as saídas para ser lido. Ele importa o módulo auxiliar `comum`, do pipeline do autor, que não está neste repositório, então não roda aqui. As tabelas que ele usa estão em [dados/ do Projeto AED de POS.1029](../../../pos-1029-analise-e-ciencia-de-dados/entregas/atividade-13-projeto-aed/dados/), e o notebook autocontido sobre os mesmos dados é o [Projeto AED](../../../pos-1029-analise-e-ciencia-de-dados/entregas/atividade-13-projeto-aed/).

## Dados

Os mesmos do Projeto AED: pseudonimizados, publicados por decisão do autor.
