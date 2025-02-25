# Using Vitruvius Client and Server Components

This page describes how to set up the Vitruvius Client and Server.
For technical details, see the [client](https://github.com/vitruv-tools/Vitruv-Server/tree/main/remote/src/main/java/tools/vitruv/framework/remote/client) and [server](https://github.com/vitruv-tools/Vitruv-Server/tree/main/remote/src/main/java/tools/vitruv/framework/remote/server) directories in the Vitruv-Server repository.

## Setting up a Vitruvius Server

The [`VitruvServer`](https://github.com/vitruv-tools/Vitruv-Server/blob/ab7c6aaee57027c0284c8b57994b9e36f7989e93/remote/src/main/java/tools/vitruv/framework/remote/server/VitruvServer.java) class is the main entry point for a Vitruvius Server. It provides the constructor:

```java
VitruvServer(VirtualModelInitializer modelInitializer, int port, String hostOrIp)
```

Here:
1. `modelInitializer` is an implementation of the `VirtualModelInitializer` interface. Its only purpose is to provide an `VirtualModel` to manage via the `init` function.
2. `port` is the port number that the `VitruvServer` will bind a socket to process client requests.
3. `hostOrIp` is the host descriptor, either by its host name or IP address, for the server.

For convenience, other constructors set `hostOrIp` to `localhost`, and `port` to 8080.

Once a `VitruvServer` has been created, it can be started and stopped with the `start()` and `stop()` methods.

## Setting up a Vitruvius Client
The interface [`VitruvClient`](https://github.com/vitruv-tools/Vitruv-Server/blob/ab7c6aaee57027c0284c8b57994b9e36f7989e93/remote/src/main/java/tools/vitruv/framework/remote/client/VitruvClient.java) combines the `ViewTypeProvider` and `ViewProvider` interfaces (see the [Views]( wiki page). Its default implementation, [`VitruvRemoteConnection`](https://github.com/vitruv-tools/Vitruv-Server/blob/ab7c6aaee57027c0284c8b57994b9e36f7989e93/remote/src/main/java/tools/vitruv/framework/remote/client/impl/VitruvRemoteConnection.java), can be used as such.

`VitruviusClientFactory` provides the following method to create a `VitruvClient`:
```java
public static VitruvClient create(String hostOrIp, int port, Path temp)
```

Here:
1. `hostOrIp` is the host name or IP address of the Vitruvius server to connect to,
2. `port` is the port number for the socket of the server,
3. `temp` is a `Path` object under which the client stores temporary serialization data.
