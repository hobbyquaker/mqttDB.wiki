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

<a name="api"></a>

## api
**Kind**: global class  

* [api](#api)
    * [.forEachDocument(callback)](#api+forEachDocument)
    * [.getDocument(id)](#api+getDocument) ⇒ <code>object</code>
    * [.getProp(document, property)](#api+getProp) ⇒ <code>mixed</code>
    * [.mqttWildcard(id, pattern)](#api+mqttWildcard) ⇒ <code>array</code> \| <code>undefined</code>

<a name="api+forEachDocument"></a>

### api.forEachDocument(callback)
executes a provided function once for each document.

**Kind**: instance method of [<code>api</code>](#api)  

| Param | Type |
| --- | --- |
| callback | <code>function</code> | 

<a name="api+getDocument"></a>

### api.getDocument(id) ⇒ <code>object</code>
get a document by id

**Kind**: instance method of [<code>api</code>](#api)  

| Param | Type |
| --- | --- |
| id | <code>string</code> | 

<a name="api+getProp"></a>

### api.getProp(document, property) ⇒ <code>mixed</code>
get a properties value

**Kind**: instance method of [<code>api</code>](#api)  
**See**: [obj-ease documentation](https://github.com/hobbyquaker/obj-ease#getprop)  

| Param | Type |
| --- | --- |
| document | <code>object</code> | 
| property | <code>string</code> | 

<a name="api+mqttWildcard"></a>

### api.mqttWildcard(id, pattern) ⇒ <code>array</code> \| <code>undefined</code>
match a string against a MQTT wildcard pattern

**Kind**: instance method of [<code>api</code>](#api)  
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

