**# Modelagem de Dados MVP-1 | Catálogo**

Modelo de dados em Esquema Snowflake, como em um Data Warehouse e criado um Data Lake MVP-F1 no Microsoft Fabric com Power Bi contendo 14 Tabelas.

![image](https://github.com/user-attachments/assets/2b531275-9301-4916-85ee-9c7c3c90f5e1)

Este documento descreve a modelagem de dados em esquema Snowflake para o MVP-F1, construído a partir de dados extraídos de um banco de dados PostgreSQL e armazenados em um DataLake no Microsoft Fabric. O objetivo é otimizar a análise de dados históricos da Fórmula 1 ao longo de 75 anos.

**1. Visão Geral da Arquitetura**
O fluxo de dados para este modelo Snowflake segue os seguintes passos:

_Extração (E): Dados históricos da Fórmula 1 são extraídos de diversas fontes, com foco inicial no banco de dados PostgreSQL._

_Transformação (T): Os dados extraídos são transformados e limpos para garantir a qualidade e consistência. Esta etapa pode envolver padronização de formatos, tratamento de valores ausentes e criação de chaves primárias e estrangeiras._

_Carga (L): Os dados transformados são carregados no DataLake do Microsoft Fabric, seguindo uma estrutura otimizada para o modelo Snowflake._

Modelagem Snowflake: Os dados no DataLake são então estruturados seguindo o esquema Snowflake, com tabelas de dimensão normalizadas e uma tabela de fatos central.

Análise e Visualização: Os dados modelados são consultados e analisados utilizando notebooks Python com SparkSQL e visualizados através de gráficos e dashboards no Microsoft Fabric (Power BI).

**2. Modelagem de Dados Snowflake**
O esquema Snowflake para o MVP-F1 é composto por uma tabela de fatos central (fact_race_results) e diversas tabelas de dimensão que a referenciam. Este modelo visa minimizar a redundância de dados e otimizar as consultas analíticas.

**2.1. Tabelas de Dimensão:**

dim_drivers: Contém informações sobre os pilotos.

driver_sk (Surrogate Key - Chave Primária)
driver_id (Business Key - ID único do piloto na fonte de dados original)
driver_ref (Referência do piloto - usado em algumas fontes de dados)
number (Número do piloto - pode variar ao longo da carreira)
code (Código de três letras do piloto)
forename (Primeiro nome do piloto)
surname (Sobrenome do piloto)
dob (Data de nascimento)
nationality (Nacionalidade)
dim_teams: Contém informações sobre as equipes (construtores).

team_sk (Surrogate Key - Chave Primária)
constructor_id (Business Key - ID único da equipe na fonte de dados original)
constructor_ref (Referência da equipe - usado em algumas fontes de dados)
name (Nome da equipe)
nationality (Nacionalidade da equipe)
dim_circuits: Contém informações sobre os circuitos onde as corridas foram realizadas.

circuit_sk (Surrogate Key - Chave Primária)
circuit_id (Business Key - ID único do circuito na fonte de dados original)
circuit_ref (Referência do circuito - usado em algumas fontes de dados)
name (Nome do circuito)
location (Localização do circuito)
country (País do circuito)
latitude
longitude
altitude
dim_seasons: Contém informações sobre as temporadas.

season_sk (Surrogate Key - Chave Primária)
year (Ano da temporada)
dim_races: Contém informações sobre cada corrida individual.

race_sk (Surrogate Key - Chave Primária)
race_id (Business Key - ID único da corrida na fonte de dados original)
season_fk (Foreign Key referenciando dim_seasons)
circuit_fk (Foreign Key referenciando dim_circuits)
name (Nome da corrida)
date (Data da corrida)
time (Horário da corrida - se disponível)
round (Número da rodada na temporada)

**2.2. Tabela de Fatos:**

fact_race_results: Contém os resultados de cada piloto em cada corrida.
race_result_sk (Surrogate Key - Chave Primária)
race_fk (Foreign Key referenciando dim_races)
driver_fk (Foreign Key referenciando dim_drivers)
team_fk (Foreign Key referenciando dim_teams)
position (Posição final na corrida)
position_order (Ordem da posição final)
points (Pontos ganhos na corrida)
laps (Número de voltas completadas)
time (Tempo total de corrida - se aplicável)
milliseconds (Tempo total de corrida em milissegundos - para comparação)
fastest_lap (Número da volta mais rápida)
rank (Ranking da volta mais rápida)
fastest_lap_time (Tempo da volta mais rápida)
fastest_lap_speed (Velocidade da volta mais rápida)
status (Status final do piloto na corrida - ex: Finished, DNF, DNS)

**2.3. Relacionamentos:**

fact_race_results possui chaves estrangeiras (race_fk, driver_fk, team_fk) que referenciam as chaves primárias das tabelas de dimensão correspondentes.
dim_races possui chaves estrangeiras (season_fk, circuit_fk) que referenciam as chaves primárias de dim_seasons e dim_circuits, respectivamente.

**3. Linhagem dos Dados**
**A linhagem dos dados para este MVP-F1 é rastreada da seguinte forma:**

_**Fonte Primária Inicial: **_
Os dados são inicialmente extraídos do banco de dados PostgreSQL. Este banco de dados é alimentado por dados históricos da Fórmula 1 coletados através de Web Scraping de sites especializados em estatísticas de F1 (ex: [Nome de um site de exemplo], [Outro site de exemplo]). A técnica de web scraping envolveu a análise da estrutura HTML das páginas web, a identificação dos elementos contendo as informações relevantes e a utilização de bibliotecas Python como Beautiful Soup e requests para extrair esses dados de forma programática.
Dataset Composto (PostgreSQL): O conjunto de dados no PostgreSQL foi composto pela combinação de dados extraídos de múltiplas páginas e potencialmente complementado com dados de outras fontes (como arquivos CSV públicos, se aplicável). A técnica de integração de dados foi utilizada para combinar essas diferentes fontes em um esquema relacional dentro do PostgreSQL. Isso envolveu o mapeamento de campos, a resolução de inconsistências e a criação de relacionamentos entre as diferentes tabelas.

****__ETL para CSV: __****
Os dados do PostgreSQL foram extraídos utilizando consultas SQL e exportados para arquivos CSV (Comma Separated Values) como um formato intermediário para facilitar a ingestão no Microsoft Fabric.
DataLake no Microsoft Fabric: Os arquivos CSV foram então carregados no DataLake (Lakehouse) do Microsoft Fabric utilizando Pipelines do Data Factory ou notebooks Spark. A estrutura inicial no DataLake pode ser baseada em pastas correspondentes às tabelas do PostgreSQL ou aos arquivos CSV.
Modelagem Snowflake no Fabric: Através de notebooks Spark ou ferramentas de transformação de dados do Fabric, os dados no DataLake são transformados e carregados nas tabelas gerenciadas ou não gerenciadas do Lakehouse, seguindo o esquema Snowflake descrito na seção 2. As chaves primárias e estrangeiras são definidas para estabelecer os relacionamentos entre as tabelas de fatos e dimensões.

**4. Considerações e Próximos Passos**

* Granularidade da Tabela de Fatos: A tabela fact_race_results possui a granularidade de um resultado de um piloto em uma corrida específica.

* Chaves Surrogate: A utilização de chaves surrogate (*_sk) garante a unicidade e a independência das chaves primárias em relação às chaves de negócio das fontes de dados originais.

* Normalização das Dimensões: As tabelas de dimensão são normalizadas para reduzir a redundância de dados e facilitar a manutenção.

* Linhagem Detalhada: Em um cenário de produção, uma ferramenta de linhagem de dados dedicada seria recomendada para rastrear o fluxo dos dados de forma mais granular e automatizada.

* Expansão do Modelo: Futuras iterações do MVP-F1 podem incluir mais tabelas de dimensão (ex: dim_status para os diferentes status de corrida) e mais fatos (ex: dados de qualificação).

Este modelo Snowflake no Microsoft Fabric fornece uma estrutura otimizada para analisar os dados históricos da Fórmula 1, permitindo a geração de insights valiosos sobre o desempenho de pilotos, equipes e a evolução do esporte ao longo de seus 75 anos. A rastreabilidade da linhagem dos dados garante a compreensão da origem e da transformação das informações utilizadas nas análises.