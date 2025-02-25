# Vitruvius Client-Server REST API

Table with:
- Resources (Calls)
- Endpoint per Resource

Upon success, the HTTP status code of each request is `HTTP 200`.

## Connection Status

Checks if the Vitruvius Server is up and running.

### Request

- Method: `POST`
- Endpoint: `/health`

#### Request Headers

None.

### Response

#### Headers

- Content Type: `Text-Plain`.

#### Content

A text string with the content `Vitruvius server up and running!`.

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

- `toSelect`: `array[string]`,

## Close View

## Apply Changes to a View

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