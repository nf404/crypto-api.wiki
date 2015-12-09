## Classes
<dl>
<dt><a href="#HasherInterface">HasherInterface</a></dt>
<dd></dd>
<dt><a href="#HashArray">HashArray</a></dt>
<dd><p>Array of hash bytes</p>
</dd>
<dt><a href="#CryptoApi">CryptoApi</a></dt>
<dd><p>Main class</p>
</dd>
<dt><a href="#Md2">Md2</a></dt>
<dd><p>Md2 hasher</p>
</dd>
</dl>
<a name="HasherInterface"></a>
## HasherInterface
**Kind**: global class  

* [HasherInterface](#HasherInterface)
  * [new HasherInterface(name, options)](#new_HasherInterface_new)
  * [.name](#HasherInterface.name) : <code>string</code>
  * [.message](#HasherInterface.message) : <code>Array.&lt;number&gt;</code>
  * [.length](#HasherInterface.length) : <code>number</code>
  * [.state](#HasherInterface.state) : <code>Object</code>
  * [.unitSize](#HasherInterface.unitSize) : <code>number</code>
  * [.unitOrder](#HasherInterface.unitOrder) : <code>number</code>
  * [.blockSize](#HasherInterface.blockSize) : <code>number</code>
  * [.processBlock(block)](#HasherInterface.processBlock)
  * [.finalize()](#HasherInterface.finalize) ⇒ <code>[HashArray](#HashArray)</code>
  * [.getState()](#HasherInterface.getState) ⇒ <code>Object</code>
  * [.setState(state)](#HasherInterface.setState) ⇒ <code>[HasherInterface](#HasherInterface)</code>
  * [.update(message)](#HasherInterface.update) ⇒ <code>[HasherInterface](#HasherInterface)</code>
  * [.process()](#HasherInterface.process)

<a name="new_HasherInterface_new"></a>
### new HasherInterface(name, options)

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| options | <code>Object</code> | 

<a name="HasherInterface.name"></a>
### HasherInterface.name : <code>string</code>
Hasher name

**Kind**: static property of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.message"></a>
### HasherInterface.message : <code>Array.&lt;number&gt;</code>
Message

**Kind**: static property of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.length"></a>
### HasherInterface.length : <code>number</code>
Length of message

**Kind**: static property of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.state"></a>
### HasherInterface.state : <code>Object</code>
All algorithm variables that changed during process

**Kind**: static property of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.unitSize"></a>
### HasherInterface.unitSize : <code>number</code>
Size of unit in bytes (4 = 32 bits)

**Kind**: static property of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.unitOrder"></a>
### HasherInterface.unitOrder : <code>number</code>
Bytes order in unit
  0 - normal
  1 - reverse

**Kind**: static property of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.blockSize"></a>
### HasherInterface.blockSize : <code>number</code>
Size of block in units

**Kind**: static property of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.processBlock"></a>
### HasherInterface.processBlock(block)
Process ready block

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="HasherInterface.finalize"></a>
### HasherInterface.finalize() ⇒ <code>[HashArray](#HashArray)</code>
Process last block and return hash

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  
**Returns**: <code>[HashArray](#HashArray)</code> - hash  
<a name="HasherInterface.getState"></a>
### HasherInterface.getState() ⇒ <code>Object</code>
Return current state

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.setState"></a>
### HasherInterface.setState(state) ⇒ <code>[HasherInterface](#HasherInterface)</code>
Set state

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  

| Param | Type |
| --- | --- |
| state | <code>Object</code> | 

<a name="HasherInterface.update"></a>
### HasherInterface.update(message) ⇒ <code>[HasherInterface](#HasherInterface)</code>
Update message

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  

| Param | Type |
| --- | --- |
| message | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 

<a name="HasherInterface.process"></a>
### HasherInterface.process()
Process ready blocks

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HashArray"></a>
## HashArray
Array of hash bytes

**Kind**: global class  
**Instanceof**: Array  

* [HashArray](#HashArray)
  * [new HashArray(hash, Encodes)](#new_HashArray_new)
  * [.stringify()](#HashArray.stringify) ⇒ <code>string</code>

<a name="new_HashArray_new"></a>
### new HashArray(hash, Encodes)

| Param | Type |
| --- | --- |
| hash | <code>Array.&lt;number&gt;</code> | 
| Encodes | <code>Encodes</code> | 

<a name="HashArray.stringify"></a>
### HashArray.stringify() ⇒ <code>string</code>
Stringify hash

**Kind**: static method of <code>[HashArray](#HashArray)</code>  
<a name="CryptoApi"></a>
## CryptoApi
Main class

**Kind**: global class  
**Access:** public  

* [CryptoApi](#CryptoApi)
  * _instance_
    * [.Hashers](#CryptoApi+Hashers)
  * _static_
    * [.HasherInterface](#CryptoApi.HasherInterface) : <code>[HasherInterface](#HasherInterface)</code>
    * [.EncodeInterface](#CryptoApi.EncodeInterface) : <code>[HasherInterface](#HasherInterface)</code>
    * [.hash(algo, message, options)](#CryptoApi.hash) ⇒ <code>[HashArray](#HashArray)</code>
    * [.hasher(algo, options)](#CryptoApi.hasher) ⇒ <code>[HasherInterface](#HasherInterface)</code>
    * [.hashArray(hash)](#CryptoApi.hashArray) ⇒ <code>[HashArray](#HashArray)</code>

<a name="CryptoApi+Hashers"></a>
### cryptoApi.Hashers
**Kind**: instance property of <code>[CryptoApi](#CryptoApi)</code>  
**Instanceof**: <code>Hashers</code> Hashers  
<a name="CryptoApi.HasherInterface"></a>
### CryptoApi.HasherInterface : <code>[HasherInterface](#HasherInterface)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.EncodeInterface"></a>
### CryptoApi.EncodeInterface : <code>[HasherInterface](#HasherInterface)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.hash"></a>
### CryptoApi.hash(algo, message, options) ⇒ <code>[HashArray](#HashArray)</code>
Hash message with algo

**Kind**: static method of <code>[CryptoApi](#CryptoApi)</code>  
**Returns**: <code>[HashArray](#HashArray)</code> - hash  
**Access:** public  

| Param | Type |
| --- | --- |
| algo | <code>string</code> | 
| message | <code>string</code> | 
| options | <code>Object</code> | 

<a name="CryptoApi.hasher"></a>
### CryptoApi.hasher(algo, options) ⇒ <code>[HasherInterface](#HasherInterface)</code>
Get new Hasher object

**Kind**: static method of <code>[CryptoApi](#CryptoApi)</code>  
**Access:** public  

| Param | Type |
| --- | --- |
| algo | <code>string</code> | 
| options | <code>Object</code> | 

<a name="CryptoApi.hashArray"></a>
### CryptoApi.hashArray(hash) ⇒ <code>[HashArray](#HashArray)</code>
Get new HashArray

**Kind**: static method of <code>[CryptoApi](#CryptoApi)</code>  
**Access:** public  

| Param | Type |
| --- | --- |
| hash | <code>Array.&lt;number&gt;</code> | 

<a name="Md2"></a>
## Md2
Md2 hasher

**Kind**: global class  
**Implements:** <code>[HasherInterface](#HasherInterface)</code>  

* [Md2](#Md2)
  * [.processBlock(block)](#Md2.processBlock)
  * [.finalize()](#Md2.finalize)

<a name="Md2.processBlock"></a>
### Md2.processBlock(block)
**Kind**: static method of <code>[Md2](#Md2)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="Md2.finalize"></a>
### Md2.finalize()
**Kind**: static method of <code>[Md2](#Md2)</code>  
