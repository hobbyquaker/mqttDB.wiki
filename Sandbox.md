**Documentation of the sandbox in which the _map_ and _reduce_ scripts are executed.**

Keep in mind that you don't have access to Node.js globals like e.g. `require`, `process` or `console` and that the
documents in the sandbox are frozen, so no change on the database contents is possible by the _map_ and _reduce_
scripts.

---

## Classes

<dl>
<dt><a href="#api">api</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#emit">emit(item)</a></dt>
<dd><p>push an item to the result array</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#forEachDocumentCallback">forEachDocumentCallback</a> : <code>function</code></dt>
<dd></dd>
</dl>

<a name="api"></a>

## api
**Kind**: global class  

* [api](#api)
    * [.forEachDocument(callback)](#api.forEachDocument)
    * [.getDocument(id)](#api.getDocument) ⇒ <code>object</code>
    * [.getProp(document, property)](#api.getProp) ⇒ <code>\*</code>
    * [.mqttWildcard(id, pattern)](#api.mqttWildcard) ⇒ <code>array</code> \| <code>null</code>

<a name="api.forEachDocument"></a>

### api.forEachDocument(callback)
executes a provided function once for each document. Mind that using this
function inside a map script can result in O(n²) complexity and could ruin view
composition performance. If you need it you should instead use it in the reduce script.

**Kind**: static method of [<code>api</code>](#api)  

| Param | Type |
| --- | --- |
| callback | [<code>forEachDocumentCallback</code>](#forEachDocumentCallback) | 

<a name="api.getDocument"></a>

### api.getDocument(id) ⇒ <code>object</code>
get a document by id

**Kind**: static method of [<code>api</code>](#api)  
**Returns**: <code>object</code> - the document  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | a document id |

<a name="api.getProp"></a>

### api.getProp(document, property) ⇒ <code>\*</code>
get a properties value

**Kind**: static method of [<code>api</code>](#api)  
**Returns**: <code>\*</code> - the properties value or undefined  
**See**: [obj-ease documentation](https://github.com/hobbyquaker/obj-ease#getprop)  

| Param | Type |
| --- | --- |
| document | <code>object</code> | 
| property | <code>string</code> | 

<a name="api.mqttWildcard"></a>

### api.mqttWildcard(id, pattern) ⇒ <code>array</code> \| <code>null</code>
match a string against a MQTT wildcard pattern

**Kind**: static method of [<code>api</code>](#api)  
**See**: [mqtt-wildcard documentation](https://github.com/hobbyquaker/mqtt-wildcard#api)  

| Param | Type |
| --- | --- |
| id | <code>string</code> | 
| pattern | <code>string</code> | 

<a name="emit"></a>

## emit(item)
push an item to the result array

**Kind**: global function  

| Param | Type |
| --- | --- |
| item | <code>\*</code> | 

<a name="forEachDocumentCallback"></a>

## forEachDocumentCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>string</code> | the id of the current document |

