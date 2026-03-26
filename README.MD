Análise Climática de Pernambuco — 2025

Esse é meu segundo projeto de análise de dados. A ideia veio de 
uma curiosidade simples: será que o clima é igual em todo Pernambuco?

---

## O que eu quis descobrir

1. Qual cidade de PE tem a maior temperatura média?
2. Como a chuva se distribuiu ao longo de 2025?
3. Qual cidade teve mais dias de calor extremo?

---

## O que eu aprendi no caminho

- Floresta é a cidade mais quente do estado com média de **28.5°C**, 
  enquanto Caruaru registrou apenas **20.9°C** — e as duas ficam 
  a menos de 300km de distância
- Janeiro foi o mês mais chuvoso com **1026mm**, muito por causa 
  da Zona de Convergência Intertropical
- Ibimirim viveu **108 dias** com temperatura acima de 35°C — 
  quase 4 meses de calor extremo
- Caruaru, Garanhuns e Surubim não tiveram nenhum dia acima de 
  35°C no ano todo — a altitude faz toda a diferença

---

## De onde vieram os dados

- **Instituto Nacional de Meteorologia (INMET)**
- Site: [bdmep.inmet.gov.br](https://bdmep.inmet.gov.br)
- Período: 01/01/2025 a 31/12/2025
- 12 estações automáticas de Pernambuco

---

## Estações usadas

| Código | Cidade        | Região   |
|--------|---------------|----------|
| A307   | Petrolina     | Sertão   |
| A309   | Arco Verde    | Agreste  |
| A322   | Garanhuns     | Agreste  |
| A328   | Surubim       | Agreste  |
| A329   | Cabrobó       | Sertão   |
| A341   | Caruaru       | Agreste  |
| A349   | Ibimirim      | Sertão   |
| A350   | Serra Talhada | Sertão   |
| A351   | Floresta      | Sertão   |
| A357   | Palmares      | Mata Sul |
| A366   | Ouricuri      | Sertão   |
| A370   | Salgueiro     | Sertão   |

---

## Ferramentas que usei

- Python 3
- Pandas — para ler e limpar os dados
- SQLAlchemy — para conectar com o banco de dados
- PostgreSQL — para guardar e consultar os dados
- Matplotlib e Seaborn — para os gráficos
- Jupyter Notebook — onde tudo aconteceu

---

## Como o projeto está organizado
```
analise_pe/
├── dados/
│   ├── raw/                         ← CSVs originais do INMET
│   ├── grafico_temp_media_pe.png
│   ├── grafico_chuva_mensal_pe.png
│   └── grafico_calor_extremo_pe.png
├── notebooks/
│   └── 01_exploracao.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Como rodar esse projeto
```bash
# Clone o repositório
git clone 

# Crie e ative o ambiente virtual
python -m venv .venv
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Mac/Linux

# Instale as dependências
pip install -r requirements.txt

# Abra o Jupyter
jupyter notebook
```

---

## Autor

Rickson Portela — Estudante de Análise e Desenvolvimento de Sistemas
