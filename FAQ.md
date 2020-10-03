Add things that you ran into and solved here! Anyone with a GitHub account can contribute!

If you have questions about Locust that are not answered here, please check [StackOverflow](https://stackoverflow.com/questions/tagged/locust), or post your question there. This wiki is not for asking questions but for answering them :)

How do I...

### Sort out installation issues

> See [[Installation]]

### Increase my request rate/RPS

> 1. Increase the number of users. In order to fully utilize your target system you may need a lot of simultaneous users.
> 2. If response times are unexpectedly high and/or increasing as the number of users go up, then you have probably saturated the system you are testing and need to dig into why. This is not really a Locust problem, but here are some things you may want to check:
> * resource utilization (e.g. CPU, memory)
> * configuration (e.g. max threads for your web server)
> * back end response times (e.g. DB)
> 3. If Locust is complaining about high CPU usage on its side
> * Run Locust [distributed](https://docs.locust.io/en/stable/running-locust-distributed.html) to utilize multiple cores & multiple machines
> * Try switching to [FastHttpUser](https://docs.locust.io/en/stable/increase-performance.html#increase-performance) to reduce CPU usage
> 4. If you are using a custom client (not HttpUser or FastHttpUser), make sure any client library you are using is gevent-friendly, otherwise it will block the entire Python process (essentially limiting you to one user per worker)
> 5. Check resource usage on the machine running locust (not just CPU, but also things like network etc)

### Clear cookies, to make the next task iteration seem like a new user to my system under test

> Call `self.client.cookies.clear()` at the end of your task.

### Create a Locust file based on a recorded browser session

> Try using [Transformer](https://transformer.readthedocs.io/)

[Check the list of issues (a lot of questions/misunderstandings are filed as issues)](https://github.com/locustio/locust/issues?q=is%3Aissue%20)