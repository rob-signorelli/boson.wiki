Regardless of the transport you use at some point Boson will find itself with either a ```ServiceRequest``` instance or a ```ServiceResponse``` instance that needs to get sent to the opposite side of the service bus. That happens by serializing the POJO (Plain Old Java Object) into a raw byte array. Once the bytes reach the other side, they can be deserialized back into the original request/response POJO.

Boson gives you the flexibility to determine how this happens should you care to get that deep in the weeds. One of the ```ServiceBusConfig``` properties is something called a ```SeralizationEngine```. As you might expect this is a component that tells Boson how you would like us to handle converting transported objects to/from raw bytes so they can travel over the transport.

An engine defines 4 simple operations:

* **objectToBytes()** Given an object/payload, convert it to an in-memory byte array.
* **objectToStream()** Given an object/payload, convert it to a stream of raw bytes.
* **bytesToObject()** Given an entire raw byte array of serialized data, reconstitute the original POJO.
* **streamToObject()** Given a stream of raw serialized bytes, reconstitute the original POJO.

That's it. We just need to know how you want Boson to handle serialization/deserialization for byte arrays and streams. Boson ships with 2 implementations, although it's trivial to implement your own.

## JavaSerializationEngine (Default)

If you do absolutely nothing to customize Boson, this is what you'll get and it's perfectly adequate for most applications. This uses the JDK's built-in serialization constructs ```ObjectInputStream``` and ```ObjectOutputStream``` to interact with objects that implement Serializable. Again - there is nothing wrong with this implementation as serialization is not the bottleneck for most applications. Some yes, but not most.

## FSTSerializationEngine

This implementation uses the FST or "fast-serialization" library at [https://github.com/RuedigerMoeller/fast-serialization](https://github.com/RuedigerMoeller/fast-serialization). There are some slight optimizations since we know that our top-level objects are always either ```ServiceRequest``` and ```ServiceResponse``` objects so you may see some modest performance gains if you use this.

Boson does not ship with the FST library jars so attempting to use this will result in a ```ClassNotFoundException``` unless you add this dependency (using the API-compatible version you desire).

```
<dependency>
    <groupId>de.ruedigermoeller</groupId>
    <artifactId>fst</artifactId>
    <version>2.47</version>
</dependency>
```

Sorry, remember that one of Boson's guiding principles is that we won't bloat the project with things you don't need, so if you're not going to use FST, there's no need to force your project to include it. Maven makes this painless.

## A Final Note About Performance

If you analyze the source code you'll see that we use the byte array serialization methods more often than the stream-based versions. Typically we don't like realizing entire blobs into memory so you're probably thinking this is poor design. There are a few very good reasons why we do it this way:

* Memory is cheap and getting cheaper. The JVM is a thing of beauty and those small byte arrays on the heap are not the scourge that they once were back in the Java 1.2 days.
* Java serialization builds ```OutputStream``` instances not ```InputStream``` instances so without the introduction of additional threads to simply "pipe" bytes from one stream to another the JDK doesn't give us any options that are more performant than what we currently do.
* Streams help mitigate dealing with large data sets of unknown size. If you're architecting your services/system at all well you won't do that. Say your application stores pictures of products to display with product information. Would you store that image in the database? I certainly hope not. You'd store it on some globally-accessible file store like NFS or Amazon S3 and your database record would just store the metadata to look that blob up. The same pattern applies to service calls. Large objects should be stored by a mechanism that is meant to store large objects and your services should communicate only with smaller bits of data referencing the larger stuff. As such, knowing that we should only be dealing with small requests makes the copious use of byte arrays palatable.