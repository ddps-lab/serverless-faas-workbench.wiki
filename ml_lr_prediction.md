## Prediction Reviews - LR
**Library** : (boto3 / azure.functions, azure.storage.file / google.cloud.storage), sklearn, pandas, time, os, re

 - aws : build your deployment package

[aws-build-deployment-package](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/aws-build-deployment-package) -> pandas, sklearn

 - google : requirements.txt 
```
google-cloud-storage
gcsfs
scikit-learn
pandas
numpy
```

 - azure : requirements.txt
```
az==0.1.0.dev1
azure-functions==1.0.0b3
azure-functions-worker==1.0.0b3
grpcio==1.14.2
grpcio-tools==1.14.2
protobuf==3.6.1
six==1.12.0
azure_storage_blob==1.0.0
azure-storage-file==1.0.0
cryptography==2.0
numpy
pandas
scikit-learn
```
**Workload Input**: Text

**Workload Output**: json

**Lambda payload**(test-event) example:

x : text (example : 'The food and service was nice! The lobster and cheese was to die for and our steaks were cooked perfectly.'  

model_object_key : 
```json
{
    "input_bucket": [INPUT_BUCKET_NAME],
    "object_key": [],
    "output_bucket": [OUTPUT_BUCKET_NAME],
    "model_bucket": [MODEL_BUCKET_NAME],
    "model_object_key": [MODEL_OBJECT_KEY]
}
```
or Storage service trigger example(AWS S3):
```python
for record in event['Records']:
   input_bucket = record['s3']['bucket']['name']
   object_key = record['s3']['object']['key']
```
**Lambda Output** : latency