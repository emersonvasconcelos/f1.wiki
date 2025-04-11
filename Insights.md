**Insights, Estatísticas e Gráficos >> Análise de Dados & Solução de Problemas.**


**Força do Microsoft Fabric com Python e Spark SQL para Análise de Dados no DataLake MVP-F1 (75 Anos)**
**O Microsoft Fabric, com sua integração nativa de Python e Spark SQL, oferece uma plataforma poderosa e unificada para a análise dos dados históricos da Fórmula 1 no DataLake MVP-F1. Essa combinação permite abordar a análise em duas etapas cruciais: qualidade de dados e solução do problema (geração de insights).**

**1. Etapa 1: Qualidade dos Dados**

Nesta etapa, o objetivo é garantir que os dados nas camadas Bronze e Prata do DataLake sejam confiáveis, consistentes e adequados para análise. Python e Spark SQL no Fabric oferecem as ferramentas necessárias para identificar, analisar e corrigir problemas de qualidade dos dados.

**Leitura e Inspeção dos Dados:**

* Spark SQL: Permite consultas rápidas e eficientes para explorar grandes volumes de dados diretamente no DataLake. Podemos usar comandos SELECT, LIMIT, DESCRIBE para entender o esquema, visualizar amostras e obter estatísticas básicas (contagem, média, máximo, mínimo).

* Python (PySpark): Oferece a flexibilidade dos DataFrames do PySpark para carregar e manipular os dados de forma programática. Podemos usar funções como printSchema(), show(), describe() para inspeção inicial.

Identificação de Valores Ausentes:

* Spark SQL: Funções como COUNT(*) e COUNT(column_name) podem ser usadas para identificar colunas com valores nulos ou ausentes. Podemos agrupar e contar valores ausentes por diferentes dimensões (ex: por temporada, por equipe).

* Python (PySpark): Métodos como isNull() e isnan() combinados com filter() e count() permitem identificar e quantificar valores ausentes em colunas específicas ou no dataset inteiro. A função na.drop() e na.fill() podem ser usadas para lidar com valores ausentes (com cautela e documentação).

Detecção de Duplicatas:

* Spark SQL: A cláusula GROUP BY combinada com COUNT(*) pode identificar registros duplicados em colunas chave (ex: race_id, driver_id, position). Podemos usar ROW_NUMBER() com PARTITION BY para numerar duplicatas e removê-las.

* Python (PySpark): O método dropDuplicates() permite remover linhas duplicadas com base em colunas específicas ou em todas as colunas.
* Análise de Consistência e Formato:

Spark SQL: Podemos usar funções como LENGTH(), SUBSTR(), TRIM(), e expressões regulares (RLIKE) para verificar a consistência de formatos de string (ex: datas, nomes). A função CAST() pode ser usada para converter tipos de dados.

Python (PySpark): Oferece poderosas funcionalidades de manipulação de strings e datas através das funções pyspark.sql.functions (regexp_replace, to_date, date_format). Podemos criar UDFs (User Defined Functions) em Python para lógica de validação mais complexa.
Identificação de Outliers:

* Spark SQL: Podemos calcular estatísticas descritivas (quartis, desvio padrão) usando funções agregadas e identificar valores que estão fora de um intervalo aceitável.
* Python (PySpark): Bibliotecas como Pandas (convertendo para Pandas DataFrame para análise local em amostras) ou funções do PySpark podem ser usadas para calcular z-scores ou utilizar métodos estatísticos para identificar outliers.

**Validação de Integridade Referencial:**

* Spark SQL: Podemos usar LEFT JOIN e verificar por valores nulos nas chaves estrangeiras para identificar registros na tabela de fatos que não possuem correspondência nas tabelas de dimensão (e vice-versa).

**2. Etapa 2: Solução do Problema (Geração de Insights)**

Uma vez que os dados tenham passado por um processo de garantia de qualidade, Python e Spark SQL no Fabric se tornam ferramentas poderosas para extrair insights valiosos e responder a perguntas de negócios sobre os 75 anos da Fórmula 1.

**Análise Exploratória de Dados (EDA):**

* **Spark SQL:** Permite realizar agregações complexas (GROUP BY, AVG, SUM, MAX, MIN), aplicar filtros (WHERE), ordenar resultados (ORDER BY), e criar janelas de análise (WINDOW FUNCTIONS) para explorar relações e tendências nos dados históricos.

* Python (PySpark com Pandas): Podemos amostrar grandes datasets usando PySpark e convertê-los para Pandas DataFrames para utilizar as ricas funcionalidades de EDA do Pandas (visualizações com Matplotlib e Seaborn, cálculos estatísticos).

* Criação de Métricas e KPIs:

* **Spark SQL:** Podemos definir métricas chave de desempenho (KPIs) diretamente com consultas SQL (ex: calcular a taxa de vitória de um piloto, a média de pontos por corrida de uma equipe ao longo de uma década).
* Python (PySpark): Permite criar funções para calcular KPIs mais complexos e aplicá-las aos DataFrames do PySpark.

* Análise de Tendências Temporais:

* **Spark SQL:** Funções de janela (LAG, LEAD, RANK, DENSE_RANK) são cruciais para analisar a evolução do desempenho ao longo do tempo (ex: comparar o desempenho de um piloto na temporada atual com as anteriores).
* Python (PySpark com Pandas): Facilita a manipulação de séries temporais e a aplicação de modelos estatísticos para identificar tendências e sazonalidades.

* Análise Comparativa:

* **Spark SQL:** Joins entre diferentes tabelas (fato e dimensões) permitem comparar o desempenho de pilotos em diferentes equipes, em diferentes circuitos, ou ao longo de diferentes eras.
* Python (PySpark): A flexibilidade dos DataFrames facilita a criação de comparações complexas e a aplicação de testes estatísticos para verificar diferenças significativas.

* Geração de Visualizações (Integrado com Power BI e Bibliotecas Python):

* **Power BI** (Conectado ao DataLake): O Microsoft Fabric permite conectar diretamente o Power BI aos dados processados no DataLake (nas camadas Prata ou Ouro). Podemos criar dashboards interativos e visualizações personalizadas sem escrever código.
* Python (Matplotlib, Seaborn, Plotly): Dentro de notebooks Python no Fabric, podemos usar essas bibliotecas para gerar gráficos estáticos e interativos diretamente a partir dos DataFrames do PySpark ou Pandas. Esses gráficos podem ser incorporados em relatórios ou dashboards.

* Análise Preditiva (com Spark MLlib e Azure Machine Learning):

* **Python** (PySpark com MLlib): A biblioteca MLlib do Spark oferece ferramentas para construir e aplicar modelos de machine learning (regressão, classificação, clustering) diretamente nos dados históricos para realizar análises preditivas (ex: prever o potencial de um piloto com base em suas primeiras temporadas, prever a probabilidade de um abandono).

* Integração com Azure Machine Learning: Para modelos mais complexos e gerenciamento de ciclo de vida de ML, o Fabric se integra com o Azure Machine Learning.

_**Força Combinada de Python e Spark SQL no Fabric:**_

* Escalabilidade: Spark SQL lida eficientemente com grandes volumes de dados históricos, processando-os em paralelo. Python (com PySpark) aproveita essa escalabilidade para tarefas de manipulação e análise mais complexas.
* Flexibilidade: Python oferece uma vasta gama de bibliotecas para análise estatística, visualização e machine learning, complementando as capacidades de consulta e processamento de dados do Spark SQL.
* Integração: O Microsoft Fabric unifica esses ambientes, permitindo que cientistas de dados e analistas trabalhem de forma fluida entre Spark SQL e Python notebooks, acessando os mesmos dados no DataLake.
* Performance: O motor Spark otimizado no Fabric garante um bom desempenho para ambas as linguagens.
* Colaboração: O ambiente compartilhado do Fabric facilita a colaboração entre membros da equipe que podem preferir diferentes linguagens ou ferramentas.

Em resumo, o Microsoft Fabric fornece um ambiente robusto e completo para a análise dos dados históricos da Fórmula 1. A combinação da escalabilidade e poder de processamento do Spark SQL com a flexibilidade e as ricas bibliotecas do Python permite realizar desde a limpeza e validação dos dados até a exploração, modelagem e visualização para gerar insights valiosos e embasar a tomada de decisões sobre a rica história do esporte.

Solução de Problemas MVP-F1:

Perguntas:

>> 1. Qual o Ranking de Vitórias por Pilotos?

![image](https://github.com/user-attachments/assets/86cc0f86-89f0-40f7-bd2c-2fcae22a61aa)

![image](https://github.com/user-attachments/assets/daab4cf8-4be8-4563-a259-4bfb221d0bd9)

>> 2. Quais são todas as Equipes que participaram na F1 ao longo de 75 anos?

![image](https://github.com/user-attachments/assets/43263294-b17d-482e-92aa-84d13e86353b)

>> 3. Quais são Todos os Status de Telemetria?

![image](https://github.com/user-attachments/assets/f528c9f6-7c7d-464f-a925-d14be5fb1a10)

>> 4. Qual o Ranking de Vitórias por Construtores ?

![image](https://github.com/user-attachments/assets/0b27efcc-b490-4cdd-8018-17b0d9aaba5f)

![image](https://github.com/user-attachments/assets/c18d1213-59fd-4c62-bb97-2fa4c0e3edc7)

![image](https://github.com/user-attachments/assets/66127dab-1a6b-4f7b-9d09-150c45d39e62)

![image](https://github.com/user-attachments/assets/6b6d7235-73d6-4573-b4c7-8274f03b26cd)





