# Implementing a Vitruvius Client

This page describes how to implement a Java client that connects to a Vitruvius Server to work with views of a V-SUM.
For prerequisites (setting up the server side), see [Setting up Client and Server](Setting-up-Client-and-Server).
For the underlying HTTP protocol, see the [REST API](REST-API).

## Adding the Dependency

Add the `tools.vitruv.server.remote` artifact to your Maven project:

```xml
<dependency>
    <groupId>tools.vitruv</groupId>
    <artifactId>tools.vitruv.server.remote</artifactId>
    <version><!-- use the latest release version --></version>
</dependency>
```

## Creating a Client Connection

Use [`VitruvClientFactory`](https://github.com/vitruv-tools/Vitruv-Server/blob/main/remote/src/main/java/tools/vitruv/framework/remote/client/VitruvClientFactory.java) to obtain a [`VitruvClient`](https://github.com/vitruv-tools/Vitruv-Server/blob/main/remote/src/main/java/tools/vitruv/framework/remote/client/VitruvClient.java):

```java
VitruvClient client = VitruvClientFactory.create("localhost", 8080, Path.of("/tmp/vitruv-temp"));
```

The parameters are:
1. `hostOrIp` – host name or IP address of the server.
2. `port` – port the server listens on (default: `8080`).
3. `temp` – path to an empty or non-existent directory used to store temporary serialization data.

A convenience overload uses the default port `8080`:

```java
VitruvClient client = VitruvClientFactory.create("localhost", Path.of("/tmp/vitruv-temp"));
```

To use HTTPS, pass the protocol explicitly:

```java
VitruvClient client = VitruvClientFactory.create("https", "example.com", 443, Path.of("/tmp/vitruv-temp"));
```

## Listing Available View Types

`VitruvClient` extends `ViewTypeProvider`, so view types are retrieved directly from the server:

```java
Collection<ViewType<?>> viewTypes = client.getViewTypes();
viewTypes.forEach(vt -> System.out.println(vt.getName()));
```

Each `ViewType` is a `RemoteViewType` whose name corresponds to a view type registered in the server's V-SUM.

## Opening a View

Opening a view is a two-step process: first obtain a selector for the desired view type, optionally restrict which elements appear in the view, then call `createView()`.

```java
ViewType<?> viewType = client.getViewTypes().stream()
        .filter(vt -> vt.getName().equals("MyViewType"))
        .findFirst().orElseThrow();

ViewSelector selector = client.createSelector(viewType);

// Select the elements that should appear in the view:
selector.getSelectableElements().forEach(element -> selector.setSelected(element, true));

View view = selector.createView();
```

The returned `View` contains the model elements selected above.

## Reading Model Elements

Use `getRootObjects()` to access the root elements of the view:

```java
view.getRootObjects().forEach(root -> {
    // traverse or inspect the model
});
```

## Modifying the View

To modify a view and propagate the changes back to the server, wrap it in a `CommittableView`.
Two strategies are available:

### Change Recording

`withChangeRecordingTrait()` records every EMF notification during editing and submits a `TransactionalChange` on commit:

```java
CommittableView committableView = view.withChangeRecordingTrait();

// Modify model elements normally:
MyObject obj = (MyObject) committableView.getRootObjects().iterator().next();
obj.setName("UpdatedName");

// Send the recorded changes to the server:
committableView.commitChanges();
```

### Change Deriving (state-based)

`withChangeDerivingTrait()` computes a diff between the snapshot taken at wrapping time and the current state at commit time:

```java
CommittableView committableView = view.withChangeDerivingTrait();

MyObject obj = (MyObject) committableView.getRootObjects().iterator().next();
obj.setName("UpdatedName");

committableView.commitChanges();
```

Use change recording when you need exact change semantics (e.g., ordering of operations matters for your consistency rules). Use change deriving when only the final state matters.

## Keeping the View Up to Date

Other clients or server-side changes may render an open view outdated. Check with `isOutdated()` and refresh with `update()`:

```java
if (view.isOutdated()) {
    view.update();
}
```

> **Note:** `update()` cannot be called on a modified view. Commit or discard pending changes before updating.

## Closing a View

Always close a view when it is no longer needed to release server-side resources:

```java
view.close();
```

Calling methods on a closed view throws an `IllegalStateException`.

## Error Handling

The client throws the following unchecked exceptions:

| Exception | When thrown |
|-----------|-------------|
| [`BadServerResponseException`](https://github.com/vitruv-tools/Vitruv-Server/blob/main/remote/src/main/java/tools/vitruv/framework/remote/client/exception/BadServerResponseException.java) | The server returned a non-200 HTTP status code, or the connection was interrupted or lost. |
| [`BadClientResponseException`](https://github.com/vitruv-tools/Vitruv-Server/blob/main/remote/src/main/java/tools/vitruv/framework/remote/client/exception/BadClientResponseException.java) | The client could not parse a server response. |

`BadServerResponseException` additionally exposes `getStatusCode()` to retrieve the HTTP status code (`-1` if no response was received).

## Full Example

```java
import tools.vitruv.framework.remote.client.VitruvClient;
import tools.vitruv.framework.remote.client.VitruvClientFactory;
import tools.vitruv.framework.remote.client.exception.BadServerResponseException;
import java.nio.file.Path;

VitruvClient client = VitruvClientFactory.create("localhost", 8080, Path.of("/tmp/vitruv-temp"));

var viewType = client.getViewTypes().stream()
        .filter(vt -> vt.getName().equals("MyViewType"))
        .findFirst().orElseThrow();

var selector = client.createSelector(viewType);
selector.getSelectableElements().forEach(e -> selector.setSelected(e, true));

var view = selector.createView();

try {
    var committableView = view.withChangeRecordingTrait();

    // Read and modify model elements:
    committableView.getRootObjects().forEach(root -> {
        // ...
    });

    committableView.commitChanges();

    // Refresh if another client has made changes:
    if (committableView.isOutdated()) {
        committableView.update();
    }

    committableView.close();
} catch (BadServerResponseException e) {
    System.err.println("Server error (HTTP " + e.getStatusCode() + "): " + e.getMessage());
}
```
