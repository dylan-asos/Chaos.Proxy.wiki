Once you have an API key, you can add configurations that will be used to generate chaos when processing your requests

```
POST http://chaosapi.tech/chaos/configuration HTTP/1.1
Host: chaosapi.tech
Content-Length: 790
Content-Type: Application/json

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

### Enabled

Whether or not the configuration should be applied to the request - Global flag for on or off.

False, all requests will just be forwarded on to the target service unaltered. True, requests will be intercepted by the chaos engine, and the configuration settings applied.

### ChaosIntervalSeconds

A value greater than zero will add an interval in seconds that the handler flips between serving chaos responses or bypassing the handler.

If zero, then chaos mode is always on.

### RotationIntervalSeconds

A value greater than zero will add an interval, in seconds, that the handler rotates the configuration it is using to calculate responses. If zero, or only 1 configuration is defined, then the first defined configuration will be used.

### Chaos Configuration Settings
You can define 1 or more chaos settings. In the example above, there are 2 chaos configurations defined, 1 named 'Slow' and one named 'RandomErrors'. Defining more than one chaos configuration lets you use the interval logic so that requests will behave differently at different points in time.

### PercentageOfChaos

If greater than 0, then this is the chance of the handler intercepting the pipeline and returning one of the predefined responses, if any. A value between 0 and 100 - 0 is always off, 100 is always on.

### PercentageOfSlowResponses

If greater than 0, then indicates the chance of a slow response occurring if the PercentageOfChaos has also been indicated. A value between 0 and 100 - 0 is no slow responses, 100 is all slow responses.

The slow response time will be a random amount of delay between MinResponseDelayTime and MaxReponseDelayTime.

### MinResponseDelayTime

the minimum amount of time to delay for, in milliseconds.

### MaxReponseDelayTime

the maximum amount of time to delay for, in milliseconds.

### ResponsePayloadMediaType

if you have defined responsePayloads, this defines the Media type response header.

### Responses

A collection of httpResponse configuration items that define a possible http status code to return as a response.

### Payloads

A response may just return a status code with an empty body, or it can contain a payload of data such as JSON content you might expect in certain error conditions.

You can define a collection of payloads for a status code, and one will be randomly chosen as the response body content.

### IgnoreUrls

One or more strings that indicate that request URLS should be ignored and the chaos engine bypassed. This is a wildcard match, so if any part of the request url matches the pattern it will be ignored. e.g.

"ignoreUrls": [{"pattern": "addresses"} - would match all of

http://some-api.com/customer/profile/data/addresses
http://some-api.com/customer/profile/data/addresses/information
http://some-api.com/addresses/profile/data/

"ignoreUrls": {"pattern": "customer/profile/account"} ] - would ONLY match

http://some-api.com/customer/profile/account


