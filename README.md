# Análise de Expansao do Airbnb pr New York

O Projeto em si. foi criado para o (Gustavo Shelby) estudar Python. mais percebeu que poderia documentar o mesmo para entrega-lo no github com uma analise execultiva como normalmente ja faz


## Data Analyst LLM


📥 **Baixe a apresentação estilo Power BI em HTML:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1te10kq_6a4w7B1Pds4aE0n1yGabyuLFs/view?usp=sharing)

📥 **Baixe a apresentação executiva em HTML:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1c7Y8vviya9ctTxnJ6C08U-wtn6NrQJtW/view?usp=sharing)




# Problema de Negócio

**A expansao do airbnb para a city de New York**

Depois de uma boa preparação, você prestou o processo seletivo para trabalhar na renomada empresa de aluguel de espaços, chamada Airbnb.

Após a primeira semana de integração, você se junta ao time de cientistas de dados da empresa, com foco na expansão da atuação na cidade de New York, Estados Unidos.

Esse projeto de expansão é muito importante para a Airbnb, mas também muito arriscado. Qualquer decisão errada por parte do CEO pode levar a empresa a ter um enorme prejuízo.

Para diminuir o risco desse projeto, o seu chefe pediu que você auxiliasse o CEO da empresa, utilizando dados para responder a algumas perguntas que o ajudarão a tomar melhores decisões comerciais e de marketing.

As primeiras perguntas que você recebeu são as seguintes:

- Qual é o valor médio do aluguel na cidade de New York?
- Quais são os nomes das regiões que existem na cidade de New York?
- Qual é o valor do aluguel diário mais caro da cidade de New York?


## Planejamento do Processo

- Quais são os passos para encontrar as respostas?

### 1 Coletar um conjunto de dados (planilha de dados)

https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data

### 2 Manipular esses dados

Calcular a média de todos os valores de aluguel da cidade de New York.
Contar todos os nomes distintos que aparecem na coluna região.
Encontrar o valor máximo da coluna que contém os valores dos aluguéis.


Prt Referente as Consultas em Py que fiz para chegar no resultado do 1 Entregavel


import pandas as pd
import numpy as np

data = pd.read_csv('/content/AB_NYC_2019.csv')


# Qual é o valor médio do aluguel na cidade de New York?
1 Colunas que mostra o aluguel
2 Calcular a media dessa coluna


preco_aluguel =data.loc[:,'price']
np.mean ('O preco medio do aluguel e: 'preco_aluguel)

[np.float64(152.7206871868289)]





## Contar todos os nomes distintos que aparecem na coluna regia
1 Selecionaar a coluna regiao
2 Mostrar apenas os nomes nao repetidos (unicos)


data.head()

regiao = data.loc[:, 'neighbourhood_group']

pd.unique(regiao)

[array(['Brooklyn', 'Manhattan', 'Queens', 'Staten Island', 'Bronx'],dtype=object)]



# Encontrar o valor máximo da coluna que contém os valores dos aluguéis.

1. Selecionar as colunas alugueis
2. Encontrar o valor maximo dessa coluna

preco_aluguel= data.loc[:, 'price']

np.max(preco_aluguel)

[10000]


# Entregavel do 1 Problema de Negocio referente a 1 Pergunta CEO

## Entregável
Ola, CEO, espero que esse email o encontre bem.

Meu nome e Gustavo, sou cientista de dados do time de expansao

segue abaixo as respostas das perguntas de negocio solicitadas, referentes a expansao de New York

### Qual é o valor médio do aluguel na cidade de New York?

`R: O valor medio do aluguel e de U$152.72`

### Quais são os nomes das regiões que existem na cidade de New York?

`R: 'Brooklyn', 'Manhattan', 'Queens', 'Staten Island', 'Bronx'`

### Qual é o valor do aluguel diário mais caro da cidade de New York?

R: o valor do aluguel mais caro e de U$`10.000`





