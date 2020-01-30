To create a Chaos URL for your API, you need to create a host mapping. This allows requests to one URL to be forwarded to another. 
```
POST http://chaos-domain.com/chaos/hostmapping HTTP/1.1
Host: chaosapi.tech
Content-Length: 143
Content-Type: Application/json

{
    "chaosSubDomainName": "the-sub-domain",
    "forwardHostName": "host-to-forward-to.trafficmanager.net",
    "scheme": "https"
}
```

chaosSubDomainName - This forms your chaos host. Give it a well defined name, how you want to refer to the chaos URL from your application

forwardHostName - Requests matching your chaos host will be forwarded to this host

scheme - HTTP or HTTPS (optional)
port - optional

If you don't specify scheme or port, the scheme of the request you make to the chaos endpoint is used on the proxied request, and the default port for the protocol will be used.

The response of this request will give you a 201 that contains an **ApiKey **which you need for further operations

Important : Take note of the ApiKey so you can perform configuration updates


















