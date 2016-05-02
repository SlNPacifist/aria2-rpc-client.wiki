## Classes

<dl>
<dt><a href="#Aria2Client">Aria2Client</a></dt>
<dd></dd>
<dt><a href="#BaseTransport">BaseTransport</a></dt>
<dd></dd>
<dt><a href="#JsonpTransport">JsonpTransport</a></dt>
<dd></dd>
<dt><a href="#WebsocketTransport">WebsocketTransport</a></dt>
<dd></dd>
<dt><a href="#XhrTransport">XhrTransport</a></dt>
<dd></dd>
</dl>

<a name="Transport"></a>

## Transport
Interface that transport must implement. It mocks some of node's EventEmitter methods.

**Kind**: global interface  

* [Transport](#Transport)
    * [.send(message)](#Transport+send) ⇒ <code>[Transport](#Transport)</code>
    * [.on(name, callback)](#Transport+on) ⇒ <code>[Transport](#Transport)</code>
    * [.addListener()](#Transport+addListener) ⇒ <code>[Transport](#Transport)</code>
    * [.once(name, callback)](#Transport+once) ⇒ <code>[Transport](#Transport)</code>
    * [.removeAllListeners(name)](#Transport+removeAllListeners) ⇒ <code>[Transport](#Transport)</code>
    * [.removeLitener(name, listener)](#Transport+removeLitener) ⇒ <code>[Transport](#Transport)</code>
    * ["message"](#Transport+event_message)

<a name="Transport+send"></a>

### transport.send(message) ⇒ <code>[Transport](#Transport)</code>
Send message represented as object. Should be [request object](http://www.jsonrpc.org/specification#request_object).
[Notifications](http://www.jsonrpc.org/specification#notification) are not supported yet.

**Kind**: instance method of <code>[Transport](#Transport)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| message | <code>object</code> | 

<a name="Transport+on"></a>

### transport.on(name, callback) ⇒ <code>[Transport](#Transport)</code>
Add event listener for event

**Kind**: instance method of <code>[Transport](#Transport)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| callback | <code>function</code> | 

<a name="Transport+addListener"></a>

### transport.addListener() ⇒ <code>[Transport](#Transport)</code>
Alias for [on](#Transport+on)

**Kind**: instance method of <code>[Transport](#Transport)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  
<a name="Transport+once"></a>

### transport.once(name, callback) ⇒ <code>[Transport](#Transport)</code>
Add event listener for event and remove it after event is fired

**Kind**: instance method of <code>[Transport](#Transport)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| callback | <code>function</code> | 

<a name="Transport+removeAllListeners"></a>

### transport.removeAllListeners(name) ⇒ <code>[Transport](#Transport)</code>
Remove all listeners for event

**Kind**: instance method of <code>[Transport](#Transport)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 

<a name="Transport+removeLitener"></a>

### transport.removeLitener(name, listener) ⇒ <code>[Transport](#Transport)</code>
Remove specified listener for event

**Kind**: instance method of <code>[Transport](#Transport)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| listener | <code>function</code> | 

<a name="Transport+event_message"></a>

### "message"
Message from server. Most likely [response object](http://www.jsonrpc.org/specification#response_object) from
server. [Notifications](http://www.jsonrpc.org/specification#notification) are not supported yet.

**Kind**: event emitted by <code>[Transport](#Transport)</code>  
<a name="Aria2Client"></a>

## Aria2Client
**Kind**: global class  

* [Aria2Client](#Aria2Client)
    * [new Aria2Client(transport)](#new_Aria2Client_new)
    * [.request(name, params, callback)](#Aria2Client+request)
    * [.cancelAllRequests()](#Aria2Client+cancelAllRequests)

<a name="new_Aria2Client_new"></a>

### new Aria2Client(transport)
Client class to perform requests to Aria2 instance


| Param | Type |
| --- | --- |
| transport | <code>[Transport](#Transport)</code> | 

<a name="Aria2Client+request"></a>

### aria2Client.request(name, params, callback)
Perform request to Aria2 instance. See [https://aria2.github.io/manual/en/html/aria2c.html#methods](https://aria2.github.io/manual/en/html/aria2c.html#methods) for a list
of available methods.

For example, request('aria2.getVersion', [], callback) will do
callback(null, {version: '...', enabledFeatures: '...'})

**Kind**: instance method of <code>[Aria2Client](#Aria2Client)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| params | <code>Array</code> | 
| callback | <code>function</code> | 

<a name="Aria2Client+cancelAllRequests"></a>

### aria2Client.cancelAllRequests()
Cancels every pending request. Every callback will receive RequestCanceledError.

**Kind**: instance method of <code>[Aria2Client](#Aria2Client)</code>  
<a name="BaseTransport"></a>

## *BaseTransport*
**Kind**: global abstract class  
<a name="new_BaseTransport_new"></a>

### *new BaseTransport()*
Helper base class for transport. It generates EventEmitter methods for [Transport](#Transport) interface by instantiating
new EventEmitter as _emitter.

<a name="JsonpTransport"></a>

## JsonpTransport
**Kind**: global class  
**Implements:** <code>[Transport](#Transport)</code>  

* [JsonpTransport](#JsonpTransport)
    * [new JsonpTransport(url)](#new_JsonpTransport_new)
    * [.url](#JsonpTransport+url) : <code>string</code>
    * [.send(message)](#JsonpTransport+send) ⇒ <code>[Transport](#Transport)</code>

<a name="new_JsonpTransport_new"></a>

### new JsonpTransport(url)
Transport using old [JSONP](https://en.wikipedia.org/wiki/JSONP) format


| Param | Type |
| --- | --- |
| url | <code>string</code> | 

<a name="JsonpTransport+url"></a>

### jsonpTransport.url : <code>string</code>
**Kind**: instance property of <code>[JsonpTransport](#JsonpTransport)</code>  
<a name="JsonpTransport+send"></a>

### jsonpTransport.send(message) ⇒ <code>[Transport](#Transport)</code>
Send message represented as object. Should be [request object](http://www.jsonrpc.org/specification#request_object).
[Notifications](http://www.jsonrpc.org/specification#notification) are not supported yet.

**Kind**: instance method of <code>[JsonpTransport](#JsonpTransport)</code>  
**Implements:** <code>[send](#Transport+send)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| message | <code>object</code> | 

<a name="WebsocketTransport"></a>

## WebsocketTransport
**Kind**: global class  
**Implements:** <code>[Transport](#Transport)</code>  

* [WebsocketTransport](#WebsocketTransport)
    * [new WebsocketTransport(socket)](#new_WebsocketTransport_new)
    * _instance_
        * [.send(message)](#WebsocketTransport+send) ⇒ <code>[Transport](#Transport)</code>
    * _static_
        * [.fromUrl(url, callback)](#WebsocketTransport.fromUrl)

<a name="new_WebsocketTransport_new"></a>

### new WebsocketTransport(socket)
Transport that uses Websocket to send messages. This transport is usually instantiated using
[fromUrl](#WebsocketTransport.fromUrl) method.


| Param | Type |
| --- | --- |
| socket | <code>WebSocket</code> | 

<a name="WebsocketTransport+send"></a>

### websocketTransport.send(message) ⇒ <code>[Transport](#Transport)</code>
Send message represented as object. Should be [request object](http://www.jsonrpc.org/specification#request_object).
[Notifications](http://www.jsonrpc.org/specification#notification) are not supported yet.

**Kind**: instance method of <code>[WebsocketTransport](#WebsocketTransport)</code>  
**Implements:** <code>[send](#Transport+send)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| message | <code>object</code> | 

<a name="WebsocketTransport.fromUrl"></a>

### WebsocketTransport.fromUrl(url, callback)
Instantiates websocket transport form supplied url. Instantiated transport is supplied to callback after 'open'
event. Callback is a function(err, transport). Any error that happened to created Webosocket before 'open' event
will be passed to callback error. If no error happened, callback will be called as callback(null, transport).

**Kind**: static method of <code>[WebsocketTransport](#WebsocketTransport)</code>  

| Param | Type |
| --- | --- |
| url | <code>string</code> | 
| callback | <code>function</code> | 

<a name="XhrTransport"></a>

## XhrTransport
**Kind**: global class  
**Implements:** <code>[Transport](#Transport)</code>  

* [XhrTransport](#XhrTransport)
    * [new XhrTransport(url)](#new_XhrTransport_new)
    * [.url](#XhrTransport+url) : <code>string</code>
    * [.send(message)](#XhrTransport+send) ⇒ <code>[Transport](#Transport)</code>
    * ["error"](#XhrTransport+event_error)

<a name="new_XhrTransport_new"></a>

### new XhrTransport(url)
Transport that uses XMLHttpRequest to send messages


| Param | Type |
| --- | --- |
| url | <code>string</code> | 

<a name="XhrTransport+url"></a>

### xhrTransport.url : <code>string</code>
**Kind**: instance property of <code>[XhrTransport](#XhrTransport)</code>  
<a name="XhrTransport+send"></a>

### xhrTransport.send(message) ⇒ <code>[Transport](#Transport)</code>
Send message represented as object. Should be [request object](http://www.jsonrpc.org/specification#request_object).
[Notifications](http://www.jsonrpc.org/specification#notification) are not supported yet.

**Kind**: instance method of <code>[XhrTransport](#XhrTransport)</code>  
**Implements:** <code>[send](#Transport+send)</code>  
**Returns**: <code>[Transport](#Transport)</code> - object instance so calls can be chained  

| Param | Type |
| --- | --- |
| message | <code>object</code> | 

<a name="XhrTransport+event_error"></a>

### "error"
Xhr-related error could be fired for this transport. Most likely error is caused by same origin policy, connection
issues or large request (url length in request is limited).

**Kind**: event emitted by <code>[XhrTransport](#XhrTransport)</code>  
