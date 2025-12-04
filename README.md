# js-counter-agent

A hand-written JavaScript Golem Agent with explanations.

To try it out, start the Golem server and then deploy the agent:

```
golem app deploy
```

And play with it using the Golem REPL:

```
golem repl
```

```
let c1 = counter-agent("test1")
let c2 = counter-agent("test2")

c1.increment-and-get()
c1.increment-and-get()
c2.increment-and-get()
```
