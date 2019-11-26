On this lab, we want to focus on how we are processing the telemetry data being published by the water tanks to AWS IoT Core. 

> **Note**: For documentation purpose, we will assume we are monitoring **Tank1**. If you are using another tank, please replace any occurances of **Tank1** by your tank name. 

## Architecure
The picture bellow, illustrates how we are processing each tank telemetry data as they are pushed to AWS IoT Core.
![](./imgs/lab3/fig1.png)

> **Note:** We are highlighting the MQTT topics that we will be inspecting on this lab.

When each tank publishes its telemetry data, we process it in the following order:

<details>
    <summary>tanks/+/telemetry</summary>

As you saw on [Lab 1](./Connecting-to-AWS-IoT-Core), each tank sends 2 datapoints every 2 seconds to the **tanks/+/telemetry** MQTT topic.

On AWS IoT Core, we have 2 AWS IoT rules:
1. The first one, forwards that telemetry data to the **PutMetricData** AWS Lambda function that will publish all the datapoints as an Amazon CloudWatch custom metric. You can see the last 15 minutes of that metric on the web application.
2. The second one, forwards that telemetry data to the **RepublishTankTelemetry** AWS Lambda function that gets the **last** data point on that set and republishes it to the **tanks/+/checkThresholds**  MQTT topic.
</details>

<details>
    <summary>tanks/+/checkThresholds</summary>

This MQTT topic has an AWS IoT rule that sends that information to AWS IoT Events. On the next lab, we will setup AWS IoT Evets to keep track of the tank state.
</details>

<details>
    <summary>tanks/+/tankLevelEvent</summary>

On the next lab, we will also setup AWS IoT Events to detect the tank status and publish it to this MQTT topic.
</details>

## Step 1) Inspecting Message Payloads on MQTT Topics
Lets inspect the message payload on the **tanks/+/telemetry** and **tanks/+/checkThresholds** MQTT topics (we will check **tanks/+/checkThresholds** on the next lab).

You can check the message payloads by using the AWS IoT Core Console. To do that, please follow these steps:

1. Open a new tab in your browser and go to the [Test section on the AWS IoT Core console](https://us-east-1.console.aws.amazon.com/iot/home?region=us-east-1#/test).
2. On **Subscription topic** field, type **tanks/Tank1/+** and click **Subscribe to topic**.
3. Assuming your tank is connected, it should take up to 2 seconds before you can see the telemetry payload on **tanks/Tank1/telemetry**. A few seconds after that, you should also see a message published on **tanks/Tank1/checkThresholds**. You can notice by the message timestamps that a message arrives first on **tanks/Tank1/telemetry** and then it is republished to **tanks/Tank1/checkThresholds**.

![](./imgs/lab3/fig2.gif)

Bellow you can see a sample payload that you will see on those MQTT topics:

<details>
    <summary>tanks/Tank1/telemetry</summary>

```json
{
  "telemetry": [
    {
      "recorded_at": 1568745308851,
      "tankLevel": 50
    },
    {
      "recorded_at": 1568745309856,
      "tankLevel": 50
    }
  ]
}
```
</details>

<details>
    <summary>tanks/Tank1/checkThresholds</summary>

```json
{
  "tankId": "Tank1",
  "sensorData": {
    "tankLevel": 50,
    "recorded_at": 1568745309856
  }
}
```
>Note: The recorded_at and tankLevel fields match exactly the ones on the last datapoint that arrives at **tanks/Tank1/telemetry**.
</details>

## Next
Let's go to [Lab 3 - Setting up AWS IoT Events](./Lab3:-Setting-up-AWS-IoT-Events), to learn how we can use AWS IoT Events to keep track of our tank state.