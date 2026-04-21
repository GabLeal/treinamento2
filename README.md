# Treinamento 2 — Regressão (Aprendizado de Máquina / Mineração de Dados)

Material da aula 4: exemplo de regressão linear e polinomial com `scikit-learn`, usando o dataset `Posicao_Salario.csv` e o notebook `exemplo_cdigo_regresso/aula4_regressao.ipynb`.

## Conteúdo do repositório

- `atividade_treinamento2.ipynb` — **entrega principal**: enunciado estruturado por questões (1–15) do `treinamento2.pdf`, com células para texto e código.
- `dados_exemplo_aula04_energia.csv` — 21 observações do exemplo da Aula 04 (consumo, horas de ar, usos da secadora), gerado para coincidir com **XᵀX**, **Xᵀy**, **β̂** e **SQR** dos slides; use na Questão 3 em diante.
- `exemplo_cdigo_regresso/aula4_regressao.ipynb` — notebook com regressão simples e polinomial.
- `exemplo_cdigo_regresso/Posicao_Salario.csv` — dados da prática.
- `treinamento2.pdf`, `PCO213_aula_03.pdf`, `PCO213_aula_04.pdf` — enunciado e slides de apoio (abrir localmente).
- `requirements.txt` — dependências Python para reproduzir o ambiente.

## Por que não usar o Python do sistema?

No macOS, o Python em `/usr/bin/python3` é usado pelo sistema. Instalar pacotes nele pode causar conflitos. O recomendável é usar um ambiente isolado por projeto.

## Opção A — pyenv + pyenv-virtualenv (igual ao Treinamento 1)

Seguindo o tutorial [The Right Way to Install Python on a Mac](https://medium.com/marvelous-mlops/the-rightway-to-install-python-on-a-mac-f3146d9d9a32), instale o pyenv (e o plugin `pyenv-virtualenv`) e configure o shell.

### 1. Criar o virtualenv

Exemplo com Python 3.12 (ajuste a versão se a sua for outra):

```bash
pyenv virtualenv 3.12.0 treinamento2
```

### 2. Ativação automática no projeto

Na raiz deste repositório existe o arquivo `.python-version` com:

```
treinamento2
```

Assim, ao entrar nesta pasta, o pyenv tende a ativar o ambiente `treinamento2` automaticamente (conforme sua configuração do shell).

### 3. Instalar dependências

Com o ambiente ativo:

```bash
pip install -r requirements.txt
```

### 4. Kernel Jupyter no Cursor / VS Code

Para selecionar o kernel correto nos notebooks:

```bash
python -m ipykernel install --user --name=treinamento2 --display-name "Python (treinamento2)"
```

Depois escolha **Python (treinamento2)** no seletor de kernel do notebook.

### Verificação

```bash
pyenv version     # deve indicar treinamento2 (se usar pyenv aqui)
python --version
which python
which pip
```

## Opção B — venv nativo (sem pyenv)

Na pasta do projeto:

```bash
cd "/caminho/para/treinamento2"
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

O `.gitignore` já ignora `.venv/`, então a pasta do ambiente não sobe para o GitHub.

Se usar apenas `venv`, você pode apagar ou renomear `.python-version` para não interferir com o pyenv, ou deixar de usar pyenv nesta pasta.

## Subir o código no GitHub

### 1. Criar o repositório no GitHub

No site do GitHub: **New repository** (pode ser vazio, sem README inicial para evitar conflito).

### 2. No terminal, na pasta do projeto

Se o Git ainda não foi inicializado:

```bash
cd "/caminho/para/treinamento2"
git init
git add .
git commit -m "Initial commit: treinamento 2 regressão"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git push -u origin main
```

Substitua `SEU_USUARIO` e `SEU_REPO` pelos seus valores. Se o GitHub pedir autenticação, use um [Personal Access Token](https://github.com/settings/tokens) ou o GitHub CLI (`gh auth login`).

### O que o `.gitignore` evita enviar

Entre outros: `__pycache__/`, ambientes virtuais (`venv/`, `.venv/`), `.ipynb_checkpoints`, arquivos de IDE e artefatos de build. Assim o repositório fica só com código, notebook e dados versionados.

## Caminho do CSV no notebook

O notebook usa caminho relativo ao arquivo `Posicao_Salario.csv` na pasta `exemplo_cdigo_regresso/`, para funcionar em qualquer máquina após o clone. Se abrir o notebook, mantenha o kernel com **diretório de trabalho** coerente com a raiz do repositório ou com essa pasta (o código tenta localizar o CSV automaticamente).
