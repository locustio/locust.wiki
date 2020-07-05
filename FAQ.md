Add things that you ran into and solved here! Anyone with a GitHub account can contribute!

If you have questions about Locust that are not answered here, please check [StackOverflow](https://stackoverflow.com/questions/tagged/locust), or post your question there. This wiki is not for asking questions but for answering them :)

How do I...

Q. ... clear cookies, to make the next task iteration seem like a new user to my system under test?

A. Call `self.client.cookies.clear()` at the end of your task.

Q. ... quickly create a Locust file based on a recorded browser session?

A. Try using [Transformer](https://transformer.readthedocs.io/)

[Check the list of issues (a lot of questions/misunderstandings are filed as issues)](https://github.com/locustio/locust/issues?q=is%3Aissue%20)