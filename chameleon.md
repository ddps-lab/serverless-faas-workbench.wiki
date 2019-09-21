## Chameleon

The Chameleon workbench renders a template using the Chameleon module in Python PIP library to create an HTML table of N rows and M columns that are provided as input arguments.

**Library** : chamelon, time, json

[aws-build-deployment-package](https://github.com/kmu-bigdata/serverless-faas-workbench/wiki/aws-build-deployment-package) -> chamelon

<img src='https://user-images.githubusercontent.com/10591350/65368433-ec984100-dc7b-11e9-841e-4be6f1f95a58.png' width=300px>


**Input**(test-event) example:
```json
{
    "num_of_rows": [NUMBER OF ROWS IN TABLE],
    "num_of_cols": [NUMBER OF COLUMNS IN TABLE]
}
```
**Output** : latency and HTML table