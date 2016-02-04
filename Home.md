![Ubiquitous Logo](https://github.com/pssrikanth/ubiquitous/blob/images/hystrix-logo-tagline-640.png)
---
#What is Hystrix
In a distributed environment, inevitably some of the many service dependencies will fail. Hystrix is a library that helps you control the interactions between these distributed services by adding latency tolerance and fault tolerance logic. Hystrix does this by isolating points of access between the services, stopping cascading failures across them, and providing fallback options, all of which improve your system’s overall resiliency.

###History of Hystrix
Hystrix evolved out of resilience engineering work that the Netflix API team began in 2011. In 2012, Hystrix continued to evolve and mature, and many teams within Netflix adopted it. Today tens of billions of thread-isolated, and hundreds of billions of semaphore-isolated calls are executed via Hystrix every day at Netflix. This has resulted in a dramatic improvement in uptime and resilience.

The following links provide more context around Hystrix and the challenges that it attempts to address:
* “Making Netflix API More Resilient”
* “Fault Tolerance in a High Volume, Distributed System”
* “Performance and Fault Tolerance for the Netflix API”
* “Application Resilience in a Service-oriented Architecture”
* “Application Resilience Engineering & Operations at Netflix”
* [[What Problem does Hysterix Solve?]]

##What is Hysterix for?
Hystrix is designed to do the following:

Give protection from and control over latency and failure from dependencies accessed (typically over the network) via third-party client libraries.
* Stop cascading failures in a complex distributed system.
* Fail fast and rapidly recover.
* Fallback and gracefully degrade when possible.
* Enable near real-time monitoring, alerting, and operational control.

##What problem does Hysterix solve?
Applications in complex distributed architectures have dozens of dependencies, each of which will inevitably fail at some point. If the host application is not isolated from these external failures, it risks being taken down with them.

For example, for an application that depends on 30 services where each service has 99.99% uptime, here is what you can expect:
    99.9930 = 99.7% uptime
    0.3% of 1 billion requests = 3,000,000 failures
    2+ hours downtime/month even if all dependencies have excellent uptime.
Reality is generally worse.

Even when all dependencies perform well the aggregate impact of even 0.01% downtime on each of dozens of services equates to potentially hours a month of downtime **if you do not engineer the whole system for resilience**.

***
When everything is healthy the request flow can look like this:

* **plus 1
* **plus 2
* **plus 3**

And then
- minus 1
- minus 2
- minus 3

