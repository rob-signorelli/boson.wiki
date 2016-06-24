Just so you can test drive Boson to see how easy things are to use, you can execute the sample programs from the boson-examples module/jar. You can browse the [sample programs here](https://github.com/rob-signorelli/boson/tree/master/boson-examples/src/main/java/boson/examples).

Services in the Same VM
===============
The first example utilizes Boson's service bus routing to let you discover services running in the same VM (technically class loader) as your application/client code. In reality the only time you'd probably do this is to run your unit tests, but once you see the other transports (HTTP and RabbitMQ) you'll appreciate how little the code changes from this very basic example:

* [HelloLocal.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/helloworld/local/HelloLocal.java)

```
$ java -cp boson-examples.jar boson.examples.helloworld.local.HelloLocal
```

Client Communicates w/ Service Over HTTP
===============
The next example requires you to fire up 2 separate processes. In one process you'll run an implementation of the ```HelloService``` which will run its own little HTTP server to accept incoming service requests. This process will appear to sit idle while waiting for work to do. The second process will actually consume the remote service by using HTTP posts to request service invocations from the other process. In a production setting these would likely run on separate servers, so all you'd have to do is change the value you pass to the config's URI property.

* [HelloHttp.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/helloworld/http/HelloHttp.java)
* [HelloHttpServices.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/helloworld/http/HelloHttpServices.java)

```
### Run these in 2 separate terminals
$ java -cp boson-examples.jar boson.examples.helloworld.http.HelloHttpServices
$ java -cp boson-examples.jar boson.examples.helloworld.http.HelloHttp
```

Client Communicates w/ Service Over RabbitMQ Message Queues
===============
This example will look eerily similar to the previous HTTP example. In fact the only 2 differences in the code are that we use a ```RabbitMQTransportBindings``` instance instead of the HTTP-based one and the URI use using a different protocol/port (it's just the default RabbitMQ port). Firing up the test program is exactly the same as before in that we start the backend services first and then fire up the test client. 

* [HelloRabbitMQ.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/helloworld/rabbitmq/HelloRabbitMQ.java)
* [HelloRabbitMQServices.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/helloworld/rabbitmq/HelloRabbitMQServices.java)

```
### Run these in 2 separate terminals
$ java -cp boson-examples.jar boson.examples.helloworld.rabbitmq.HelloRabbitMQServices
$ java -cp boson-examples.jar boson.examples.helloworld.rabbitmq.HelloRabbitMQ
```

If you want to see something cool about using the messaging queues. Try firing up the client process first and then the services few seconds afterwards. It still works!

Multiple Services - Some Over HTTP and Some Over RabbitMQ
===============
The point of this example is twofold. First, it shows you how to register multiple services for you to consume in your application with multiple remote servers implementing different ones. Second, it shows that different services can actually be handled with different transports. In this case two services are handled using HTTP and a third is handled using RabbitMQ. Admittedly you're not likely to use separate transports in production code, but should you have a compelling reason for it, you're more than welcome to.

Starting up all of the bits works the same as the last two examples except that now we have multiple backend services running a different subset of the available services.

* [MixedClient.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/mixed/MixedClient.java)
* [MixedServicesA.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/mixed/MixedServicesA.java)
* [MixedServicesB.java](https://github.com/rob-signorelli/boson/blob/master/boson-examples/src/main/java/boson/examples/mixed/MixedServicesB.java)

```
### Run these in 3 separate terminals
$ java -cp boson-examples.jar boson.examples.mixed.MixedServicesA
$ java -cp boson-examples.jar boson.examples.mixed.MixedServicesB
$ java -cp boson-examples.jar boson.examples.mixed.MixedClient
```