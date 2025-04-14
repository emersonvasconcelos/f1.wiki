**Insights, Estatísticas e Gráficos >> Análise de Dados & Solução de Problemas.**

![image](https://github.com/user-attachments/assets/d76f88e5-b4a7-4367-9f8e-7a79c62ecaeb)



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

**>> MVP-F1 Solução de Problemas com Insights :**

![image](https://github.com/user-attachments/assets/98f4abd1-1705-40b9-966b-0e5db203d19e)


![image](https://github.com/user-attachments/assets/baaffe5c-9c0e-44c0-a190-7544b6ca2c2b)


![image](https://github.com/user-attachments/assets/13498385-bcb8-4406-aa16-aaa439e54686)


![image](https://github.com/user-attachments/assets/43bd8ec6-2d44-48cc-8466-b4eaccebe4f6)


![image](https://github.com/user-attachments/assets/92a4db59-a270-4092-b660-0232ea0181e3)


![image](https://github.com/user-attachments/assets/06f4ed61-3b17-4ef8-87b4-32ccfa847d22)


![image](https://github.com/user-attachments/assets/d8509346-6d5c-4cb3-a0c5-8e035539f4f5)


Perguntas:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/emers/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/emers/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.79in .51in .79in .51in;
	mso-header-margin:.31in;
	mso-footer-margin:.31in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Perg | Notebook   MVP_F1_Ranking_Vitorias { Spark SQL } | Análise
-- | -- | --
1 | Qual o Ranking de   Vitórias por Pilotos? | Objetivo é ter um   Ranking dos Pilotos com Mais Vitorias em 75 anos de F1.
2 | Quais são todas as   Equipes que participaram na F1 ao longo de 75 anos? | Listar Todas as   Equipes/Construtores que participaram nos 75 anos de F1.
3 | Quais são Todos os   Status de Telemetria? | Listar Todos os   Status de Defeitos, NC, Voltas e Conclusão da Corrida pelos Pilotos
4 | Qual o Ranking de   Vitórias por Construtores ? | Objetivo é ter um   Ranking com a Estatistica de Constrtutores com Mais Vitorias em 75 anos de   F1.
5 | Qual o Número de   Vitórias GPs da FERRARI? | Benchmark com a   Performance da FERRARI em 75 anos de F1.
6 | Estatistica > Qual   o Número de Vitórias GPs por Pilotos ? | Realizar uma   Estatística de Vitórias dos Pilotos em cada Temporada F1.
7 | Qual o Número de   Vitórias GPs por Ano ? | Realizar uma Análise   de Vitórias dos Pilotos em cada Temporada F1.
8 | Qual o Ranking Pontuação do   Campeonato por Pilotos por Ano | Objetivo é Medir o Percentual de   Aproveitamento dos Pontos Disputados na Temporada
9 | Classificação de Pilotos por Ano | Realizar uma Estatística com   Somatorio de Pontos dos Pilotos na Temporada F1.
10 | Classificação de   Construtores por Ano. | Realizar uma   Estatística com Somatorio de Pontos dos Construtores na Temporada F1.
11 | Ranking de Pilotos   Campeões | Objetivo é ter um   Ranking do Somatorio de Pontos dos Pilotos na Temporada F1.
12 | Estatística de   Pilotos mais Vitoriosos | Objetivo é ter Um   Ranking com TODOS os Pilotos Campeõesnos 75 anos de F1;
13 | Ranking de   Construtores Campeões | Objetivo é Listar as   Equipes mais Vitoriosas no Campeonato de Construtores nos 75 anos de F1.
14 | Estatistica de   Construtores mais Vitoriosos | Objetivo é ter Um   Ranking com TODOS as Equipes Vitoriosas com sua respectiva pontuação.
15 | Estatistica de   Campeonato de Construtores por Ano | Objetivo é ter Um   Ranking com TODAS as Equipes CAMPEÂS em Cada Ano nos 75 anos de F1.
16 | Estatistica de   Performance Ayrton Senna nos 10 anos de F1 | Objetivo é ter   Estatística das 41 Vitórias de Ayrton Senna por Temporada.



</body>

</html>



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

>> 5. Qual o Número de Vitórias GPs da FERRARI?

![image](https://github.com/user-attachments/assets/51add601-34db-433e-86ce-235b1e26d9cc)

![image](https://github.com/user-attachments/assets/489e78cd-05da-4a53-a455-1d1b6921eecf)

![image](https://github.com/user-attachments/assets/e594f8c6-8229-460b-84bf-80b05448e1f6)

>> 6. Estatistica > Qual o Número de Vitórias GPs por Pilotos ?

![image](https://github.com/user-attachments/assets/6597c08d-91f1-4ab1-b2f5-8de5a520dc8f)

![image](https://github.com/user-attachments/assets/1cbe928e-3d06-42f1-a3fa-5f5d2b1e50d2)

>> 7.  Qual o Número de Vitórias GPs por Ano ?

![image](https://github.com/user-attachments/assets/7efd06df-e309-4f91-90a6-25112ec45cc8)

![image](https://github.com/user-attachments/assets/33e8023e-92b0-4aac-9b91-ae7604d1a4e8)

![image](https://github.com/user-attachments/assets/179fe69f-4d21-4514-93ed-fad37439410b)

![image](https://github.com/user-attachments/assets/b20538f1-8d7e-41f6-98bf-555307da8db7)

>> 8. Classificação Pilotos por Ano.

![image](https://github.com/user-attachments/assets/161e91aa-b1a1-4515-a008-abb6629834db)

![image](https://github.com/user-attachments/assets/0f877cbf-1db6-4a18-b473-db85b4a25eb6)

>> 9. Classificação de Construtores por Ano.

![image](https://github.com/user-attachments/assets/7c16c1e0-cf41-4723-a43c-72e08a0dadd6)

![image](https://github.com/user-attachments/assets/b10adacd-b834-40f0-a1a1-2dab5c0dd34f)

>> 10. Ranking de Pilotos Campeões

![image](https://github.com/user-attachments/assets/9f63dafb-5995-4fd8-8155-fb98835b052a)

>> 11. Estatística de Pilotos mais Vitoriosos

![image](https://github.com/user-attachments/assets/c305bd41-046d-49a2-b932-5ee4f939f0f7)

>> 12. Ranking de Construtores Campeões

![image](https://github.com/user-attachments/assets/709bf111-1d84-4f50-b9c5-091eaaffb8a9)

>> 13. Estatistica de Construtores mais Vitoriosos

![image](https://github.com/user-attachments/assets/8914a09f-4868-4e7b-a815-464addacbc99)

![image](https://github.com/user-attachments/assets/4205ebd4-1be5-4875-8db8-2bcd94f3caa3)

>> 14. Estatistica de Campeonato de Construtores por Ano

![image](https://github.com/user-attachments/assets/a74c54b8-ddd7-486d-85d4-c44120c36bba)

>> 15. Estatistica de Vitorias de Senna durante os 10 anos que Pilotou de 1984 a 1994

![image](https://github.com/user-attachments/assets/e8b1d6df-91d6-4e08-af74-f9f70d08f818)

![image](https://github.com/user-attachments/assets/cabe18d1-b6d1-41de-942c-206d41605010)

![image](https://github.com/user-attachments/assets/43b47ad7-aab3-4f8c-b19c-309dd8ab2f61)

![image](https://github.com/user-attachments/assets/2d73a070-65b9-44b5-a952-0499acc33263)

![image](https://github.com/user-attachments/assets/89135587-5772-45a6-b7fc-a2692c642956)





















