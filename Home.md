Qual o objetivo do comando cache em Spark? 
Consegue alocar um dado na memória cache aumentando o desempenho de sua consulta.

O mesmo código implementado em Spark é normalmente mais rápido que a implementação equivalente em 
MapReduce. Por quê? 
O sparks faz o processamento em sua memória evitando acessos desnecessários de I/O nos discos. Ele possui a habilidade de encadeamento de tarefas que permitem evitar o consumo e a leitura dos discos em processamento de aplicações.


Qual é a função do SparkContext? 
Permite a aplicação Spark acessar o Cluster com a ajuda do Resource Manager.

Explique com suas palavras o que é Resilient Distributed Datasets (RDD). 
A base do Spark que é imutável  coleção imutável de objetos que computam em vários dadoss aglomerados em um cluster. Ele persiste e recomputa qualquer tipo de erro ou dano nas partições no Spark, podendo ser distribuído em múltiplos nós e permitindo com que você trabalhe apenas com os dados que sejam relevantes.


GroupByKey é menos eficiente que reduceByKey em grandes dataset. Por quê? 
Os dois conseguem te devolver os mesmo resultados, porém com o GroupByKey ele agrupar os dados comuns em uma chave antes mesmo de fazer a pesquisa dentro de um banco/nodes.


Explique o que o código Scala abaixo faz. 
val textFile = sc.textFile("hdfs://...") 
textFile está guardando um arquivo do HDFS;


val counts = textFile.flatMap(line => line.split(" ")) 
Counts está armazenando os valores encontrados dentro do textFiles que passaram por um tratamento de flatMap, que por sua vez lê o arquivo e consegue ver quais são as chaves do dicionário representadas pelo split de " ".

.map(word => (word, 1)) 
O map agira como um array, amazenando na variável word a primeira letra de cada palavra do array.

.reduceByKey(_ + _) 
Ira fazer o agrupamento.

counts.saveAsTextFile("hdfs://...") 
Salvará o arquivo dentro do HDFS como texto.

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
