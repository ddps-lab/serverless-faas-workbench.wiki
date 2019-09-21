# MapReduce
**Library** : multiprocessing

MapReduce WordCount workload, which counts the number of occurrences of each word in a given partitioned input dataset from Wikipedia(http://en.wikipedia.org/wiki/Wikipedia_database).

<img src='https://user-images.githubusercontent.com/10591350/65368973-7b0fc100-dc82-11e9-9b81-105dbddfcbfe.png' width=500px>

### Lambda
Driver ([code](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/aws/cpu-memory/mapreduce/driver/lambda_function.py)) Driver invoke multiple Map function(mapper) for parallel processing. It continues to create subsequent stages of reducers until a single reduced output is created.

Mapper ([code](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/aws/cpu-memory/mapreduce/mapper/lambda_function.py)) In this example, the mapper maps the occurrence on computer language ("JavaScript", "Java", "PHP", "Python", "C#", "C++", "Ruby", "CSS", "Objective-C", "Perl", "Scala", "Haskell", "MATLAB", "Clojure", "Groovy")

Reducer ([code](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/aws/cpu-memory/mapreduce/reducer/lambda_function.py)) Reducer keeps a dictionary of aggregate sums of occurrence of computer language.