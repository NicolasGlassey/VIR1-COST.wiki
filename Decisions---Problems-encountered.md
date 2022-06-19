### Reports

For the reports we firstly tried to use the [CUR methods](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/clients/client-cost-and-usage-report-service/index.html)

But after encoutering an issue where the script couldn't get the bucket rights so we decided to use the [CE CUR methods](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/clients/client-cost-explorer/index.html)

Unfortunately, I found another problem with permission using the CE CUR method

![](https://media.discordapp.net/attachments/196215613473947648/988015110482190376/unknown.png?width=720&height=42)

An untested version is available on "report_create" feature branch

### Alerts
⚠️ Before running the alerts tests you must change the lines 38 and 39 with an existing budget and alert