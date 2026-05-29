# Trabalho de Tecnologias para Desenvolvimento de Solucoes de Big Data

## Tema

Utilizacao da biblioteca Pandas, em Python, para leitura, visualizacao e manipulacao inicial de conjuntos de dados no formato CSV.

## Introducao

No contexto de desenvolvimento de solucoes de Big Data, e comum trabalhar com grandes volumes de dados vindos de diferentes fontes, como sistemas transacionais, sensores, planilhas, bancos de dados e arquivos CSV. Antes de aplicar tecnicas mais avancadas de analise, limpeza, transformacao ou modelagem, e necessario compreender como carregar e explorar os dados.

A biblioteca Pandas, da linguagem Python, e uma das ferramentas mais utilizadas para esse tipo de tarefa. Ela permite ler arquivos CSV, organizar os dados em estruturas chamadas DataFrames, criar subconjuntos, configurar a exibicao de linhas, visualizar partes especificas da base e obter informacoes gerais sobre colunas, tipos de dados e valores ausentes.

Neste trabalho, sera utilizado um conjunto de dados simples, separado por ponto e virgula, contendo informacoes como duracao de atividades, data, pulso, pulso maximo e calorias.

## Conjunto de dados utilizado

O arquivo CSV deve ser salvo com o nome `dados_pico_web.csv`, utilizando o separador `;`.

```csv
ID;Duration;Date;Pulse;Maxpulse;Calories
0;60;'2020/12/01';110;130;4091
1;60;'2020/12/02';117;145;4790
2;60;'2020/12/03';103;135;3400
3;45;'2020/12/04';109;175;2824
4;45;'2020/12/05';117;148;4060
5;60;'2020/12/06';102;127;3000
6;60;'2020/12/07';110;136;3740
7;450;'2020/12/08';104;134;2533
8;30;'2020/12/09';109;133;1951
9;60;'2020/12/10';98;124;2690
10;60;'2020/12/11';103;147;3293
11;60;'2020/12/12';100;120;2507
12;60;'2020/12/12';100;120;2507
13;60;'2020/12/13';106;128;3453
14;60;'2020/12/14';104;132;3793
15;60;'2020/12/15';98;123;2750
16;60;'2020/12/16';98;120;2152
17;60;'2020/12/17';100;120;3000
18;45;'2020/12/18';90;112;NaN
19;60;'2020/12/19';103;123;3230
20;45;'2020/12/20';97;125;2430
21;60;'2020/12/21';108;131;3642
22;45;NaN;100;119;2820
23;60;'2020/12/23';130;101;3000
24;45;'2020/12/24';105;132;2460
25;60;'2020/12/25';102;126;3345
26;60;20201226;100;120;2500
27;60;'2020/12/27';92;118;2410
28;60;'2020/12/28';103;132;NaN
29;60;'2020/12/29';100;132;2800
30;60;'2020/12/30';102;129;3803
31;60;'2020/12/31';92;115;2430
```

Observacao: no enunciado, a linha do ID 21 aparece como `2 1`. Para que o CSV seja lido corretamente, ela foi ajustada para `21`.

## 1. Como ler um arquivo CSV usando Pandas

Para ler um arquivo CSV com Pandas, primeiro e necessario importar a biblioteca. Em seguida, utiliza-se a funcao `read_csv()`. Como o arquivo deste trabalho utiliza ponto e virgula como separador de colunas, e necessario informar o parametro `sep=';'`.

```python
import pandas as pd

df = pd.read_csv('dados_pico_web.csv', sep=';')

print(df)
```

Nesse exemplo, a variavel `df` recebe o conteudo do arquivo CSV em formato de DataFrame. Um DataFrame e uma estrutura de dados bidimensional, parecida com uma tabela, formada por linhas e colunas.

O parametro `sep=';'` informa ao Pandas que as colunas do arquivo estao separadas por ponto e virgula. Sem esse parametro, o Pandas tentaria usar a virgula como separador padrao.

## 2. Como criar um subconjunto de dados a partir de um conjunto existente

Um subconjunto de dados e uma parte selecionada do conjunto original. Ele pode ser criado escolhendo apenas algumas colunas, algumas linhas ou registros que obedecem a determinada condicao.

### Subconjunto com colunas especificas

```python
subconjunto_colunas = df[['Duration', 'Pulse', 'Calories']]

print(subconjunto_colunas)
```

Nesse caso, o novo DataFrame chamado `subconjunto_colunas` contem apenas as colunas `Duration`, `Pulse` e `Calories`.

### Subconjunto com filtro de linhas

```python
subconjunto_filtro = df[df['Duration'] == 60]

print(subconjunto_filtro)
```

Esse comando cria um subconjunto contendo somente as linhas em que a coluna `Duration` possui valor igual a 60.

Tambem e possivel combinar colunas e filtros:

```python
subconjunto_final = df[df['Duration'] == 60][['Date', 'Duration', 'Calories']]

print(subconjunto_final)
```

Esse exemplo retorna apenas as colunas `Date`, `Duration` e `Calories` das atividades com duracao de 60 minutos.

## 3. Como configurar o numero maximo de linhas exibidas

Quando um conjunto de dados possui muitas linhas, o Pandas pode ocultar parte delas na visualizacao. Para configurar o numero maximo de linhas exibidas, utiliza-se `pd.set_option()`.

```python
pd.set_option('display.max_rows', 10)

print(df)
```

Nesse exemplo, o Pandas exibira no maximo 10 linhas ao imprimir o DataFrame. Essa configuracao e util quando se trabalha com grandes bases de dados, pois evita que a tela fique carregada com muitas informacoes.

Para exibir todas as linhas, pode-se usar:

```python
pd.set_option('display.max_rows', None)

print(df)
```

O valor `None` indica que nao ha limite maximo para a quantidade de linhas exibidas.

## 4. Como exibir as primeiras e ultimas N linhas

Para visualizar rapidamente o inicio de um conjunto de dados, utiliza-se o metodo `head()`. Ele exibe, por padrao, as cinco primeiras linhas do DataFrame.

```python
print(df.head())
```

Tambem e possivel informar a quantidade desejada de linhas:

```python
print(df.head(10))
```

Esse comando exibe as 10 primeiras linhas do conjunto de dados.

Para visualizar as ultimas linhas, utiliza-se o metodo `tail()`.

```python
print(df.tail())
```

Por padrao, `tail()` mostra as cinco ultimas linhas. Para definir outra quantidade:

```python
print(df.tail(10))
```

Esse comando exibe as 10 ultimas linhas do DataFrame.

Essas funcoes sao importantes para uma primeira verificacao dos dados, pois permitem observar rapidamente se o arquivo foi carregado corretamente, se as colunas foram reconhecidas e se ha valores estranhos ou ausentes.

## 5. Como exibir informacoes gerais sobre colunas, linhas e dados

Para obter informacoes gerais sobre o conjunto de dados, o Pandas oferece alguns metodos importantes.

### Verificar dimensoes do DataFrame

```python
print(df.shape)
```

O atributo `shape` retorna a quantidade de linhas e colunas do DataFrame. No caso deste conjunto, o resultado esperado e:

```python
(32, 6)
```

Isso significa que o conjunto possui 32 linhas e 6 colunas.

### Exibir nomes das colunas

```python
print(df.columns)
```

Esse comando mostra os nomes das colunas existentes no DataFrame, como `ID`, `Duration`, `Date`, `Pulse`, `Maxpulse` e `Calories`.

### Exibir informacoes gerais

```python
print(df.info())
```

O metodo `info()` apresenta informacoes como quantidade de linhas, colunas, nomes das colunas, quantidade de valores nao nulos e tipo de dado de cada coluna.

Ele e muito util para identificar problemas iniciais no conjunto de dados, como valores ausentes. Neste arquivo, por exemplo, ha valores `NaN` nas colunas `Date` e `Calories`.

### Exibir estatisticas descritivas

```python
print(df.describe())
```

O metodo `describe()` mostra estatisticas das colunas numericas, como contagem, media, desvio padrao, menor valor, maior valor e quartis.

Essas informacoes ajudam a compreender melhor a distribuicao dos dados. Por exemplo, ao analisar a coluna `Duration`, pode-se perceber que existe um valor muito alto, `450`, que pode representar um erro ou um valor fora do padrao.

### Verificar valores ausentes

```python
print(df.isna().sum())
```

Esse comando conta quantos valores ausentes existem em cada coluna. Essa etapa e importante porque valores ausentes podem prejudicar analises futuras e precisam ser tratados conforme o objetivo do projeto.

## Codigo completo

```python
import pandas as pd

# Leitura do arquivo CSV separado por ponto e virgula
df = pd.read_csv('dados_pico_web.csv', sep=';')

# Exibicao do conjunto de dados
print(df)

# Criacao de subconjunto com colunas especificas
subconjunto_colunas = df[['Duration', 'Pulse', 'Calories']]
print(subconjunto_colunas)

# Criacao de subconjunto com filtro
subconjunto_filtro = df[df['Duration'] == 60]
print(subconjunto_filtro)

# Configuracao do numero maximo de linhas exibidas
pd.set_option('display.max_rows', 10)
print(df)

# Exibicao das primeiras N linhas
print(df.head(10))

# Exibicao das ultimas N linhas
print(df.tail(10))

# Informacoes gerais sobre o DataFrame
print(df.shape)
print(df.columns)
print(df.info())

# Estatisticas descritivas
print(df.describe())

# Contagem de valores ausentes
print(df.isna().sum())
```

## Conclusao

A biblioteca Pandas e uma ferramenta essencial para o desenvolvimento de solucoes de Big Data em Python, principalmente nas etapas iniciais de leitura, exploracao e preparacao dos dados. Com ela, e possivel carregar arquivos CSV, criar subconjuntos, controlar a exibicao de linhas, visualizar partes especificas do conjunto e obter informacoes gerais sobre colunas, tipos de dados e valores ausentes.

Essas operacoes sao fundamentais porque permitem compreender a estrutura dos dados antes de realizar analises mais avancadas. No conjunto utilizado neste trabalho, foi possivel observar colunas numericas, datas, valores ausentes e ate possiveis inconsistencias, como uma duracao muito acima das demais. Assim, o Pandas contribui diretamente para uma analise de dados mais organizada, eficiente e confiavel.
