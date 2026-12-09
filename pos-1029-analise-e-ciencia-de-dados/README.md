# POS.1029 — Análise e Ciência de Dados

**Professor:** Plácido Neto · **Período:** 2026.2 · **Avaliação:** por entregas e formulários, sem prova

- [material/](material/): os pacotes de cada aula, como o professor distribuiu (LEIA-ME original, slides, notebooks, dados). As páginas do AVA foram convertidas para Markdown.
- [entregas/](entregas/): as atividades que eu fiz. O número da atividade é o número da aula.

## Entregas

| Atividade | Tema | Avaliada | Notebook |
|---|---|---|---|
| [04](entregas/atividade-04-numpy-pandas-i/) | Laboratório NumPy e Pandas I: leitura, `loc`/`iloc`, filtragem e ausentes nas matrículas do IFRN (sintéticas) | sim | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aleclemente/data-science/blob/main/pos-1029-analise-e-ciencia-de-dados/entregas/atividade-04-numpy-pandas-i/atividade-04-numpy-pandas-i.ipynb) |
| [05](entregas/atividade-05-pandas-ii-agrupamentos-joins/) | Laboratório Pandas II: `groupby`, `agg`, `pivot_table`, `merge` e *method chaining* | sim | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aleclemente/data-science/blob/main/pos-1029-analise-e-ciencia-de-dados/entregas/atividade-05-pandas-ii-agrupamentos-joins/atividade-05-pandas-ii-agrupamentos-joins.ipynb) |
| [06](entregas/atividade-06-processos-e-fontes-de-dados/) | Processos e fontes de dados: API do CNES, SQLite, CSV/Parquet e ética do scraping | sim | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aleclemente/data-science/blob/main/pos-1029-analise-e-ciencia-de-dados/entregas/atividade-06-processos-e-fontes-de-dados/atividade-06-processos-e-fontes-de-dados.ipynb) |
| [07](entregas/atividade-07-coleta-via-api/) | Mini-projeto: coleta de dataset real via API (IBGE e TSE), com proveniência | sim | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aleclemente/data-science/blob/main/pos-1029-analise-e-ciencia-de-dados/entregas/atividade-07-coleta-via-api/atividade-07-coleta-via-api.ipynb) |
| [08](entregas/atividade-08-web-scraping/) | Web scraping com BeautifulSoup, respeitando o `robots.txt` | sim | local (precisa do mini-site do material) |
| [09](entregas/atividade-09-qualidade-limpeza/) | Qualidade de dados e limpeza (triagem de pronto atendimento) | não (treino) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aleclemente/data-science/blob/main/pos-1029-analise-e-ciencia-de-dados/entregas/atividade-09-qualidade-limpeza/atividade-09-qualidade-limpeza.ipynb) |
| [10](entregas/atividade-10-pipeline-limpeza/) | Pipeline de limpeza completo, com dataset limpo e dicionário de dados | sim | local |
| [13](entregas/atividade-13-projeto-aed/) | Projeto AED, o trabalho final: vendas e faltas de itens de um restaurante real (dados pseudonimizados) | sim | local |
| [14](entregas/atividade-14-scikit-learn-fluxo-ml/) | scikit-learn e o fluxo de ML: quem vai ficar insatisfeito? | sim | local |

Uma atividade só entra aqui depois do prazo de entrega. Nas Aulas 01 a 03, 11, 12 e 15 a 17, a avaliação foi só por formulário. O trabalho final (Aula 13, Projeto AED) usa as tabelas do restaurante já pseudonimizadas, publicadas na própria pasta.

## Material do professor

| Aula | Tema | Pasta |
|---|---|---|
| 01 | Fundamentos e panorama da ciência de dados (slides, dicionário dos microdados do ENEM 2025/RN e exemplo do ranking das escolas, com o `main.py`) | [aula-01-fundamentos-ciencia-de-dados/](material/aula-01-fundamentos-ciencia-de-dados/) |
| 02 | Introdução ao ML e KDD: os 3 notebooks do ciclo KDD sobre o ENEM 2025/RN e os dados | [aula-02-introducao-ml-kdd/](material/aula-02-introducao-ml-kdd/) |
| 03 | Ambiente Python e primeiros passos (exemplo com NumPy; o livro está no tutorial de Python) | [aula-03-ambiente-python/](material/aula-03-ambiente-python/) |
| 04 | Laboratório NumPy e Pandas I (slides, laboratório, dados e roteiro) | [aula-04-numpy-pandas-i/](material/aula-04-numpy-pandas-i/) |
| 05 | Laboratório Pandas II: agrupamentos e joins (apostila, laboratório, dados e roteiro) | [aula-05-pandas-ii-agrupamentos-joins/](material/aula-05-pandas-ii-agrupamentos-joins/) |
| 06 | Processos e fontes de dados (slides e script de exemplo) | [aula-06-processos-e-fontes-de-dados/](material/aula-06-processos-e-fontes-de-dados/) |
| 07 | Coleta via APIs REST (exemplos e enunciado do mini-projeto) | [aula-07-coleta-via-api/](material/aula-07-coleta-via-api/) |
| 08 | Web scraping com BeautifulSoup (laboratório e mini-site fictício) | [aula-08-web-scraping/](material/aula-08-web-scraping/) |
| 09 | Qualidade de dados e limpeza (apostila, notebooks e dados) | [aula-09-qualidade-limpeza/](material/aula-09-qualidade-limpeza/) |
| 10 | Pipeline de limpeza completo | [aula-10-pipeline-limpeza/](material/aula-10-pipeline-limpeza/) |
| 11 | Fundamentos de AED e estatística descritiva (apostila, notebooks e dados; a avaliação foi formulário) | [aula-11-aed-estatistica-descritiva/](material/aula-11-aed-estatistica-descritiva/) |
| 12 | Laboratório: Matplotlib, Seaborn e Plotly | [aula-12-lab-matplotlib-seaborn-plotly/](material/aula-12-lab-matplotlib-seaborn-plotly/) |
| 13 | Projeto AED: análise de dataset real (enunciado, apostila, exemplo comentado de aluguéis do Kaggle, notebook-modelo e dados) | [aula-13-projeto-aed/](material/aula-13-projeto-aed/) |
| 14 | scikit-learn: fluxo de trabalho em ML | [aula-14-scikit-learn-fluxo-ml/](material/aula-14-scikit-learn-fluxo-ml/) |
| 15 | Laboratório: modelos de classificação (apostila, slides, notebooks e dados) | [aula-15-modelos-classificacao/](material/aula-15-modelos-classificacao/) |
| 16 | Laboratório: regressão e agrupamento (apostila, slides, notebooks e dados do Kaggle: Medical Cost, Mall Customers e Fish Market) | [aula-16-regressao-agrupamento/](material/aula-16-regressao-agrupamento/) |
| 17 | Dashboards, storytelling, ética, privacidade e viés (apostila, slides, notebooks, dashboard em Streamlit e dados do Our World in Data e da ProPublica/COMPAS) | [aula-17-comunicacao-e-etica/](material/aula-17-comunicacao-e-etica/) |
| — | A disciplina: ementa, cronograma 2026.2, sistema de avaliação e o PPC da especialização | [disciplina/](material/disciplina/) |
| — | Tutorial de Python, o livro da Aula 03 (PDF e scripts de exemplo) | [tutorial-python/](material/tutorial-python/) |
