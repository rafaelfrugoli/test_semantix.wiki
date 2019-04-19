Qual o objetivo do comando cache em Spark? 
Consegue alocar um dado na memória cache aumentando o desempenho de sua consulta.

O mesmo código implementado em Spark é normalmente mais rápido que a implementação equivalente em 
MapReduce. Por quê? 
O sparks faz o processamento em sua memória evitando acessos desnecessários de I/O nos discos. Ele possui a habilidade de encadeamento de tarefas que permitem evitar o consumo e a leitura dos discos em processamento de aplicações.


Qual é a função do SparkContext? 
Explique com suas palavras o que é Resilient Distributed Datasets (RDD). 
SparkContext is the entry gate of Apache Sparkfunctionality. The most important step of any Spark driver application is to generate SparkContext. It allows your Spark Application to access Spark Cluster with the help of Resource Manager 
RDD stands for “Resilient distributed dataset”. It is the basic data structure of Apache Spark. RDD in Apache Spark is an immutable collection of objects which computes on the various nodes of the cluster.
Resilient, i.e. fault-tolerant with the help of RDD DAG and thus can recompute missing or damaged partitions due to node failures in Spark.
Distributed, since Data resides on multiple nodes.
Dataset represents records of the data you work with.

GroupByKey é menos eficiente que reduceByKey em grandes dataset. Por quê? 

While both reducebykey and groupbykey will produce the same answer, the reduceByKey example works much better on a large dataset. That's because Spark knows it can combine output with a common key on each partition before shuffling the data.


Este documento é confidencial e não pode ser distribuído, copiado em parte ou na sua totalidade Explique o que o código Scala abaixo faz. 
val textFile = sc.textFile("hdfs://...") 
val counts = textFile.flatMap(line => line.split(" ")) 
.map(word => (word, 1)) 
.reduceByKey(_ + _) 
counts.saveAsTextFile("hdfs://...") 
HTTP requests to the NASA Kennedy Space Center WWW server 
Fonte oficial do dateset: http://ita.ee.lbl.gov/html/contrib/NASA- HTTP.html 
Dados: 
● Jul 01 to Jul 31, ASCII format, 20.7 MB gzip compressed, 205.2 MB. 
● Aug 04 to Aug 31, ASCII format, 21.8 MB gzip compressed, 167.8 MB. 
Sobre o dataset: Esses dois conjuntos de dados possuem todas as requisições HTTP para o servidor da NASA Kennedy 
Space Center WWW na Flórida para um período específico. 
Os logs estão em arquivos ASCII com uma linha por requisição com as seguintes colunas: 
● Host fazendo a requisição. Um hostname quando possível, caso contrário o endereço de internet se o nome não puder ser identificado. 
● Timestamp no formato "DIA/MÊS/ANO:HH:MM:SS TIMEZONE" 
● Requisição (entre aspas) 
● Código do retorno HTTP 
● Total de bytes retornados 
Questões 
Responda as seguintes questões devem ser desenvolvidas em Spark utilizando a sua linguagem de preferência.
               1. Número de hosts únicos. 
2. O total de erros 404. 
3. Os 5 URLs que mais causaram erro 404. 
4. Quantidade de erros 404 por dia. 
5. O total de bytes retornados. 
Este documento é confidencial e não pode ser distribuído, copiado em parte ou na sua totalidade 
