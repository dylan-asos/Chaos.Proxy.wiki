## No config but dynamic

No configurations initially defined, but an endpoint exposed that will allow you to add them dynamically. Until you have added a configuration, a delegating handler is not registered and no code is executed.

Use the [configuration endpoint](https://github.com/dylan-asos/Chaos.WebApi/wiki/Endpoints-and-Dynamic-Updates) to apply a configuration and register a handler.

```xml
<remoteSettings allowDynamicConfigurationUpdate="true"/>
```


### Slow API
Every 60 seconds, add delay between 1 and 5 seconds to all API calls.

```xml
      <globalSettings chaosIntervalSeconds="60" enabled="true"/>
      <chaosConfiguration
        name="SlowAPI"
        maxResponseDelayTime="5000"
        minResponseDelayTime="1000"
        percentageOfChaos="100"
        percentageOfSlowResponses="100">
      </chaosConfiguration>
```

### Failing API
75% of all traffic to the API will fail with 500 or 503 errors

```xml
      <chaosConfiguration
        name="FailingAPI"
        percentageOfChaos="75">
        <httpResponses>
          <httpResponse statusCode="503"/>
          <httpResponse statusCode="500"/>
        </httpResponses>
      </chaosConfiguration>
```

### Erratic API
Every 10 seconds, a 50% chance of 50x response occurring and if so, a 50% chance of that response being delayed between 1 and 5 seconds.

```xml
  <chaosConfigurationSection>
    <globalSettings chaosIntervalSeconds="10" enabled="true"/>
    <chaosConfigurations>
      <chaosConfiguration
        name="Erratic"
        maxResponseDelayTime="5000"
        minResponseDelayTime="1000"
        percentageOfChaos="50"
        percentageOfSlowResponses="50">
        <httpResponses>
          <httpResponse statusCode="502"/>
          <httpResponse statusCode="500"/>
        </httpResponses>
      </chaosConfiguration>
    </chaosConfigurations>
  </chaosConfigurationSection>  
```

### Canned responses
50% of calls to the API will receive a 200 with some predefined JSON

```xml
      <chaosConfiguration
        name="Canned"
        percentageOfChaos="50"
        responsePayloadMediaType="application/json">
        <httpResponses>
          <httpResponse statusCode="200">
            <payloads>
              <responsePayload content="{&quot;errorCode&quot;: &quot;500000&quot;, &quot;errorMessage&quot;: &quot;500000&quot;, &quot;errorDetails&quot;: &quot;500000&quot;}" code="500000" />
              <responsePayload content="{&quot;errorCode&quot;: &quot;500001&quot;, &quot;errorMessage&quot;: &quot;500001&quot;, &quot;errorDetails&quot;: &quot;500001&quot;}" code="500001" />
            </payloads>
          </httpResponse>
        </httpResponses>
      </chaosConfiguration>
```


### Changing configurations
Every 30 seconds, rotate between a configuration that responds slowly and a configuration that returns server errors. Additionally, this will go in and out of chaos mode every 10 seconds. 

```xml
    <chaosConfigurationSection>
    <globalSettings chaosIntervalSeconds="10" rotationIntervalSeconds="30" enabled="true"/>
    <chaosConfigurations>
      <chaosConfiguration
        name="SlowApi"
        maxResponseDelayTime="5000"
        minResponseDelayTime="1000"
        percentageOfChaos="100"
        percentageOfSlowResponses="100">
      </chaosConfiguration>
      <chaosConfiguration
        name="FailingApi"
        percentageOfChaos="90">
        <httpResponses>
          <httpResponse statusCode="502"/>
          <httpResponse statusCode="500"/>
        </httpResponses>
      </chaosConfiguration>
    </chaosConfigurations>
  </chaosConfigurationSection>
```