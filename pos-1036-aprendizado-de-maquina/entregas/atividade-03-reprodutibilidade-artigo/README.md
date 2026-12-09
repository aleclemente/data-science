# Atividade 03 — Reprodutibilidade e análise crítica em aprendizado de máquina

**Disciplina:** POS.1036 — Introdução ao Aprendizado de Máquina · **Professor:** Alexandre Lima · **Avaliada:** sim (individual ou em dupla)

## Enunciado

> Implementar, executar e analisar criticamente o pipeline de aprendizado de máquina proposto em um artigo científico de livre escolha, avaliando o grau de reprodutibilidade dos resultados originais e investigando possíveis melhorias metodológicas.

1. **Seleção do artigo e escopo:** um artigo publicado em conferência ou periódico, com uma tarefa de aprendizado de máquina e dados acessíveis. Documentar o problema, o conjunto de dados, as métricas e o modelo principal.
2. **Reprodução do experimento:** reimplementar o fluxo do artigo (pré-processamento, divisão dos dados, modelos, hiperparâmetros e métricas) com as configurações reportadas, registrando ambiguidades e omissões.
3. **Comparação e análise de discrepâncias:** comparar os resultados com os do artigo, em tabelas ou gráficos, e levantar hipóteses para as divergências (divisão dos dados, pré-processamento, sementes, versões de bibliotecas, detalhes de treino).
4. **(Opcional) Melhorias metodológicas:** aplicar correções (normalização, vazamento de dados, métrica adequada ao desbalanceamento, outros modelos) num experimento separado e comparar com a reprodução fiel e com o artigo.

**Entrega:** um relatório em notebook Colab ou Jupyter, com a referência completa do artigo, o resumo da metodologia, a comparação dos resultados, a discussão sobre reprodutibilidade e, se houver, as melhorias testadas.

## O que foi feito

Reprodução do pipeline de **Hossain e Parvin (2025, *PLOS ONE*)**, previsão de demanda de um restaurante em Bangladesh, com o dataset e o código dos autores (Kaggle, licença Apache 2.0 para o código):

- **Reprodução fiel:** com o dataset público e os hiperparâmetros do artigo, os resultados de ML se repetem (o RMSE do MLP fica a menos de 1 taka do da Tabela 3). SES e Croston só se repetem com o código dos autores, porque o artigo não informa o α.
- **Crítica:** o MLP parece o melhor modelo por causa da forma de avaliar. A validação cruzada *k-fold* embaralha uma série temporal (vazamento de dados), e o artigo não compara os modelos com um baseline simples.
- **Melhoria:** com validação temporal (`TimeSeriesSplit`) e o baseline de repetir o mês anterior, o erro do MLP sobe de 20,7% para 30,9%, e MLP, Random Forest e XGBoost empatam entre 30,9% e 31,5% (baseline: 32,1%). Com 15 meses de dados, não dá para escolher um modelo.

## Arquivos

- [atividade-03-reprodutibilidade-hossain-parvin.ipynb](atividade-03-reprodutibilidade-hossain-parvin.ipynb): o notebook entregue, com as saídas.

## Como rodar

Baixe o `dataset.xlsx` do Kaggle (link no topo do notebook) e coloque ao lado do notebook. Ele **não está neste repositório**: a licença do dataset no Kaggle é "Unknown", então não é redistribuído aqui. Ambiente: [requirements.txt](../../../../requirements.txt) da raiz.
