**Analise de Dados | DataLake MVP-F1: 75 Anos de Estatísticas da Fórmula 1 (Arquitetura em 3 Camadas)**

DataLake MVP-F1: 75 Anos de Estatísticas da Fórmula 1 (Arquitetura em 3 Camadas)
Este tópico detalha a arquitetura de um DataLake para o MVP-F1, abrangendo 75 anos de estatísticas da Fórmula 1, organizado em três camadas distintas: Bronze, Prata e Ouro. Essa arquitetura visa otimizar a ingestão, o processamento, a qualidade dos dados e a geração de insights para análise e tomada de decisões, utilizando Spark SQL e Python para visualização em gráficos e dashboards.


![image](https://github.com/user-attachments/assets/d134f0af-3cec-44e6-b9c3-e863e3f78962)


![image](https://github.com/user-attachments/assets/82972d2e-28df-4b1b-a3be-4fd88b3303e7)


![image](https://github.com/user-attachments/assets/01c8593f-d6f4-40ce-b970-46ef2c4b1fa0)


**1. Camada Bronze (Raw/Landing Zone):**

Objetivo: Armazenar os dados brutos e não transformados diretamente das fontes originais, preservando sua integridade e histórico completo. Serve como um arquivo histórico auditável.

Fontes de Dados:
Arquivos CSV (Extraídos do PostgreSQL): Cópias exatas dos arquivos CSV gerados na etapa inicial do ETL do PostgreSQL. Cada arquivo representa uma tabela (ex: races.csv, results.csv, drivers.csv).
Dados de Web Scraping (Formato Original): Se dados adicionais forem coletados diretamente da web (além do PostgreSQL), eles são armazenados em seu formato original (ex: JSON, HTML brutos).
Datasets Públicos (Formato Original): Arquivos de datasets públicos baixados (ex: CSV, JSON).

Estrutura de Armazenamento:
Organização por fonte de dados e data de ingestão. Exemplo:
/bronze/postgresql/csv/races/YYYY-MM-DD/races.csv
/bronze/web_scraping/YYYY-MM-DD/results.json
/bronze/public_datasets/YYYY-MM-DD/drivers.csv
Utilização de formatos de arquivo eficientes para armazenamento bruto, como CSV (inicialmente), podendo evoluir para formatos otimizados para Data Lakes (Parquet, Avro) para futuras ingestões diretas.

Processamento:
Mínimo processamento nesta camada. A principal tarefa é a ingestão e organização dos dados.
Podem ser aplicadas tarefas básicas de validação de esquema para garantir que os arquivos correspondam às expectativas básicas.
Spark SQL e Python:
Utilizados principalmente para leitura e inspeção dos dados brutos.
Consultas Spark SQL básicas para verificar a estrutura e o conteúdo dos arquivos.
Scripts Python para automatizar a ingestão e a movimentação de arquivos para esta camada.

**2. Camada Prata (Cleaned/Standardized Zone):**

Objetivo: Limpar, padronizar e estruturar os dados da camada Bronze para torná-los consistentes e prontos para análise. Aplicam-se transformações básicas para garantir a qualidade dos dados.

Processamento (com Spark SQL e Python):
Limpeza de Dados:
Tratamento de valores ausentes (imputação básica ou remoção, com documentação).
Correção de erros de digitação e inconsistências nos dados (ex: nomes de equipes, nacionalidades).
Conversão de tipos de dados para formatos consistentes (ex: datas, números).

Padronização:
Unificação de formatos de data e hora.
Padronização de nomes de pilotos e equipes.
Criação de identificadores únicos consistentes (business keys).

Estruturação:
Criação de tabelas gerenciadas ou externas no DataLake, seguindo um esquema bem definido (semelhante ao modelo Snowflake inicial).
Utilização de formatos de arquivo otimizados para leitura e processamento analítico (Parquet recomendado devido à eficiência e suporte a esquemas).

Enriquecimento Básico:
Criação de colunas derivadas simples, como ano da corrida a partir da data.

Estrutura de Armazenamento:
Organização em tabelas lógicas (Delta Tables no Fabric para funcionalidades ACID e versionamento):
/prata/drivers/
/prata/teams/
/prata/circuits/
/prata/seasons/
/prata/races/
/prata/results/
Formato de arquivo Parquet com particionamento estratégico (ex: por ano da temporada para otimizar consultas).
Spark SQL e Python:
Utilizados extensivamente para implementar a lógica de limpeza, padronização e estruturação dos dados.
DataFrames do PySpark para manipulação e transformação dos dados.
Consultas Spark SQL para validar a qualidade dos dados após as transformações.
Pipelines de dados no Fabric podem orquestrar os jobs Spark para processamento da camada Bronze para a Prata.

**3. Camada Ouro (Curated/Business Zone):**

Objetivo: Fornecer dados altamente refinados, agregados e modelados para atender a necessidades específicas de análise e geração de insights para tomada de decisões. Esta camada é otimizada para consultas analíticas e visualização.

Processamento (com Spark SQL e Python):
Modelagem de Dados Avançada (Esquema Snowflake): Implementação completa do esquema Snowflake com tabelas de dimensão normalizadas e uma tabela de fatos central (fact_race_results) para otimizar consultas de análise histórica.

Agregações e Cálculos:
Cálculo de métricas de desempenho chave (total de vitórias por piloto/equipe, pódios, pontos por temporada, etc.).
Criação de visões agregadas para facilitar a análise por diferentes dimensões (ex: desempenho por nacionalidade, desempenho em diferentes tipos de circuito).

Enriquecimento Avançado:
Integração com dados externos (se aplicável em futuras expansões, como dados climáticos, dados geográficos detalhados dos circuitos).
Criação de indicadores de desempenho (KPIs) relevantes para a análise da F1.
Estrutura de Armazenamento:
Organização em tabelas lógicas (Delta Tables) otimizadas para consultas analíticas:
/ouro/dim_drivers/
/ouro/dim_teams/
/ouro/dim_circuits/
/ouro/dim_seasons/
/ouro/dim_races/
/ouro/fact_race_results/
/ouro/agg_driver_performance/
/ouro/agg_team_performance/

Formato de arquivo Parquet com particionamento e clustering otimizados para os padrões de consulta esperados.

Criando a Camada Ouro do MVP-F1 no Data Lake MVP-F1 no Microsoft Fabric
Assumindo que você já possui um Data Lakehouse chamado "MVP-F1" no seu workspace do Microsoft Fabric e que as camadas Bronze e Prata já foram construídas com os dados relevantes da Fórmula 1, vamos detalhar os passos para criar a Camada Ouro.

Objetivo da Camada Ouro no MVP-F1:

A Camada Ouro terá como foco fornecer dados altamente refinados e modelados para atender a casos de uso específicos do seu MVP-F1. Alguns exemplos de dados que podem residir na Camada Ouro incluem:

Ranking de Pilotos: Listagem dos pilotos ordenados por diferentes métricas (vitórias, pódios, pontos totais, etc.).
Ranking de Construtores: Listagem dos construtores ordenados por diferentes métricas (vitórias, pódios, pontos totais, etc.).
Estatísticas Agregadas: Resumos estatísticos por piloto, construtor, temporada, corrida, etc.
Tabelas de Dimensão: Tabelas desnormalizadas e otimizadas para consultas analíticas (por exemplo, pilotos com informações demográficas e estatísticas de carreira).
Passos para Construir a Camada Ouro:

Utilizaremos um Notebook Python no Microsoft Fabric para ler os dados da Camada Prata, aplicar transformações e agregá-los para criar as tabelas da Camada Ouro, persistindo-as no formato Delta Lake.

1. Conectar ao Lakehouse MVP-F1:

Python

# Nome do seu Lakehouse
lakehouse_name = "MVP-F1"

# Ponto de montagem do Lakehouse (se necessário)
mount_point = f"/mnt/{lakehouse_name}"

# Se o Lakehouse ainda não estiver montado, execute o seguinte:
# mssparkutils.fs.mount(f"abfss://seu_container@seu_storage_account.dfs.core.windows.net/{lakehouse_name}", mount_point)

# Acessar o catálogo do Spark e selecionar o database padrão
spark.sql(f"USE CATALOG {lakehouse_name}")
spark.sql("USE DATABASE default") # Ou o database onde suas tabelas Prata estão
2. Carregar Dados da Camada Prata:

Identifique as tabelas da Camada Prata que contêm os dados necessários para construir a Camada Ouro. Por exemplo, você pode ter tabelas como race_results_silver, drivers_silver, constructors_silver, seasons_silver, etc.

Python

# Carregar as tabelas da Camada Prata
race_results_df_silver = spark.table("silver.race_results") # Assumindo que suas tabelas Prata estão no database 'silver'
drivers_df_silver = spark.table("silver.drivers")
constructors_df_silver = spark.table("silver.constructors")
seasons_df_silver = spark.table("silver.seasons")

# Exibir os schemas para entender a estrutura dos dados
race_results_df_silver.printSchema()
drivers_df_silver.printSchema()
constructors_df_silver.printSchema()
seasons_df_silver.printSchema()
3. Criar Tabelas de Ranking de Pilotos:

Aqui, vamos criar uma tabela de ranking de pilotos com base no número total de vitórias. Você pode expandir isso para incluir outras métricas.

Python

from pyspark.sql import functions as F
from pyspark.sql.window import Window

# Filtrar resultados onde a posição é 1 (vitória)
pilot_wins_df = race_results_df_silver.filter(F.col("position") == 1) \
    .groupBy("driverId") \
    .agg(F.count("*").alias("total_wins"))

# Juntar com a tabela de pilotos para obter o nome completo
pilot_ranking_df = pilot_wins_df.join(drivers_df_silver, "driverId", "inner") \
    .select("driverRef", F.concat_ws(" ", "firstName", "lastName").alias("full_name"), "total_wins") \
    .orderBy(F.col("total_wins").desc())

# Adicionar uma coluna de ranking
window_spec = Window.orderBy(F.col("total_wins").desc())
pilot_ranking_df = pilot_ranking_df.withColumn("rank", F.rank().over(window_spec))

# Persistir na Camada Ouro
gold_path = f"{mount_point}/gold"
pilot_ranking_df.write.mode("overwrite").format("delta").saveAsTable("gold.pilot_ranking_wins")

print("Tabela de ranking de pilotos por vitórias criada na Camada Ouro.")
pilot_ranking_df.show(truncate=False)
4. Criar Tabelas de Ranking de Construtores:

Similarmente, vamos criar uma tabela de ranking de construtores com base no número total de vitórias.

Python

# Filtrar resultados onde a posição é 1 (vitória)
constructor_wins_df = race_results_df_silver.filter(F.col("position") == 1) \
    .groupBy("constructorId") \
    .agg(F.count("*").alias("total_wins"))

# Juntar com a tabela de construtores para obter o nome
constructor_ranking_df = constructor_wins_df.join(constructors_df_silver, "constructorId", "inner") \
    .select("constructorRef", "name", "total_wins") \
    .orderBy(F.col("total_wins").desc())

# Adicionar uma coluna de ranking
window_spec = Window.orderBy(F.col("total_wins").desc())
constructor_ranking_df = constructor_ranking_df.withColumn("rank", F.rank().over(window_spec))

# Persistir na Camada Ouro
constructor_ranking_df.write.mode("overwrite").format("delta").saveAsTable("gold.constructor_ranking_wins")

print("Tabela de ranking de construtores por vitórias criada na Camada Ouro.")
constructor_ranking_df.show(truncate=False)

5. Criar Outras Tabelas da Camada Ouro (Exemplos):

Você pode criar outras tabelas na Camada Ouro para atender a diferentes necessidades de análise:

Pilotos com Estatísticas de Carreira: Juntar informações de pilotos com estatísticas agregadas de suas participações (total de corridas, pódios, pontos, etc.).
Resultados Detalhados por Temporada: Agregar resultados de corridas por temporada, incluindo informações de pilotos, construtores e pontuações.
Tabelas de Dimensão Desnormalizadas: Criar tabelas que combinem informações de diferentes entidades para facilitar consultas (por exemplo, uma tabela de "Resultados de Corrida Detalhados" com informações de piloto, construtor, circuito e temporada).
Exemplo de Criação de Tabela de Pilotos com Estatísticas de Carreira:

Python

# Calcular estatísticas de carreira dos pilotos
pilot_career_stats_df = race_results_df_silver.groupBy("driverId") \
    .agg(
        F.count("*").alias("total_races"),
        F.sum(F.col("points")).alias("total_points"),
        F.sum(F.when(F.col("position") <= 3, 1).otherwise(0)).alias("total_podiums"),
        F.sum(F.when(F.col("position") == 1, 1).otherwise(0)).alias("total_wins")
    )

# Juntar com a tabela de pilotos
pilot_career_info_df = drivers_df_silver.join(pilot_career_stats_df, "driverId", "inner") \
    .select("driverRef", F.concat_ws(" ", "firstName", "lastName").alias("full_name"), "*") \
    .drop("driverId", "firstName", "lastName")

# Persistir na Camada Ouro
pilot_career_info_df.write.mode("overwrite").format("delta").saveAsTable("gold.pilot_career_stats")

print("Tabela de estatísticas de carreira dos pilotos criada na Camada Ouro.")
pilot_career_info_df.show(truncate=False)

6. Otimizações e Considerações:

* 1. Formato Delta Lake: Certifique-se de salvar todas as tabelas da Camada Ouro no formato Delta Lake para aproveitar seus benefícios (transações ACID, versionamento, otimizações de leitura/escrita).

* 2. Particionamento: Considere particionar as tabelas da Camada Ouro por colunas relevantes (por exemplo, seasonId) para melhorar o desempenho das consultas, especialmente se você realizar muitas análises por temporada.

* 3. Nomeação das Tabelas: Use uma convenção de nomenclatura clara e consistente para as tabelas da Camada Ouro (por exemplo, gold.pilot_ranking_wins, gold.constructor_career_stats).

* 4. Documentação: Documente o propósito de cada tabela na Camada Ouro e as transformações aplicadas para criá-las.

* 5. Qualidade dos Dados: A Camada Ouro depende da qualidade dos dados nas camadas Bronze e Prata. Garanta que os dados foram devidamente limpos e transformados nas camadas anteriores.

* 6. Modelagem Dimensional: Pense em como modelar seus dados na Camada Ouro para facilitar as consultas analíticas. Tabelas de fatos (por exemplo, resultados de corridas) podem ser desnormalizadas com informações de dimensões (pilotos, construtores, circuitos, temporadas).

**Após criar a Camada Ouro, você poderá:**

* 1. Conectar ferramentas de visualização: Utilize o Power BI (integrado ao Microsoft Fabric) ou outras ferramentas para se conectar ao Lakehouse e construir dashboards e relatórios utilizando as tabelas da Camada Ouro.

* 2. Realizar análises avançadas: Execute consultas Spark SQL diretamente nas tabelas da Camada Ouro para obter insights mais profundos sobre os dados da Fórmula 1.
* 3. Compartilhar os dados: Compartilhe o Lakehouse ou tabelas específicas da Camada Ouro com outros usuários ou aplicações.
* 4. Ao seguir estas etapas e adaptando-as às necessidades específicas do seu MVP-F1, você construirá uma Camada Ouro valiosa e pronta para o consumo no seu Data Lake MVP-F1 no Microsoft Fabric. Lembre-se de executar as células do seu Notebook Python no Microsoft Fabric para criar as tabelas na Camada Ouro.

**Spark SQL e Python:**

* Utilizados para implementar a lógica de modelagem Snowflake, agregações e cálculos complexos.

* Criação de tabelas e visões analíticas utilizando Spark SQL.

* DataFrames do PySpark para manipulação e agregação dos dados.

* Notebooks Python para explorar os dados modelados e realizar análises específicas antes da visualização.

* Potencializando Insights e Tomada de Decisões:

**Consultas Spark SQL: A camada Ouro, com seu modelo Snowflake otimizado, permite realizar consultas Spark SQL eficientes para responder a perguntas de negócios e gerar insights:**

* "Quais pilotos tiveram o melhor desempenho (mais vitórias) na década de 1990?"

* "Qual equipe teve a maior média de pontos por corrida em circuitos de rua?"

* "Como a confiabilidade dos carros (taxa de abandonos) evoluiu ao longo das diferentes eras da F1?"

* "Quais nacionalidades de pilotos e equipes foram mais bem-sucedidas historicamente?"

* Consultas complexas envolvendo joins entre as tabelas de fatos e dimensões para análises multidimensionais.

* Análise com Python: Notebooks Python integrados ao Microsoft Fabric podem ser usados para:

Realizar análises estatísticas mais avançadas sobre os dados da camada Ouro.
Implementar algoritmos de análise preditiva (com dados adicionais), como previsão de desempenho futuro ou probabilidade de vitória.
Criar visualizações personalizadas e explorar relações complexas nos dados.

**Gráficos e Dashboards (Microsoft Fabric e Power BI):**

**Power BI: Conectar-se diretamente às tabelas da camada Ouro (Delta Tables) para criar dashboards interativos e visualizações ricas:**

**Rankings dinâmicos de pilotos e equipes.**

**Gráficos de linha mostrando a evolução do desempenho ao longo do tempo.**

**Mapas interativos mostrando o sucesso em diferentes circuitos.**

**Dashboards de resumo com KPIs chave (total de títulos, vitórias, etc.).**

**Filtros e segmentações para permitir a exploração detalhada dos dados.**

**Notebook Python: Utilizar bibliotecas de visualização (Matplotlib, Seaborn, Plotly) para gerar gráficos personalizados e incorporá-los em relatórios ou dashboards.**

**Benefícios da Arquitetura em 3 Camadas:**

_* Qualidade dos Dados: A camada Prata garante que os dados sejam limpos e consistentes antes de serem usados para análise._
_* Performance: A camada Ouro, com seu modelo otimizado, melhora o desempenho das consultas analíticas._
_* Flexibilidade: Cada camada atende a um propósito específico, permitindo diferentes níveis de processamento e análise._
_* Auditabilidade: A camada Bronze preserva os dados brutos para rastreamento e auditoria._
_* Escalabilidade: O DataLake no Microsoft Fabric (com Spark) é altamente escalável para lidar com grandes volumes de dados históricos._
_* Governança de Dados: Permite a implementação de políticas de governança e segurança em cada camada._

Ao implementar este DataLake em três camadas, o MVP-F1 estará bem posicionado para desbloquear insights significativos a partir de 75 anos de história da Fórmula 1, capacitando análises profundas e informando a tomada de decisões para diversos stakeholders.