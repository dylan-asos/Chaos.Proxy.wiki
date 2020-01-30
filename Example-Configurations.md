A few examples of the types of configurations you could create

### Slow API
Every 60 seconds, add delay between 1 and 5 seconds to all API calls.

```json
{
    "apiKey": "the-guid-from-the-hostmapping-operation",
    "chaosInterval": "60",
    "enabled": "true",
    "chaosSettings": [{
        "name": "Slow",
        "maxResponseDelayTime": "5000",
        "minResponseDelayTime": "1000",
        "percentageOfChaos": "100",
        "percentageOfSlowResponses": "100"
    }]
}
```

### Failing API
75% of all traffic to the API will fail with 500 or 503 errors

```json
{
    "apiKey": "the-guid-from-the-hostmapping-operation",
    "enabled": "true",
    "chaosSettings": [{
        "name": "Failing",
        "percentageOfChaos": "100",
        "httpResponses": [
            {"statusCode": "500"},
            {"statusCode": "503"}
        ]
    }]
}
```

### Erratic API
Every 10 seconds, a 50% chance of 50x response occurring and if so, a 50% chance of that response being delayed between 1 and 5 seconds.

```json
{
    "apiKey": "the-guid-from-the-hostmapping-operation",
    "enabled": "true",
    "chaosInterval": "10",
    "chaosSettings": [{
        "name": "Failing",
        "percentageOfChaos": "50",
        "percentageOfSlowResponses": "100",
        "maxResponseDelayTime": "5000",
        "minResponseDelayTime": "1000",
        "httpResponses": [
            {"statusCode": "500"},
            {"statusCode": "503"}
        ]
    }]
}
```

### Changing configurations
Every 30 seconds, rotate between a configuration that responds slowly and a configuration that returns server errors. Additionally, this will go in and out of chaos mode every 10 seconds. 

You'd really be unhappy with the engineers who created this API.

```
{
    "apiKey": "the-guid-from-the-hostmapping-operation",
    "chaosInterval": "10",
    "configurationRotationInterval": "30",
    "enabled": "true",
    "chaosSettings": [{
        "name": "RandomErrors",
        "maxResponseDelayTime": "800",
        "minResponseDelayTime": "100",
        "percentageOfChaos": "75",
        "percentageOfSlowResponses": "0",
        "httpResponses": [
            {"statusCode": "401"}, 
            {"statusCode": "404"},
            {"statusCode": "502"},
            {"statusCode": "500"},
            {"statusCode": "503"}
        ]}, {
        "name": "Slow",
        "maxResponseDelayTime": "3000",
        "minResponseDelayTime": "1500",
        "percentageOfChaos": "100",
        "percentageOfSlowResponses": "100", 
        "ignoreUrls": [{"pattern": "addresses"}, {"pattern": "account"}  ]
    }]
}
```



