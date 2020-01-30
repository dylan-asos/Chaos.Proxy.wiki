Welcome to the Chaos.Proxy wiki!

# What's it for?

When things start going seriously wrong in an application, cascading failures can occur, particularly where you have a number of dependent micro-services. The chaos proxy allows you to simulate these error conditions and integration test failing scenarios, ensuring fault handling strategies are working correctly.

For example, where an API takes a dependency on multiple services performing composition from various sources, this enables you to see what happens when just a particular dependency starts to go wrong.

E.g. Your API has dependencies on A, M and I. You need to test a scenario where dependency I is behaving badly. (Image shamelessly stolen from Netflix)

![failing-dependency](https://i.ibb.co/LzQwx4h/soa-isolation-focused.png)

You want to test what happens when it starts serving up 500 errors
You need to test slow responses and their impact on your composition logic

In this scenario, you would obtain a **chaos URL** for dependency I, update your service so that it uses this URL instead of origin and you're ready to test.

The proxy can…

* Randomly return http status codes from a list of defined items
* Add delay to responses
* Return predefined body payload for certain status codes.
* Alternately serve up successful and chaos responses
* Rotate between multiple configurations, applying different failing behaviour at different points in time
* Ignore particular URL patterns, allowing you to fail on only certain resources.

## What happens? 

Once you have registered a chaos URL and created a configuration, depending on your settings there are a number of possible outcomes. 

However, the logic for determining a response is generally

![chaos-flow](https://nugetimages.blob.core.windows.net/chaosapi/chaos-flow.png)