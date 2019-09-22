![function_bench_title](https://user-images.githubusercontent.com/10591350/56712288-ec495780-6768-11e9-96a4-99f6ed9b3c9c.png)
A Suite of Workloads for Serverless Cloud Function Service

The FunctionBench is composed of micro benchmark and application workload; the micro-benchmark uses simple system calls to measure performance of resources exclusively, and the application-benchmark represents realistic data-oriented applications that generally utilize various resources together. With the introduction of FunctionBench, we believe that researchers can easily deploy function applications to evaluate their proposed systems and algorithms justly. To the best of our knowledge, the proposed FunctionBench is the first publicly available realistic FaaS workload suites that are ready to be deployed on public cloud services.

## FunctionBench workbench list
### 1. CPU & Memory
 - [Float Operations(sin, cos, sqrt)](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/float-operation)
 - [MatMul(square matrix multiplication)](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/matmul)
 - [Linpack(solve linear equations Ax = b)](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/linpack)
 - [MapReduce](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/mapreduce)
 - [Chameleon](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/chameleon)
 - [pyaes](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/pyaes)
 - [Image Processing](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/image-processing)
 - [Video Processing](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/video-processing)
 - [Feature Generation](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/feature-generation)
 - [Model Training](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/model-training)
 - Model Serving
    - [Video Face Detection - Cascade Classifier](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/video-face-detection)
    - [Classification Image - CNN](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/classification-image)
    - [Generating Names- RNN](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/generating-names-rnn)
    - [Prediction Reviews - LR](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/ml_lr_prediction)
 
### 2. Disk
 - [dd](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/dd)
 - [gzip-compression](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/gzip-compression)

### 3. Network
 - [iPerf3](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/iperf3)
 - [Cloud storage service download-upload](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/cloud-storage)
 - [JSON serialization deserialization](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/json)