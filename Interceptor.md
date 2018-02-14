<div align="center">
  <img src="https://i-need.discord.cards/26348a.png" alt="interceptor logo" align="left" width=100 />
  <br>
  <h1 align="left">Interceptor Wiki</h1>
</div>

# InterceptorPlugin

| Methods | Events                                            |
| ------- | ------------------------------------------------- |
|         | [`request-intercepted`](#request-intercepted)     |
|         | [`request-open`](#request-open)                   |
|         | [`websocket-intercepted`](#websocket-intercepted) |

## Events

### `request-open`

Emits whenever an intercepted request has been opened.

#### Arguments

| Name | Type | Description |
| ---- | ---- | ----------- |
| url | String | The URL that is starting to be requested |
| method | String | The method being used for the request |
| iee  | [[InterceptEventEmitter\|interceptee]] | The EventEmitter that is used to emit information from the XMLHttpRequest class |

### `request-intercepted`

Emits whenever a request has been intercepted.

#### Arguments

| Name | Type | Description |
| ---- | ---- | ----------- |
| iee  | [[InterceptEventEmitter\|interceptee]] | The EventEmitter that is used to emit information from the XMLHttpRequest class |

### `websocket-intercepted`

Emits whenever a websocket has been intercepted.

#### Arguments

| Name | Type | Description |
| ---- | ---- | ----------- |
| iee  | [[InterceptEventEmitter\|interceptee]] | The EventEmitter that is used to emit information from the WebSocket |