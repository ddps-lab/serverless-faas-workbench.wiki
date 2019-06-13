## Feature Generation
**Library** : boto3, pandas, sklearn

[aws-build-deployment-package](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/aws-build-deployment-package) -> pandas, sklearn

In a machine learning job, raw input data generally needs pre-processing to prepare the input as features for training. In the featurization workload, we use Amazon Fine Food Review3 text dataset assuming that each review is transformed into a TF-IDF vector.
To run the workload on a FaaS environment with different RAM configuration in parallel, we partition the input dataset into various sizes. Also, to calculate a global TF-IDF vector from partitioned input datasets, multiple invocations of the function are necessary for parallel processing and aggregation.

### Lambda
Orchestrator ([code](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/aws/cpu-memory/feature_generation/orchestrator/lambda_function.py)) Multiple invocations of the function are necessary for parallel processing

Feature Extractor ([code](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/aws/cpu-memory/feature_generation/feature_extractor/lambda_function.py)) Data Preprocessing - Extract Word from sentence.

Feature Reducer ([code](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/aws/cpu-memory/feature_generation/feature_reducer/lambda_function.py)) Generate global Tf-IDF vector.

Get-job-status ([code](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/aws/cpu-memory/feature_generation/get_job_status/lambda_function.py)) Check for number of s3 object in bucket.

### Step Functions
step function state machine code
```json
{
  "StartAt": "OrcheStrator",
  "States": {
    "OrcheStrator": {
      "Type": "Task",
      "Resource": [ORCHESTRATOR-FUNCTION-ARN],
      "ResultPath": "$.num_of_file",
      "Next": "Wait X Seconds"
    },
    "Wait X Seconds": {
      "Type": "Wait",
      "Seconds": 12,
      "Next": "Get Job Status"
    },
    "Get Job Status": {
      "Type": "Task",
      "Resource": [GET-JOB-STATUS-FUNTION-ARN],
      "Next": "Job Complete?",
      "InputPath": "$.num_of_file",
      "ResultPath": "$"
    },
    "Job Complete?": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.status",
          "StringEquals": "FAILED",
          "Next": "Wait X Seconds"
        },
        {
           "Variable": "$.status",
           "StringEquals": "SUCCEEDED",
           "Next": "Feature Reducer"
        }
      ],
      "Default": "Wait X Seconds"
    },
    "Feature Reducer": {
      "Type": "Task",
      "Resource": [FEATURE-REDUCER-FUNCTION-ARN],
      "End": true
    }
  }
}
```

![image](https://user-images.githubusercontent.com/10591350/59397465-aa7f7980-8dc7-11e9-9155-7ab3f3d44379.png)

**Workload Input** : Text

**Workload Output** : Text

**Lambda payload**(test-event) example:

Datset-bucket is stored amazon-fine-food-reviews dataset which is needed one more partition file [reviews10mb.csv](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/dataset/amzn_fine_food_reviews/reviews10mb.csv), [reviews20mb.csv](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/dataset/amzn_fine_food_reviews/reviews20mb.csv), [reviews50mb.csv](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/dataset/amzn_fine_food_reviews/reviews50mb.csv), [reviews100mb.csv](https://github.com/kmu-bigdata/serverless-faas-workbench/blob/master/dataset/amzn_fine_food_reviews/reviews100mb.csv) or https://snap.stanford.edu/data/web-FineFoods.html

```json
{
    "bucket": "[DATASET-BUCKET]"
}
```

### Result
![image](https://user-images.githubusercontent.com/10591350/59405051-0fe16380-8de4-11e9-96bc-f6469d152d96.png)