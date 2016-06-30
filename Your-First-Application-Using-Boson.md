If you're like most developers you'll skip over the rest of the documentation and jump straight here screaming "show me the code, already!" Well, here you go. Let's pretend we're creating an API that handles the mechanics of ordering pizzas online from a restaurant's mobile app. The mobile app communicates w/ the server using your beautiful REST API and all of the backend code will be handled by Boson. 

DISCLAIMER: Any pizza restaurant that oversimplifies things this much is doomed to fail, so I'm intentionally keeping things brain-dead stupid so you get a better idea of how to properly modularize your code and let Boson help you scale it.

## Creating Your Services

When using Boson to build distributed services, it helps to first think about how you'd write the code as if everything was going to run on one server/process. If you follow some basic best-practices about writing modularized and testable code, letting Boson distribute your code across multiple servers is rather trivial. To conceptualize the system we're building, here are the basic components we need to build:

* An ```OrderService``` that lets the user place and cancel orders
* A ```MenuService``` that lists available menu items
* Something to listen for incoming API calls (our REST API)

Let's write the code for both of our services first - forgive the hand-waving that we use to interact w/ a database. That's beyond the scope of Boson, so use your imagination to figure out how the persistence layer is handled. Take special notice of the fact that both services contain an interface (service contract) and an actual implementation. Also notice that we want to be able to embrace asynchronous services so every service method returns a completable future rather than the raw value, allowing us to block/not-block whenever we choose. Because we want to further press the async nature of Boson services, all of the made-up database operations return CompletableFutures so we can simply build chains of futures to process everything.

First let's just create some models that can be passed around from service to service. 

```java
public class MenuItem implements Serializable {
    private String id;
    private String name;
    private MenuCategory category;   // enum: PIZZA, ENTREE, SIDE
    private BigDecimal price;

    // getters and setters for each
}

public class Order implements Serializable {
    private String id;
    private String name;
    private Address deliveryAddress;
    private Set<MenuItem> menuItems;
    private OrderStatus status;       // enum: PENDING, COOKING, DELIVERING, DELIVERED

    // getters and setters for each
}
```

Now that we have the data that our application generates, we need to implement our two services. Here's the OrderService:

```java
public interface OrderService {
    /** Adds an order to the system to be cooked and delivered. */
    CompletableFuture<String> place(Order orderDetails);

    /** Cancels the order if it's status is still PENDING */
    CompletableFuture<Void> cancel(String orderId);
}

public class PizzaRestaurantOrderService implements OrderService {
    @Override
    public CompletableFuture<String> place(Order orderDetails) {
        return Datastore.save(orderDetails)
            .thenApply(savedOrder -> savedOrder.getId());
    }

    @Override
    public CompletableFuture<Void> cancel(String orderId) {
        return Datastore.get(Order.class, orderId).thenCompose(order -> {
            if (order != null && order.getStatus() == OrderStatus.PENDING) {
                return DataStore.delete(order);
            }
            CompletableFuture<T> error = new CompletableFuture<>();
            error.completeExceptionally(new OrderInProgressException());
            return error;
        });
    }
}
```

And now for the menu service which just gives lists of different types of menu items:

```java
public interface MenuService {
    /** Lists all of the items in the given category. */
    CompletableFuture<List<MenuItem>> items(MenuCategory category);
}

public class PizzaRestaurantMenuService {
    @Override
    public CompletableFuture<List<MenuItem>> items(MenuCategory category) {
        return Datastore.query(MenuItem.class)
            .whereEquals("category", category)
            .execute();
    }
}
```

By this point you shouldn't notice anything fishy. We just created 2 basic Java classes/interfaces to handle the work we need done. There's absolutely no service communication code - just the raw business logic of the application. 

## Running The Entire API in a Single VM

The only thing left to have a working version of our API is the code to fire up a web server and listen for specific URLs. We'll write it using [Spark Framework](http://sparkjava.com/). Much like Boson, it makes setting up a REST API trivial, so even if you aren't familiar with it, you should still be able to read/understand the code pretty easily.

```java
public class PizzaRestaurantApi {
    public static void main(String[] args) {
        OrderService orderService = new PizzaRestaurantOrderService();
        MenuService menuService = new PizzaRestaurantMenuService();

        Spark.post("/order", (req, res) -> {
            Order order = ModelBinder(Order.class, req);
            return Futures.await(orderService.place(order));
        });

        Spark.delete("/order/:id", (req, res) -> {
            return Futures.await(orderService.cancel(req.params(":id"))
                .thenApply(v -> "Order successfully canceled!")
                .exceptionally(e -> {
                    res.status(400);
                    return "Order already in progress. Can't cancel";
                });
        });

        Spark.get("/menu/:category", (req, res) -> {
            MenuCategory category = MenuCategory.valueOf(req.params(":category"));
            return Futures.await(menuService.items(category)
                .thenApply(items -> Json.toJsonString(items));
        });
    }
}
```

To run the program:

```
$ java PizzaRestaurantApi
```

Again, nothing here should shock you. You already had some services so we just wrote some code that called methods on them and did something useful with the results - in this case feed a REST API.

## Using Boson to Run Services Remotely

What have we built so far? We've built a super simple REST API for a pizza restaurant that runs on one server. We could easily deploy this code and run it. For a mom-and-pop shop that would probably work, but let's say that Pizza Hut wants to use your technology to to power their online ordering site. Your wimpy little server probably can't handle the load, so we need to scale by distributing the work across multiple physical servers.

Time for Boson. 

To do this we won't change a single line in either of our services; the interface or the implementing classes. We only need a few lines in the launcher code to make this happen. Here is the updated ```PizzaRestaurantApi``` class that uses Boson to locate remote services rather than using local instances. 

```java
public class PizzaRestaurantApi {
    public static void main(String[] args) {
        Services services = new Services();
        OrderService orderService = Futures.await(services.consume(
            OrderService.class,
            new HttpTransportBindings<>(),
            new ServiceBusConfig().uri("http://10.0.0.100:5001")));

        MenuService menuService = Futures.await(services.consume(
            MenuService.class,
            new HttpTransportBindings<>(),
            new ServiceBusConfig().uri("http://10.0.0.101:5002")));

        // THE EXACT SAME API HANDLING CODE AS BEFORE!!!
    }
}
```

To run the program from the command line:

```
$ java -cp boson-core.jar:boson-http.jar PizzaRestaurantApi
```

Notice that all we did was replace the usage of ```new``` with a call to ```services.consume()``` to retrieve an instance that can do the remote communication. It doesn't get much easier than that.

> What are those IP addresses/ports in the call to ```uri()```? We'll get more details when we discuss the HTTP transport specifically, but it could be one of two things. It could be the IP/port of a specific server running the ```OrderService```, but that limits us to only ever connecting to one other instance, limiting our scalability. More than likely ```10.0.0.1000``` is some load balancer that is distributing work to a pool of servers running ```OrderService``` instances. The same goes for the "101" IP address and the ```MenuService```. this allows you to simply turn on more servers in the load balancer's pool to continue scaling.

The only thing that's left is to create a little startup/main class to run our services. You've got a couple of different options. You could create a "launcher" application for each service or (as we'll do here) a single launcher that can run any number of services so you can mix and match to run multiple small, mostly-idle services on a single server. It's up to you.

```java
public class ServiceLauncher {
    public static void main(String[] args) {
        Services services = new Services();

        if (shouldRun("order", args)) {
            services.implement(
                OrderService.class,
                new PizzaRestaurantOrderService(),
                new HttpTransportBindings<>(),
                new ServiceBusConfig().uri("http://localhost:5001"));
        }

        if (shouldRun("menu", args)) {
            services.implement(
                MenuService.class,
                new PizzaRestaurantMenuService(),
                new HttpTransportBindings<>(),
                new ServiceBusConfig().uri("http://localhost:5001"));
        }

        System.console().readLine();
        Futures.await(services.disconnectAll());
    }

    private static boolean shouldRun(String serviceKey, String[] args) {
        // No args means run everything. Otherwise you need to specify that service by name.
        return args.length == 0 || ArrayUtils.contains(args, serviceKey);
    }
}
```

With this launcher you can run any combination of service implementations that you choose:

```
# Run just the order service
$ java -cp boson-core.jar:boson-http.jar:jetty-server.jar ServiceLauncher order

# Run just the menu service
$ java -cp boson-core.jar:boson-http.jar:jetty-server.jar ServiceLauncher menu

# Run both services in the same VM (either of these works)
$ java -cp boson-core.jar:boson-http.jar:jetty-server.jar ServiceLauncher
$ java -cp boson-core.jar:boson-http.jar:jetty-server.jar ServiceLauncher order menu
```

You're still creating a new ```XXXService``` like before but now you're just feeding it to an instance of ```Services``` with the transport to use. That's it. You didn't have to modify any of your business/service classes to convert your local, single-VM application in to a lean, mean, and scalable distributed application with a little help from your pal, Boson.