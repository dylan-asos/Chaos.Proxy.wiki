## View

You can view the current settings defined for your API

```
GET http://chaosapi.tech/chaos/configuration/{guid-api-key} HTTP/1.1
```

## Delete

You can delete all data associated with the chaos engine. This will remove the host mapping, and any configurations.
```
DELETE http://chaosapi.tech/chaos/hostmapping/{guid-api-key} HTTP/1.1
```