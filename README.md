# Spotify-Popularity-Predictor

> Atividades desenvolvidas para a disciplina de Métodos Quantitativos para Análise Multivariada (ACH2036) da Escola de Artes, Ciências e Humanidades da Universidade de São Paulo (EACH-USP).

Este repositório armazena os notebooks e os resultados de duas aplicações práticas complementares sobre a base de dados *Spotify Tracks Dataset*: (i) **Modelos de Regressão Linear Múltipla (EP2)**, voltados à explicação da popularidade das faixas a partir de atributos acústicos e estruturais; e (ii) **Análise de Agrupamentos com K-Means e Redução de Dimensionalidade via PCA (EP4)**, focada na descoberta não supervisionada de perfis sonoros e na avaliação do impacto do PCA sobre os grupos obtidos.

---

## 📑 Sumário

* [Estrutura do Repositório](#estrutura-do-repositório)
* [Tecnologias Utilizadas](#tecnologias-utilizadas)
* [Conjunto de Dados e Análises](#conjunto-de-dados-e-análises)
* [Metodologia Aplicada](#metodologia-aplicada)
* [Como Executar o Projeto](#como-executar-o-projeto)
* [Desenvolvido por](#-desenvolvido-por)

---

## Estrutura do Repositório

```
Spotify-Popularity-Predictor/
├── notebooks/
│   └── Exploracao_Spotify_Songs.ipynb # EP2 — AED e Regressão Linear Múltipla
│   └── EP4_MQAM_Clustering_PCA_Spotify.ipynb   # EP4 — Agrupamento K-Means e PCA
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Tecnologias Utilizadas

A análise exploratória de dados (AED), as transformações matemáticas, a seleção de variáveis, a redução de dimensionalidade e o ajuste dos modelos foram desenvolvidos em Python 3.13 (via Jupyter Notebook / Google Colab), utilizando as seguintes bibliotecas:

* **Pandas**: Manipulação, auditoria, deduplicação e estruturação dos dados em DataFrames.
* **kagglehub**: Download automatizado e gerenciamento de cache local do conjunto de dados diretamente do Kaggle.
* **NumPy**: Operações matemáticas vetorizadas para transformações de escala e cálculos matriciais (incluindo Bartlett, KMO e $R^2$ entre grupos).
* **Matplotlib & Seaborn**: Construção de todas as visualizações de dados (histogramas, boxplots, matrizes de correlação, *Scree Plot*, *loadings*, curvas de cotovelo/silhueta, projeções 2D e mapas de calor).
* **Statsmodels**: ajuste de Regressão Linear Múltipla através dos Mínimos Quadrados Ordinários (OLS), ANOVA Tipo II (Teste F Parcial), Fator de Inflação da Variância (VIF), testes de homocedasticidade (Breusch-Pagan e White), QQ-Plots e erros-padrão robustos (`HC3`).
* **SciPy**: Transformações Box-Cox por máxima verossimilhança, cálculo de assimetria e curtose, diagnóstico de resíduos, teste de normalidade de Shapiro-Wilk e teste de esfericidade de Bartlett.
* **Scikit-learn**: Padronização de escala (`StandardScaler`), Análise de Componentes Principais (`PCA`), agrupamento não hierárquico (`KMeans`) e métricas de validação e concordância (`silhouette_score`, `silhouette_samples`, `adjusted_rand_score` e `normalized_mutual_info_score`).

---

## Conjunto de Dados e Análises

Ambos os estudos utilizam a base pública **Spotify Tracks Dataset** (`yashdev01/spotify-tracks-dataset`), compilada via Web API do Spotify e hospedada no Kaggle, contendo originalmente **114.000 faixas** distribuídas igualmente entre **114 gêneros musicais** (1.000 faixas por gênero).

* **EP2 — Problema de Regressão (`Exploracao_Spotify_Songs.ipynb`):** Avaliar e quantificar em que medida os atributos acústicos, rítmicos e estruturais intrínsecos de uma gravação musical explicam sua popularidade (`popularity`, escala de 1 a 100) no catálogo ativo do Spotify. Após supressão de índices, eliminação de duplicatas, exclusão de anomalias de extração, desduplicação de 23.809 repetições de `track_id` (para preservar a independência dos erros) e filtragem do piso censurado de faixas inativas (`popularity == 0`, 9.443 registros), a base final de modelagem consolidou-se com $n = 80.135$ músicas únicas ativas.
* **EP4 — Problema de Agrupamento e PCA (`EP4_MQAM_Clustering_PCA_Spotify.ipynb`):** Identificar perfis sonoros recorrentes em abordagem estritamente não supervisionada (sem variável resposta e sem o rótulo `track_genre` na modelagem) e avaliar como a redução de dimensionalidade por PCA altera a formação e a estrutura dos clusters. A partir dos nove atributos contínuos de áudio, após deduplicação em duas etapas (por `id_faixa` e mesma música sob IDs distintos, preservando versões diferentes), exclusão de 151 registros inválidos e remoção conservadora de 64 *outliers* ($|z| > 4$), a base final consolidou-se com $n = 83.687$ faixas padronizadas.

---

## Metodologia Aplicada

### EP2 — Regressão Linear Múltipla (Supervisionada)

* **Limpeza Estrutural e Recodificação**: Remoção de variáveis identificadoras, análise exploratória isolada de `track_genre`, binarização de `instrumentalness` (`instrumental`) e tradução de códigos numéricos/booleanos para categorias nominais explícitas.
* **Diagnóstico de Assimetria e Transformações de Escala**: Correção de variáveis fortemente assimétricas via logaritmo (`duration_log`) e Box-Cox (`loudness_bc`, `speechiness_t` e `liveness_t`).
* **Associações Bivariadas e Multicolinearidade**: Inspeção por *Scatter Plot Matrix* adaptada, curvas não paramétricas LOWESS e cálculo do Fator de Inflação da Variância (VIF), comprovando ausência de multicolinearidade severa ($\text{VIF} < 5$).
* **Seleção de Variáveis**: Avaliação combinando Teste F Parcial (ANOVA Tipo II), AIC e BIC. O critério BIC selecionou o modelo parcimonioso final (8 preditoras contínuas e 4 categóricas; $R^2 = 6{,}97\%$, $F = 428{,}94$, $p < 0{,}001$).
* **Ajuste e Premissas LINE**: Avaliação global e individual dos parâmetros estimados, diagnóstico visual de resíduos, bateria de testes formais de normalidade e homocedasticidade, e estimação com erros-padrão robustos (`HC3`).

### EP4 — Agrupamento (K-Means) e Redução de Dimensionalidade (PCA)

* **Saneamento, Assimetria e Padronização**: Deduplicação de faixas multigênero e cópias exatas, remoção de zeros inválidos, correção de assimetria ($10^{\text{dB}/20}$ para `volume_db` e Box-Cox para `fala`, `ao_vivo` e `instrumentalidade + 0,001`), corte de *outliers* ($|z| > 4$) e padronização obrigatória por Z-score (`StandardScaler`).
* **Estrutura de Correlação e Adequação ao PCA**: Matriz de correlação de Pearson com destaque ao bloco forte (`energia`, `volume_db` e `acusticidade`), complementada pelo teste de esfericidade de Bartlett ($p < 0{,}001$) e índice KMO ($0{,}622$).
* **Cenário 1 — K-Means no Espaço Original (9D)**: Avaliação para $k = 2, \dots, 10$ (`n_init = 20`) por Método do Cotovelo (WCSS), Coeficiente de Silhueta médio (amostra fixa de 10.000 faixas) e estabilidade entre sementes (ARI), definindo $k_1 = 5$ perfis sonoros.
* **Redução de Dimensionalidade (PCA)**: Análise conjunta de autovalores, variância explicada (individual e acumulada), *Scree Plot* e Critério de Kaiser, retendo $m = 5$ componentes principais (**81,21%** da variância total) com interpretação prática dos *loadings* e comunalidades.
* **Cenário 2 — K-Means no Espaço Reduzido (5D) e Comparação**: Reaplicação do K-Means nos 5 componentes retidos ($k_2 = 5$) e comparação sistemática frente ao Cenário 1 via silhueta (no espaço nativo e no espaço comum 9D), $R^2$ entre grupos, tabela de contingência, Índice Rand Ajustado ($\text{ARI} = 0{,}4801$), análise de sensibilidade ($m = 3, 4, 5, 6$; $\text{ARI} = 0{,}9427$ em $m = 6$) e aderência opcional aos 113 gêneros musicais.

---

## Como Executar o Projeto

### Pré-requisitos

* Ter o **Python 3.10+** instalado na sua máquina ou utilizar a plataforma Google Colab.

### Clonar o repositório

```bash
git clone https://github.com/beatriz7227/Spotify-Popularity-Predictor.git
```

```bash
cd Spotify-Popularity-Predictor
```

### Instalar as dependências

```bash
pip install -r requirements.txt
```


### Executar os notebooks

```bash
jupyter notebook
```

* Abra o notebook desejado (`Exploracao_Spotify_Songs.ipynb` ou `EP4_MQAM_Clustering_PCA_Spotify.ipynb`) e execute as células sequencialmente para reproduzir os resultados.

---

## 👥 Desenvolvido por:

* **Arthur Brandão** - [@ArthurBrandaoM](https://github.com/ArthurBrandaoM)
* **Beatriz dos Santos** - [@beatriz7227](https://github.com/beatriz7227)
