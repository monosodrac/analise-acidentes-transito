# 🚦 Análise de Acidentes de Trânsito

Análise exploratória de dados de acidentes de trânsito em Porto Alegre, com foco em visualização geográfica (mapas de calor e clusterização) e na evolução do número de ocorrências ao longo dos anos.

<p align="center">
    <img src="./assets/wallpaper.png" />
</p>

## 📊 Sobre o projeto

Este projeto utiliza dados de acidentes de trânsito para:

- **Limpar e preparar** a base de dados, removendo registros sem coordenadas válidas;
- **Visualizar geograficamente** os acidentes em um mapa interativo, usando um **mapa de calor** (densidade de ocorrências) e uma **clusterização** de marcadores;
- **Analisar a evolução temporal** dos acidentes, com gráficos de barras por ano e uma variação de cores em gradiente que destaca os anos com maior número de ocorrências.

## 🛠️ Tecnologias utilizadas

- [Python 3](https://www.python.org/)
- [Jupyter Notebook](https://jupyter.org/)
- [pandas](https://pandas.pydata.org/) — leitura, limpeza e manipulação dos dados
- [folium](https://python-visualization.github.io/folium/) — geração de mapas interativos (mapa de calor e clusterização)
- [matplotlib](https://matplotlib.org/) — geração dos gráficos de barras

## 📁 Estrutura do projeto

```
acidentes-transito/
├── assets/                         # Imagens de apresentação
├── cat_acidentes.csv               # Base de dados
├── acidentes-transito.ipynb        # Código
├── README.md                       # Arquivo Readme
└── requirements.txt                # Requesitos para rodar
```

## 🚀 Como rodar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/monosodrac/analise-acidentes-transito.git
cd acidentes-transito
```

### 2. Crie e ative um ambiente virtual

**Linux/Mac:**
```bash
python -m venv venv
source venv/bin/activate
```

**Windows (cmd):**
```bash
python -m venv venv
venv\Scripts\activate.bat
```

**Windows (PowerShell):**
```bash
python -m venv venv
venv\Scripts\Activate.ps1
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

Ou, manualmente:

```bash
pip install pandas folium matplotlib jupyter ipykernel
```

### 4. Registre o ambiente como um kernel do Jupyter (opcional, recomendado)

```bash
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

### 5. Abra o notebook

```bash
jupyter notebook acidentes-transito.ipynb
```

## 📈 O que o notebook faz

1. **Importação e limpeza dos dados**: carrega o CSV e remove registros sem latitude/longitude válidas.
<p align="center">
    <img src="./assets/tabela.png" width="300" />
</p>

2. **Mapa de calor**: gera um mapa interativo mostrando a concentração geográfica dos acidentes.
<p align="center">
    <img src="./assets/mapa-calor.png" width="300" />
</p>

3. **Clusterização**: agrupa os acidentes próximos em clusters, facilitando a visualização em diferentes níveis de zoom.
<p align="center">
    <img src="./assets/cluster.png" width="300" />
</p>

4. **Análise temporal**: converte a coluna de datas e conta o número de acidentes por ano.
<p align="center">
    <img src="./assets/data.png" width="300" />
</p>

5. **Gráfico de barras**: exibe a quantidade de acidentes por ano, com um gradiente de cores que evidencia visualmente os anos com mais ocorrências.
<p align="center">
    <img src="./assets/grafico.png" width="300" />
</p>

---

## 📊 Fonte da base de dados pública:
https://dadosabertos.poa.br/dataset/acidentes-de-transito-acidentes/resource/b56f8123-716a-4893-9348-23945f1ea1b9