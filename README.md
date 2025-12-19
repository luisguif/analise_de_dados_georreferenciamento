# 🗺️ Projeto de Georreferenciamento de Imóveis no Rio de Janeiro

Este projeto tem como objetivo realizar uma análise exploratória dos preços de imóveis no município do Rio de Janeiro, utilizando bibliotecas de geoprocessamento e visualização espacial em Python.

A proposta foi dividir a análise em duas etapas principais:

GeoPandas – análise espacial e relação dos preços com distâncias até pontos de interesse.

Folium – visualização interativa em mapas, explorando diferentes tipos de representações.

# 🚀 Tecnologias Utilizadas

Python 3.x

GeoPandas

Folium

Pandas

Matplotlib
 (apoio para gráficos)

Shapely

## 📍 Etapa 1: Análise com GeoPandas

Na primeira parte, o foco foi analisar os preços dos imóveis em função da localização dentro do município do Rio de Janeiro.

Importação e tratamento da base de dados de imóveis.

Integração com dados geoespaciais do município.

Cálculo das distâncias até o litoral/praias.

Análise de como os preços variam conforme a distância até as praias (ex.: imóveis mais próximos tendem a ter valores mais altos).

Geração de mapas estáticos e gráficos comparativos.

## 🗺️ Etapa 2: Visualização Interativa com Folium

Na segunda parte, foram construídas representações dinâmicas e interativas para facilitar a análise:

Mapas de calor (Heatmaps): para identificar áreas de maior concentração de preços elevados.

Mapas coropléticos: representando a variação de preços por regiões/bairros.

Múltiplas camadas (Layers): permitindo alternar entre diferentes formas de visualização no mesmo mapa.

Essas ferramentas tornam a análise mais intuitiva, permitindo explorar padrões de distribuição espacial de forma visual e interativa.

# 📊 Exemplos de Resultados

Relação preço × proximidade da praia.

Identificação de regiões com maior concentração de imóveis de alto valor.

Visualização interativa dos preços por bairros/zones do Rio de Janeiro.

# ⚙️ Como Executar o Projeto

Clone este repositório:

git clone https://github.com/usuario/projeto-georreferenciamento-rj.git
cd projeto-georreferenciamento-rj


Crie e ative um ambiente virtual (opcional, mas recomendado):

python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows


Instale as dependências:

pip install -r requirements.txt


Execute os notebooks na pasta /notebooks para reproduzir as análises.

# 📌 Estrutura do Projeto
📂 projeto-georreferenciamento-rj
│── 📂 data/                # Bases de dados (shapefiles, csv, geojson, etc.)
│── 📂 notebooks/           # Notebooks Jupyter com análises passo a passo
│── 📂 outputs/             # Mapas gerados e visualizações
│── requirements.txt        # Dependências do projeto
│── README.md               # Documentação
