# Chief Keef Streams Analysis

Projeto de análise exploratória de dados com foco em performance de projetos do artista Chief Keef ao longo do tempo, com base em streams no Spotify.

## Objetivo
Analisar como os lançamentos de Chief Keef se comportam em termos de streams, volume de faixas e evolução temporal, com uma narrativa clara e visualmente agradável para apresentação em portfólio.

## Perguntas centrais
- Qual projeto teve maior volume de streams?
- Qual é a média de streams por tipo de projeto?
- Como os streams evoluíram ao longo dos anos?
- Existe relação entre quantidade de faixas e performance?
- Qual a trajetória geral da carreira em termos de lançamentos e performance?

## Estrutura do projeto

```text
chief-keef-streams-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── dataset/
│   └── dataset-chiefkeef.csv
├── notebooks/
│   └── eda.ipynb
├── .github/
│   └── skills/
│       └── chief-keef-portfolio-analysis/
│           └── SKILL.md
└── src/
    └── (opcional para scripts reutilizáveis)
```

## Stack
- Python
- pandas
- matplotlib
- plotly
- Jupyter Notebook

## Como reproduzir
1. Crie um ambiente virtual:
   ```bash
   python -m venv .venv
   ```
2. Ative o ambiente no Windows:
   ```bash
   .venv\Scripts\activate
   ```
   Ou no Linux/macOS:
   ```bash
   source .venv/bin/activate
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Abra o notebook em `notebooks/eda.ipynb`.

## Definição das métricas
- **Streams médios:** média de streams por projeto no período.
- **Streams medianos:** valor central por projeto, menos sensível a extremos.
- **Streams totais:** soma dos streams dos projetos no período.
- **Projetos:** quantidade de lançamentos usados em cada agregação.

Os totais mostram o volume agregado. Para comparar desempenho entre projetos, use a média ou a mediana.

## Metodologia
- Leitura do dataset em CSV;
- validação da estrutura e integridade dos dados;
- análise exploratória com estatísticas descritivas;
- comparação por ano e tipo de projeto;
- visualizações para apoiar as conclusões.

## Principais insights esperados
- identificações de projetos de maior alcance;
- comparação de performance por categoria;
- entendimentos sobre ciclos de lançamento e popularidade;
- narrativa da carreira em termos de evolução ao longo do tempo.

## Observação
Este projeto foi pensado para funcionar como uma peça de portfólio: além da análise em si, a organização, a clareza narrativa e a documentação são parte do valor entregue.
