# Instruções de Execução com Ambiente Virtual (venv)

Este guia explica como configurar e utilizar um ambiente virtual (`venv`) em Python para executar os scripts deste repositório sem erros de módulos ausentes, como:

```text
Traceback (most recent call last):
  File "pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/atividade-01-desvio-padrao.py", line 19, in <module>
    import matplotlib
ModuleNotFoundError: No module named 'matplotlib'
```

---

## 1. Por que esse erro acontece?

O erro `ModuleNotFoundError: No module named 'matplotlib'` (ou `numpy`, `pandas`) ocorre quando o script é executado pelo interpretador global do sistema (ex: `/usr/bin/python3`), onde essas bibliotecas externas não estão instaladas.

Para resolver, deve-se utilizar o **ambiente virtual (`.venv`)** do projeto, que contém todas as dependências isoladas listadas no arquivo [`requirements.txt`](./requirements.txt).

---

## 2. Guia Rápido (Se o `.venv` já existir)

Se a pasta `.venv/` já estiver criada na raiz do repositório:

### Opção A: Ativando o ambiente virtual no terminal (Recomendado)

1. Certifique-se de estar na **pasta raiz do repositório** (`data-science/`):
   ```bash
   # Se estiver dentro de uma subpasta (como a pasta de uma atividade), volte para a raiz:
   cd ~/workspace/data-science
   ```

2. Ative o ambiente virtual:
   - **Linux / macOS (na raiz do projeto)**:
     ```bash
     source .venv/bin/activate
     ```
     *(Se você já estiver dentro da pasta de uma atividade, que fica 3 níveis abaixo da raiz, use `source ../../../.venv/bin/activate`)*
   - **Windows (PowerShell)**:
     ```powershell
     .venv\Scripts\Activate.ps1
     ```
   - **Windows (Prompt de Comando / CMD)**:
     ```cmd
     .venv\Scripts\activate.bat
     ```

3. Note que o prefixo `(.venv)` aparecerá no início da linha do seu terminal.

4. Execute o script desejado:
   - Se estiver na raiz (`data-science/`):
     ```bash
     python pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/atividade-01-desvio-padrao.py
     ```
   - Se estiver dentro da pasta da atividade (`pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/`):
     ```bash
     python atividade-01-desvio-padrao.py
     ```

5. Quando terminar, para sair do ambiente virtual:
   ```bash
   deactivate
   ```

---

### Opção B: Executando direto pelo binário do `.venv` (Sem ativar)

Você pode invocar diretamente o executável do Python do ambiente virtual sem precisar ativá-lo:

- **Linux / macOS**:
  - Se estiver na raiz (`data-science/`):
    ```bash
    ./.venv/bin/python pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/atividade-01-desvio-padrao.py
    ```
  - Se estiver dentro da pasta da atividade (`pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/`):
    ```bash
    ../../../.venv/bin/python atividade-01-desvio-padrao.py
    ```

- **Windows**:
  - Se estiver na raiz (`data-science\`):
    ```powershell
    .venv\Scripts\python.exe pos-1035-estatistica-aplicada\entregas\atividade-01-desvio-padrao\atividade-01-desvio-padrao.py
    ```
  - Se estiver dentro da pasta da atividade:
    ```powershell
    ..\..\..\.venv\Scripts\python.exe atividade-01-desvio-padrao.py
    ```

---

## 3. Passo a Passo Completo (Criação e Instalação do Zero)

Se precisar recriar ou configurar o ambiente do zero em uma nova máquina:

### Passo 1: Criar o ambiente virtual `.venv`

Na pasta raiz do projeto:

- **Linux / macOS**:
  ```bash
  python3 -m venv .venv
  ```
  > **Atenção (Ubuntu/Debian):** Se receber o aviso `The virtual environment was not created successfully because ensurepip is not available`, instale o pacote do sistema:
  > ```bash
  > sudo apt update && sudo apt install -y python3-venv python3-pip
  > ```

- **Windows**:
  ```powershell
  python -m venv .venv
  ```

---

### Passo 2: Ativar o ambiente virtual

- **Linux / macOS**:
  ```bash
  source .venv/bin/activate
  ```

- **Windows (PowerShell)**:
  ```powershell
  .venv\Scripts\Activate.ps1
  ```
  *(Se o PowerShell bloquear a execução de scripts, execute antes: `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`)*

- **Windows (CMD)**:
  ```cmd
  .venv\Scripts\activate.bat
  ```

---

### Passo 3: Instalar as bibliotecas do `requirements.txt`

Com o ambiente virtual ativo `(.venv)`:

```bash
pip install -r requirements.txt
```

O arquivo lista só as dependências diretas das entregas, com a versão fixada; o pip instala as indiretas sozinho.

| Pacote | Para quê |
|---|---|
| `numpy`, `pandas` | base de quase todas as entregas |
| `openpyxl` | leitura de planilhas `.xlsx` pelo pandas (POS.1029 atividades 04 e 05, POS.1036 atividade 03) |
| `matplotlib`, `seaborn` | gráficos (POS.1029 atividade 14, POS.1035 atividade 01, POS.1036 atividade 02) |
| `scikit-learn` | modelos de ML (POS.1029 atividade 14, POS.1036 atividades 01, 02 e 03) |
| `imbalanced-learn` | SMOTE e *Random Oversampling* (POS.1036 atividade 02) |
| `xgboost` | XGBoost (POS.1036 atividade 03) |
| `ucimlrepo` | download dos datasets do UCI (POS.1036 atividades 01 e 02) |
| `requests` | coleta por API e scraping (POS.1029 atividades 06, 07 e 08) |
| `beautifulsoup4` | web scraping (POS.1029 atividade 08, com o `html.parser`, que já vem com o Python) |
| `pyarrow` | exportação para Parquet (POS.1029 atividade 06) |
| `jupyter` | rodar os notebooks localmente |

Alguns notebooks do material do professor usam pacotes que as entregas não usam (`plotly` na Aula 12, `lxml` na Aula 08). Para rodá-los, instale à parte: `pip install plotly lxml`.

---

### Passo 4: Executar os scripts

Exemplos de execução:

```bash
# Atividade de Estatística (Média, Desvio Padrão e Gráficos)
python pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/atividade-01-desvio-padrao.py

# Tutorial de Python da Aula 03 (POS.1029)
python pos-1029-analise-e-ciencia-de-dados/material/tutorial-python/analise_vendas_mensais.py
```

---

## 4. Configuração no VS Code / Antigravity / Cursor

Para que o botão de "Run" (Play) da IDE e o autocomplete usem o `.venv` automaticamente:

1. Abra a paleta de comandos: `Ctrl + Shift + P` (ou `Cmd + Shift + P` no macOS).
2. Digite e selecione: **`Python: Select Interpreter`**.
3. Escolha o interpretador correspondente ao `.venv`:
   - Exemplo: `Python 3.12.x ('.venv': venv) ./.venv/bin/python`
4. Abra um novo terminal integrado na IDE (`Ctrl + '`). Ele detectará o `.venv` e o ativará automaticamente com o prefixo `(.venv)`.

---

## 5. Executando Notebooks Jupyter com Kernel Global

Se você deseja executar **notebooks `.ipynb`** de forma independente do projeto (reutilizando um kernel global em múltiplos projetos), siga os passos abaixo:

### Passo 1: Instalar Jupyter globalmente (uma única vez)

Em um WSL, Linux ou macOS com restrição de pacotes de sistema, use:

```bash
python3 -m pip install --break-system-packages ipykernel jupyter -U --user
```

Ou, se preferir um ambiente virtual global isolado:

```bash
python3 -m venv ~/.venv-jupyter
source ~/.venv-jupyter/bin/activate
python -m pip install ipykernel jupyter
python -m ipykernel install --user --name jupyter --display-name "Python (Jupyter Global)"
```

### Passo 2: Usar notebooks em qualquer projeto

1. Abra o notebook (`.ipynb`) no VS Code.
2. No canto superior direito, clique no seletor de kernel.
3. Escolha **"Python (Jupyter Global)"** ou o kernel registrado.
4. Execute as células normalmente.

### Passo 3: Instalar pacotes específicos do notebook

Se o notebook precisar de bibliotecas extras (como `requests`, `beautifulsoup4`):

- **Opção A:** Instale globalmente (recomendado para notebooks reutilizáveis):
  ```bash
  python3 -m pip install --break-system-packages <pacote> -U --user
  ```

- **Opção B:** Dentro do notebook, use uma célula:
  ```python
  import subprocess
  import sys
  subprocess.check_call([sys.executable, "-m", "pip", "install", "--break-system-packages", "requests"])
  ```

---

## 6. Alternativa Rápida com `uv`


Se o gerenciador [`uv`](https://docs.astral.sh/uv/) estiver instalado na máquina (ele não vem com o repositório), dá para criar o ambiente com ele:

```bash
# 1. Criar o venv
uv venv .venv

# 2. Instalar os pacotes
uv pip install -r requirements.txt

# 3. Executar o script
./.venv/bin/python pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/atividade-01-desvio-padrao.py
```

---

## 7. Resolução de Dúvidas e Erros Frequentes

| Erro / Situação | Causa | Solução |
| :--- | :--- | :--- |
| `ModuleNotFoundError: No module named 'matplotlib'` | O terminal está usando o Python global em vez do `.venv`. | Execute `source .venv/bin/activate` ou use `./.venv/bin/python script.py`. |
| `bash: .venv/bin/activate: No such file or directory` | O comando foi executado dentro de uma subpasta (ex: `pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/`). | Volte para a raiz com `cd ../../..` e execute `source .venv/bin/activate`, ou use `source ../../../.venv/bin/activate`. |
| `ensurepip is not available` ao criar o venv no Linux | Sistema Debian/Ubuntu sem o pacote `python3-venv`. | Execute `sudo apt install python3-venv python3-pip`. |
| `Activate.ps1 cannot be loaded...` no Windows | Política de execução de scripts restrita no PowerShell. | Execute `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`. |
| Imagem do gráfico não abre na tela | Ambiente headless (terminal sem interface gráfica/X11). | O script detecta automaticamente e salva a imagem em [`pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/grafico_desvio_padrao.png`](./pos-1035-estatistica-aplicada/entregas/atividade-01-desvio-padrao/grafico_desvio_padrao.png). |

