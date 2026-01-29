# Vitruvius Client-Server REST API

Vitruvius provides client and server components that allow a client to work with views of a V-SUM on a remote server.
Clients and servers communicate as specified by this REST API over HTTP.

The following table gives an overview over the specified requests:

| Request | Method | Endpoint |
|-|-|-|
| [Check Connection Status](#connection-status) | `GET` | `/health` |
| [List View Types](#view-types)| `GET` | `/vsum/view/types` |
| [Get View Type Selectors](#view-type-selectors) | `GET` | `/vsum/view/selectors` |
| [Open a View](#open-new-view) | `POST` | `/vsum/view` |
| [Check if View is Outdated](#outdated-views) | `GET` | `/vsum/view/outdated` |
| [Update View](#update-an-existing-view) | `GET` | `/vsum/view` |
| [Apply Changes to a View](#apply-changes-to-a-view)| `PATCH` | `/vsum/view` |
| [Close View](#close-view) | `DELETE` | `/vsum/view` |
| [Check if View is Closed](#closed-views) | `GET` | `/vsum/view/closed` |

Upon success, the HTTP status code of each request is `HTTP 200`.


## Connection Status

Checks if the Vitruvius Server is up and running.

### Request

- Method: `GET`
- Endpoint: `/health`

#### Request Headers

None.

### Response

#### Headers

- Content Type: `Text-Plain`.

#### Content

A text string with the content `Vitruvius server up and running!`.


## View Types

Retrieves all view types of the V-SUM.

### Request

- Method: `GET`
- Endpoint: `/vsum/view/types`

#### Request Headers

None.

### Response

#### Headers

- Content-Type: `Application-JSON`

#### Content

A JSON `array[string]`. Each array element is an UUID (Universally-Unique IDentifier, see the [RFC 4122 standard](https://datatracker.ietf.org/doc/html/rfc4122)) that corresponds to a view type of the V-SUM.

Example:

```json
{
    [
        "de8a75f9-b440-418a-ba99-1c3d266d9797",
        "cc4b01af-babe-4d3d-a6a6-3a47fba5671c",
        "1427d129-f3cd-4b88-9d5a-724bb11ac6ee",
        "a9526d6f-723c-4693-8437-5d93e54c4bff"
    ]
}
```


## View Type Selectors

Retrieves all selectors of a view type.

### Request

- Method: `GET`
- Endpoint: `/vsum/view/selectors`.

#### Request Headers

| Name        | Type | Description                                                                                   |
| ----------- | -----| --------------------------------------------------------------------------------------------- |
| `View-Type` | UUID | `View-Type` corresponds to one of the UUIDs returned by an [View Types](#view-types) request. |

### Response

#### Headers

- Content-Type: `Application-JSON`
- Selector-UUID: `UUID`

#### Content

A JSON `ResourceSet`. The resource set contains a serialization of all `EObjects` that are selectable for the given `View-Type`.

#### Errors

| Status | Reason                                                                            |
| ------ | --------------------------------------------------------------------------------- |
| 404    | No view type with the UUID `View-Type` exists in the V-SUM managed by the server. |


## Open New View

Opens a new view on the V-SUM.

### Request

- Method: `POST`
- Endpoint: `/vsum/view`

#### Request Headers

| Name        | Type | Description                                                                                   |
| ----------- | -----| --------------------------------------------------------------------------------------------- |
| `Selector-UUID` | UUID | `Selector-UUID` corresponds to the UUID of a View Type Selector, as returned [in a previous request.](#view-type-selectors)|

#### Request Body

- `toSelect`: `array[string]`.
  Each string in `toSelect` corresponds to the UUID of a selected model element.
  These UUIDs have been previously returned by an [View Type Selector request.](#view-type-selectors)

### Response

- Content-Type: `Application-JSON`
- View-UUID: `UUID`
  View-UUID allows the client to refer to the opened view for future requests.

#### Content

A JSON `ResourceSet`. The resource set contains a serialization of all model elements that appear in the newly opened view.

#### Errors

| Status | Reason                                                    |
| ------ | --------------------------------------------------------- |
| 404    | No selector with the UUID `Selector-UUID` exists. |
| 500    | Any other error occurred while opening the view.|


## Outdated Views

Checks if the given view is outdated, e.g. its underlying models have been changed through an [update request](#apply-changes-to-a-view).

### Request

- Method: `GET`
- Endpoint: `/vsum/view/outdated`

#### Request Headers

| Name        | Type | Description                                                                                   |
| ----------- | -----| --------------------------------------------------------------------------------------------- |
| `View-UUID` | UUID | `View-UUID` corresponds to one of the UUIDs returned by an [Open New View](#open-new-view) request. |

### Response

- Content-Type: `Text-Plain`

#### Content

A boolean value:
- `true`, if the view with the UUID `View-UUID` is outdated.
- `false`, otherwise.

#### Errors

| Status | Reason                                                    |
| ------ | --------------------------------------------------------- |
| 404    | No view with the UUID `View-UUID` is currently open. |


## Update an Existing View

Retrieves the current state (model elements, attributes and references) of a view that has already been opened.

### Request

- Method: `GET`
- Endpoint: `/vsum/view`

#### Request Headers

| Name        | Type | Description                                                                                   |
| ----------- | -----| --------------------------------------------------------------------------------------------- |
| `View-UUID` | UUID | `View-UUID` corresponds to the UUID of a view previously that was opened [in a previous request.](#open-new-view)|

#### Request Body

Empty.

### Response

- Content-Type: `Application-JSON`

#### Content

A JSON `ResourceSet`. The resource set contains a serialization of all model elements that appear in the view.

#### Errors

| Status | Reason                                                    |
| ------ | --------------------------------------------------------- |
| 404    | No view with the UUID `View-UUID` exists. |
| 500    | Any other error occurred while opening the view.|


## Apply Changes to a View

Applies a `VitruviusChange` to an open view and propagates them to the underlying V-SUM, while maintaining its consistency.

### Request

- Method: `PATCH`
- Endpoint: `/vsum/view`

#### Request Headers

| Name        | Type | Description                                                                                   |
| ----------- | -----| --------------------------------------------------------------------------------------------- |
| `View-UUID` | UUID | `View-UUID` corresponds to one of the UUIDs returned by an [Open New View](#open-new-view) request. |

#### Request Body

- `change`: `object`.
  `change` is the JSON serialization of a `VitruviusChange` object.

### Response

- Headers: None.
- Content: None.

#### Error Codes

| Status | Reason                                                    |
| ------ | --------------------------------------------------------- |
| 404    | No view with the UUID `View-UUID` is currently open. |
| 409    | The change propagation failed for some reason. |

### Note

Clients need to check for subsequent changes to the view manually, and update the view manually, too, by making [Outdated View](#outdated-views) and [Update View](#update-an-existing-view) requests.


## Close View

Closes an existing view on the V-SUM.

### Request

- Method: `DELETE`
- Endpoint: `/vsum/view`

#### Request Headers

| Name        | Type | Description                                                                                   |
| ----------- | -----| --------------------------------------------------------------------------------------------- |
| `View-UUID` | UUID | `View-UUID` corresponds to the UUID of a view previously that was opened [in a previous request.](#open-new-view)|

#### Request Body

Empty.

### Response

Headers: None.

##### Content

Empty.

| Status | Reason                                                    |
| ------ | --------------------------------------------------------- |
| 404    | No view with the UUID `View-UUID` is currently open. |
| 500    | Any other error occurred while closing the view.|


## Closed Views

Checks if the given view has been closed.

### Request

- Method: `GET`
- Endpoint: `/vsum/view/closed`

#### Request Headers

| Name        | Type | Description                                                                                   |
| ----------- | -----| --------------------------------------------------------------------------------------------- |
| `View-UUID` | UUID | `View-UUID` corresponds to one of the UUIDs returned by an [Open New View](#open-new-view) request. |

### Response

- Content-Type: `Text-Plain`

#### Content

A boolean value:
- `true`, if no view with the UUID `View-UUID` is currently open.
- `false`, otherwise.
