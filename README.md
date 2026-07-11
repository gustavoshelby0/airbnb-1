# Análise da Expansão do Airbnb para New York

Este projeto foi criado inicialmente para que Gustavo Shelby estudasse Python. Durante o desenvolvimento, ele percebeu que poderia documentar todo o processo e publicá-lo no GitHub, acompanhando-o de uma análise executiva, como costuma fazer em seus trabalhos.

---

## Data Analyst LLM

📥 **Baixe a apresentação em HTML no estilo Power BI:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1te10kq_6a4w7B1Pds4aE0n1yGabyuLFs/view?usp=sharing)

📥 **Baixe a apresentação executiva em HTML:**
[Clique aqui para acessar o arquivo](https://drive.google.com/file/d/1c7Y8vviya9ctTxnJ6C08U-wtn6NrQJtW/view?usp=sharing)

---

# Problema de Negócio

## Expansão do Airbnb para a cidade de New York

Após uma boa preparação, você participou do processo seletivo para trabalhar na renomada empresa de aluguel de imóveis Airbnb.

Depois da primeira semana de integração, você passou a fazer parte do time de cientistas de dados da empresa, com foco na expansão da atuação na cidade de New York, Estados Unidos.

Esse projeto de expansão é extremamente importante para o Airbnb, mas também bastante arriscado. Qualquer decisão equivocada por parte do CEO pode gerar um grande prejuízo para a empresa.

Para reduzir esse risco, seu gestor solicitou que você utilizasse os dados disponíveis para responder a algumas perguntas que auxiliarão o CEO na tomada de decisões comerciais e de marketing.

As primeiras perguntas recebidas foram:

* Qual é o valor médio do aluguel na cidade de New York?
* Quais são as regiões existentes na cidade de New York?
* Qual é o valor do aluguel diário mais caro da cidade de New York?

---

# Planejamento do Processo

## Quais são os passos para encontrar as respostas?

### 1. Coletar um conjunto de dados

Dataset utilizado:

https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data

### 2. Manipular os dados

* Calcular a média dos valores de aluguel da cidade de New York.
* Identificar todas as regiões distintas presentes na base de dados.
* Encontrar o maior valor da coluna de preços dos aluguéis.

---

# Parte referente às consultas em Python utilizadas para chegar ao resultado do primeiro entregável

```python
import pandas as pd
import numpy as np

data = pd.read_csv('/content/AB_NYC_2019.csv')
```

## Qual é o valor médio do aluguel na cidade de New York?

**Passos:**

1. Selecionar a coluna que contém os preços dos aluguéis.
2. Calcular a média dessa coluna.

```python
preco_aluguel = data.loc[:, 'price']

np.mean(preco_aluguel)
```

Resultado:

```python
152.7206871868289
```

---

## Contar todos os nomes distintos que aparecem na coluna de regiões

**Passos:**

1. Selecionar a coluna das regiões.
2. Exibir apenas os valores únicos.

```python
regiao = data.loc[:, 'neighbourhood_group']

pd.unique(regiao)
```

Resultado:

```python
array(['Brooklyn', 'Manhattan', 'Queens', 'Staten Island', 'Bronx'], dtype=object)
```

---

## Encontrar o valor máximo da coluna que contém os preços dos aluguéis

**Passos:**

1. Selecionar a coluna dos preços.
2. Encontrar o maior valor.

```python
preco_aluguel = data.loc[:, 'price']

np.max(preco_aluguel)
```

Resultado:

```python
10000
```

---

# Primeiro Entregável — Resposta ao CEO

## Entregável

Olá, CEO.

Espero que este e-mail o encontre bem.

Meu nome é Gustavo e faço parte do time de Ciência de Dados responsável pelo projeto de expansão.

Abaixo seguem as respostas às perguntas de negócio solicitadas referentes à expansão do Airbnb para a cidade de New York.

### Qual é o valor médio do aluguel na cidade de New York?

**Resposta:** O valor médio do aluguel é de **US$ 152,72**.

### Quais são as regiões existentes na cidade de New York?

**Resposta:**

* Brooklyn
* Manhattan
* Queens
* Staten Island
* Bronx

### Qual é o valor do aluguel diário mais caro da cidade de New York?

**Resposta:** O maior valor encontrado foi de **US$ 10.000**.

---

# As novas perguntas do CEO

* Quais são as categorias de imóveis cadastradas na base de dados da cidade de New York?
* Quantos usuários (hosts) únicos estão cadastrados na base de dados da cidade de New York?
* Como é a variação dos preços dos imóveis em New York?
* Existem mais imóveis baratos ou caros?
* Como é a distribuição do número de reviews? Existem imóveis com muitos reviews e outros com poucos reviews?

---

# Planejamento do Processo

## Quais são os passos para encontrar as respostas?

### 1. Coletar um conjunto de dados

Dataset utilizado:

https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data

### 2. Manipular os dados

* Contar todos os valores distintos presentes na coluna **`room_type`**.
* Contar os cadastros únicos da coluna **`host_id`**.
* Calcular o desvio padrão em torno da média dos preços dos imóveis.
* Desenhar um histograma para mostrar a quantidade de apartamentos em cada faixa de valor do aluguel.
* Desenhar um histograma para mostrar a quantidade de apartamentos em cada faixa de número de reviews.



# Ciclo 2 Respondendo as Perguntas do CEO Air Bnb


# importei a biblioteca do pandas, para ultilizar o read_csv para fazer o uploud do dataframe
import pandas as pd
# armazenei o dataframe que antes era chamado de 'AB_NYC_2019' na variavel dados. ali agora e o local que eu posso fazer a consulta dos dados
dados = pd.read_csv('/content/AB_NYC_2019.csv')
# estou vendo quais colunas e linhas tem no dataframe agora chamado de dados ultilizando o print(dados)
print(dados)



Quais são as categorias de imóveis cadastradas na base de dados da cidade de New York?

1.Selecionar a coluna "room_type"
2.Contagem unicas dos valores

# importei a biblioteca do numpy
import numpy as np
# selecionei toda a coluna de 'room_type' e armazenei na variavel room_type_unique
room_type_unique = dados.loc[:,'room_type']
# usei o unique para ver todas as linhas unicas da coluna room-type, nao precisou do len porque aqui sao str
np.unique(room_type_unique)

[array(['Entire home/apt', 'Private room', 'Shared room'], dtype=object)]



Quantos usuários (hosts) únicos estão cadastrados na base de dados da cidade de New York?
1.Selecione toda a coluna de host_id
2.faca um unique na host_id
3.crie uma variavel chamada de host_id_unique para guardar os valores unicos de host_id
4. use o len para contar quantos host_id_unique existem na base

# importei a biblioteca do numpy
import numpy as np
# ultilizei o iloc para me localizar dentro do dataframe
dados.loc[:,'host_id']
# usei o loc para me mostrar todos os valores da coluna host_id, e armazenei na variavel (host_id_unique)
host_id_unique = dados.loc[:,'host_id']
# usei o unique para fazer a contagem distinta dos valores dos host_id que sao = id do dono do imovel
np.unique(host_id_unique)
# usei o len para fazer a contagem dos valores
len(host_id_unique)

[48895]


Como é a variação dos preços dos imóveis em New York?
1.calcular o devio padrao em torno de precos dos imoveis
2.
3.

#selecionar as colunas e linhas

price = dados.iloc[:,:]










# Entregável

Olá, CEO.

Espero que este e-mail o encontre bem.

Meu nome é Gustavo e faço parte do time de Ciência de Dados responsável pelo projeto de expansão.

Abaixo seguem as respostas às perguntas de negócio solicitadas, referentes à expansão do Airbnb para a cidade de New York.

### Quais são as categorias de imóveis cadastradas na base de dados da cidade de New York?

**Resposta:**

`'Entire home/apt', 'Private room', 'Shared room'`

### Quantos usuários (hosts) únicos estão cadastrados na base de dados da cidade de New York?

**Resposta:**

`48895`

### Como é a variação dos preços dos imóveis em New York?

**Resposta:**

### Existem mais imóveis baratos ou caros?

**Resposta:**

### Como é a distribuição do número de reviews? Existem imóveis com muitos reviews e outros com poucos reviews?

**Resposta:**
