## Classes
<dl>
<dt><a href="#CryptoApi">CryptoApi</a></dt>
<dd><p>Main class</p>
</dd>
<dt><a href="#BaseHasher">BaseHasher</a></dt>
<dd></dd>
<dt><a href="#BaseMac">BaseMac</a> ⇐ <code><a href="#BaseHasher">BaseHasher</a></code></dt>
<dd></dd>
<dt><a href="#BaseEncode">BaseEncode</a></dt>
<dd><p>Encode HashArray</p>
</dd>
<dt><a href="#Hashers">Hashers</a></dt>
<dd><p>Collection of hashers</p>
</dd>
<dt><a href="#Encodes">Encodes</a></dt>
<dd><p>Collection of encodes</p>
</dd>
<dt><a href="#Macs">Macs</a></dt>
<dd><p>Collection of macs</p>
</dd>
<dt><a href="#Tools">Tools</a></dt>
<dd><p>Helper with some methods</p>
</dd>
<dt><a href="#HashArray">HashArray</a></dt>
<dd><p>Array of hash bytes</p>
</dd>
<dt><a href="#Hex">Hex</a> ⇐ <code><a href="#BaseEncode">BaseEncode</a></code></dt>
<dd><p>Hex encode</p>
</dd>
<dt><a href="#Md2">Md2</a> ⇐ <code><a href="#BaseHasher">BaseHasher</a></code></dt>
<dd><p>Md2 hasher</p>
</dd>
<dt><a href="#Md4">Md4</a> ⇐ <code><a href="#BaseHasher">BaseHasher</a></code></dt>
<dd><p>Md4 hasher</p>
</dd>
<dt><a href="#Md5">Md5</a> ⇐ <code><a href="#BaseHasher">BaseHasher</a></code></dt>
<dd><p>Md5 hasher</p>
</dd>
<dt><a href="#Sha0">Sha0</a> ⇐ <code><a href="#BaseHasher">BaseHasher</a></code></dt>
<dd><p>Sha0 hasher</p>
</dd>
<dt><a href="#Sha1">Sha1</a> ⇐ <code><a href="#BaseHasher">BaseHasher</a></code></dt>
<dd><p>Sha1 hasher</p>
</dd>
<dt><a href="#Sha256">Sha256</a> ⇐ <code><a href="#BaseHasher">BaseHasher</a></code></dt>
<dd><p>Sha256 hasher</p>
</dd>
<dt><a href="#Hmac">Hmac</a> ⇐ <code><a href="#BaseMac">BaseMac</a></code></dt>
<dd><p>HMAC</p>
</dd>
</dl>
<a name="HasherInterface"></a>
## HasherInterface
**Kind**: global interface  
**Access:** public  

* [HasherInterface](#HasherInterface)
  * _instance_
    * [.constructor](#HasherInterface+constructor)
  * _static_
    * [.processBlock(block)](#HasherInterface.processBlock)
    * [.update(message)](#HasherInterface.update) ⇒ <code>[HasherInterface](#HasherInterface)</code>
    * [.finalize()](#HasherInterface.finalize) ⇒ <code>[HashArray](#HashArray)</code>

<a name="HasherInterface+constructor"></a>
### hasherInterface.constructor
**Kind**: instance class of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.processBlock"></a>
### HasherInterface.processBlock(block)
Process ready block

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="HasherInterface.update"></a>
### HasherInterface.update(message) ⇒ <code>[HasherInterface](#HasherInterface)</code>
Update message

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  

| Param | Type |
| --- | --- |
| message | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 

<a name="HasherInterface.finalize"></a>
### HasherInterface.finalize() ⇒ <code>[HashArray](#HashArray)</code>
Process last block and return hash

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  
**Returns**: <code>[HashArray](#HashArray)</code> - hash  
<a name="MacInterface"></a>
## MacInterface
**Kind**: global interface  
**Access:** public  

* [MacInterface](#MacInterface)
  * _instance_
    * [.constructor](#MacInterface+constructor)
      * [new MacInterface.prototype.constructor(key, hasher, options)](#new_MacInterface+constructor_new)
  * _static_
    * [.processBlock(block)](#MacInterface.processBlock)
    * [.update(message)](#MacInterface.update) ⇒ <code>[MacInterface](#MacInterface)</code>
    * [.finalize()](#MacInterface.finalize) ⇒ <code>[HashArray](#HashArray)</code>

<a name="MacInterface+constructor"></a>
### macInterface.constructor
**Kind**: instance class of <code>[MacInterface](#MacInterface)</code>  
<a name="new_MacInterface+constructor_new"></a>
#### new MacInterface.prototype.constructor(key, hasher, options)

| Param | Type |
| --- | --- |
| key | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 
| hasher | <code>string</code> | 
| options | <code>Object</code> | 

<a name="MacInterface.processBlock"></a>
### MacInterface.processBlock(block)
Process ready block

**Kind**: static method of <code>[MacInterface](#MacInterface)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="MacInterface.update"></a>
### MacInterface.update(message) ⇒ <code>[MacInterface](#MacInterface)</code>
Update message

**Kind**: static method of <code>[MacInterface](#MacInterface)</code>  

| Param | Type |
| --- | --- |
| message | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 

<a name="MacInterface.finalize"></a>
### MacInterface.finalize() ⇒ <code>[HashArray](#HashArray)</code>
Process last block and return hash

**Kind**: static method of <code>[MacInterface](#MacInterface)</code>  
**Returns**: <code>[HashArray](#HashArray)</code> - hash  
<a name="EncodeInterface"></a>
## EncodeInterface
**Kind**: global interface  
**Access:** public  

* [EncodeInterface](#EncodeInterface)
  * _instance_
    * [.constructor](#EncodeInterface+constructor)
      * [new EncodeInterface.prototype.constructor(hash)](#new_EncodeInterface+constructor_new)
  * _static_
    * [.stringify()](#EncodeInterface.stringify) ⇒ <code>string</code>

<a name="EncodeInterface+constructor"></a>
### encodeInterface.constructor
**Kind**: instance class of <code>[EncodeInterface](#EncodeInterface)</code>  
<a name="new_EncodeInterface+constructor_new"></a>
#### new EncodeInterface.prototype.constructor(hash)

| Param | Type |
| --- | --- |
| hash | <code>[HashArray](#HashArray)</code> | 

<a name="EncodeInterface.stringify"></a>
### EncodeInterface.stringify() ⇒ <code>string</code>
Stringify hash

**Kind**: static method of <code>[EncodeInterface](#EncodeInterface)</code>  
<a name="CryptoApi"></a>
## CryptoApi
Main class

**Kind**: global class  
**Access:** public  

* [CryptoApi](#CryptoApi)
  * [.BaseHasher](#CryptoApi.BaseHasher) : <code>[BaseHasher](#BaseHasher)</code>
  * [.BaseMac](#CryptoApi.BaseMac) : <code>[BaseMac](#BaseMac)</code>
  * [.BaseEncode](#CryptoApi.BaseEncode) : <code>[BaseEncode](#BaseEncode)</code>
  * [.hash(algo, message, options)](#CryptoApi.hash) ⇒ <code>[HashArray](#HashArray)</code>
  * [.hasher(algo, options)](#CryptoApi.hasher) ⇒ <code>[HasherInterface](#HasherInterface)</code>
  * [.mac(algo, key, hasher, options)](#CryptoApi.mac) ⇒ <code>[MacInterface](#MacInterface)</code>
  * [.hashArray(hash)](#CryptoApi.hashArray) ⇒ <code>[HashArray](#HashArray)</code>

<a name="CryptoApi.BaseHasher"></a>
### CryptoApi.BaseHasher : <code>[BaseHasher](#BaseHasher)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.BaseMac"></a>
### CryptoApi.BaseMac : <code>[BaseMac](#BaseMac)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.BaseEncode"></a>
### CryptoApi.BaseEncode : <code>[BaseEncode](#BaseEncode)</code>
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

<a name="CryptoApi.mac"></a>
### CryptoApi.mac(algo, key, hasher, options) ⇒ <code>[MacInterface](#MacInterface)</code>
Get new MAC object

**Kind**: static method of <code>[CryptoApi](#CryptoApi)</code>  
**Access:** public  

| Param | Type |
| --- | --- |
| algo | <code>string</code> | 
| key | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 
| hasher | <code>string</code> | 
| options | <code>Object</code> | 

<a name="CryptoApi.hashArray"></a>
### CryptoApi.hashArray(hash) ⇒ <code>[HashArray](#HashArray)</code>
Get new HashArray

**Kind**: static method of <code>[CryptoApi](#CryptoApi)</code>  
**Access:** public  

| Param | Type |
| --- | --- |
| hash | <code>Array.&lt;number&gt;</code> | 

<a name="BaseHasher"></a>
## BaseHasher
**Kind**: global class  
**Access:** public  

* [BaseHasher](#BaseHasher)
  * [new BaseHasher(name, options)](#new_BaseHasher_new)
  * _instance_
    * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
    * [.state.length](#BaseHasher+state.length) : <code>number</code>
    * [.state.options](#BaseHasher+state.options) : <code>Object</code>
  * _static_
    * [.unitSize](#BaseHasher.unitSize) : <code>number</code>
    * [.unitOrder](#BaseHasher.unitOrder) : <code>number</code>
    * [.blockSize](#BaseHasher.blockSize) : <code>number</code>
    * [.getState()](#BaseHasher.getState) ⇒ <code>Object</code>
    * [.setState(state)](#BaseHasher.setState) ⇒ <code>[BaseHasher](#BaseHasher)</code>
    * [.update(message)](#BaseHasher.update) ⇒ <code>[BaseHasher](#BaseHasher)</code>
    * [.process()](#BaseHasher.process)

<a name="new_BaseHasher_new"></a>
### new BaseHasher(name, options)

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| options | <code>Object</code> | 

<a name="BaseHasher+state.message"></a>
### baseHasher.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher+state.length"></a>
### baseHasher.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher+state.options"></a>
### baseHasher.state.options : <code>Object</code>
**Kind**: instance property of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher.unitSize"></a>
### BaseHasher.unitSize : <code>number</code>
Size of unit in bytes (4 = 32 bits)

**Kind**: static property of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher.unitOrder"></a>
### BaseHasher.unitOrder : <code>number</code>
Bytes order in unit
  0 - normal
  1 - reverse

**Kind**: static property of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher.blockSize"></a>
### BaseHasher.blockSize : <code>number</code>
Size of block in units

**Kind**: static property of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher.getState"></a>
### BaseHasher.getState() ⇒ <code>Object</code>
Return current state

**Kind**: static method of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher.setState"></a>
### BaseHasher.setState(state) ⇒ <code>[BaseHasher](#BaseHasher)</code>
Set state

**Kind**: static method of <code>[BaseHasher](#BaseHasher)</code>  

| Param | Type |
| --- | --- |
| state | <code>Object</code> | 

<a name="BaseHasher.update"></a>
### BaseHasher.update(message) ⇒ <code>[BaseHasher](#BaseHasher)</code>
Update message

**Kind**: static method of <code>[BaseHasher](#BaseHasher)</code>  

| Param | Type |
| --- | --- |
| message | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 

<a name="BaseHasher.process"></a>
### BaseHasher.process()
Process ready blocks

**Kind**: static method of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseMac"></a>
## BaseMac ⇐ <code>[BaseHasher](#BaseHasher)</code>
**Kind**: global class  
**Extends:** <code>[BaseHasher](#BaseHasher)</code>  
**Access:** public  

* [BaseMac](#BaseMac) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * [new BaseMac(key, hasher, options)](#new_BaseMac_new)
  * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
  * [.state.length](#BaseHasher+state.length) : <code>number</code>
  * [.state.options](#BaseHasher+state.options) : <code>Object</code>

<a name="new_BaseMac_new"></a>
### new BaseMac(key, hasher, options)

| Param | Type |
| --- | --- |
| key | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 
| hasher | <code>string</code> | 
| options | <code>Object</code> | 

<a name="BaseHasher+state.message"></a>
### baseMac.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[BaseMac](#BaseMac)</code>  
<a name="BaseHasher+state.length"></a>
### baseMac.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[BaseMac](#BaseMac)</code>  
<a name="BaseHasher+state.options"></a>
### baseMac.state.options : <code>Object</code>
**Kind**: instance property of <code>[BaseMac](#BaseMac)</code>  
<a name="BaseEncode"></a>
## BaseEncode
Encode HashArray

**Kind**: global class  
**Access:** public  

* [BaseEncode](#BaseEncode)
  * [new BaseEncode(hash)](#new_BaseEncode_new)
  * [.constructor](#BaseEncode+constructor)
    * [new BaseEncode.prototype.constructor(hash)](#new_BaseEncode+constructor_new)
    * [.hash](#BaseEncode+constructor+hash) : <code>[HashArray](#HashArray)</code>

<a name="new_BaseEncode_new"></a>
### new BaseEncode(hash)

| Param | Type |
| --- | --- |
| hash | <code>[HashArray](#HashArray)</code> | 

<a name="BaseEncode+constructor"></a>
### baseEncode.constructor
**Kind**: instance class of <code>[BaseEncode](#BaseEncode)</code>  

* [.constructor](#BaseEncode+constructor)
  * [new BaseEncode.prototype.constructor(hash)](#new_BaseEncode+constructor_new)
  * [.hash](#BaseEncode+constructor+hash) : <code>[HashArray](#HashArray)</code>

<a name="new_BaseEncode+constructor_new"></a>
#### new BaseEncode.prototype.constructor(hash)

| Param | Type |
| --- | --- |
| hash | <code>[HashArray](#HashArray)</code> | 

<a name="BaseEncode+constructor+hash"></a>
#### constructor.hash : <code>[HashArray](#HashArray)</code>
**Kind**: instance property of <code>[constructor](#BaseEncode+constructor)</code>  
**Properties**

| Name |
| --- |
| hash | 

<a name="Hashers"></a>
## Hashers
Collection of hashers

**Kind**: global class  

* [Hashers](#Hashers)
  * [.add(name, hasher)](#Hashers.add)
  * [.add(name, options)](#Hashers.add) ⇒ <code>[HasherInterface](#HasherInterface)</code>

<a name="Hashers.add"></a>
### Hashers.add(name, hasher)
**Kind**: static method of <code>[Hashers](#Hashers)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| hasher | <code>[HasherInterface](#HasherInterface)</code> | 

<a name="Hashers.add"></a>
### Hashers.add(name, options) ⇒ <code>[HasherInterface](#HasherInterface)</code>
**Kind**: static method of <code>[Hashers](#Hashers)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| options | <code>Object</code> | 

<a name="Encodes"></a>
## Encodes
Collection of encodes

**Kind**: global class  

* [Encodes](#Encodes)
  * [.add(name, encode)](#Encodes.add)
  * [.get(name, hash)](#Encodes.get) ⇒ <code>[BaseEncode](#BaseEncode)</code>

<a name="Encodes.add"></a>
### Encodes.add(name, encode)
**Kind**: static method of <code>[Encodes](#Encodes)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| encode | <code>[BaseEncode](#BaseEncode)</code> | 

<a name="Encodes.get"></a>
### Encodes.get(name, hash) ⇒ <code>[BaseEncode](#BaseEncode)</code>
**Kind**: static method of <code>[Encodes](#Encodes)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| hash | <code>[HashArray](#HashArray)</code> | 

<a name="Macs"></a>
## Macs
Collection of macs

**Kind**: global class  

* [Macs](#Macs)
  * [.add(name, mac)](#Macs.add)
  * [.get(name, key, hasher, options)](#Macs.get) ⇒ <code>[MacInterface](#MacInterface)</code>

<a name="Macs.add"></a>
### Macs.add(name, mac)
**Kind**: static method of <code>[Macs](#Macs)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| mac | <code>[BaseMac](#BaseMac)</code> | 

<a name="Macs.get"></a>
### Macs.get(name, key, hasher, options) ⇒ <code>[MacInterface](#MacInterface)</code>
**Kind**: static method of <code>[Macs](#Macs)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| key | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 
| hasher | <code>string</code> | 
| options | <code>Object</code> | 

<a name="Tools"></a>
## Tools
Helper with some methods

**Kind**: global class  

* [Tools](#Tools)
  * [.rotateLeft(x, n)](#Tools.rotateLeft) ⇒ <code>number</code>
  * [.rotateLeft(x, n)](#Tools.rotateLeft) ⇒ <code>number</code>

<a name="Tools.rotateLeft"></a>
### Tools.rotateLeft(x, n) ⇒ <code>number</code>
Rotate x to n bits left

**Kind**: static method of <code>[Tools](#Tools)</code>  

| Param | Type |
| --- | --- |
| x | <code>number</code> | 
| n | <code>number</code> | 

<a name="Tools.rotateLeft"></a>
### Tools.rotateLeft(x, n) ⇒ <code>number</code>
Rotate x to n bits right

**Kind**: static method of <code>[Tools](#Tools)</code>  

| Param | Type |
| --- | --- |
| x | <code>number</code> | 
| n | <code>number</code> | 

<a name="HashArray"></a>
## HashArray
Array of hash bytes

**Kind**: global class  
**Access:** public  
**Instanceof**: <code>Array</code>  
<a name="new_HashArray_new"></a>
### new HashArray(hash, Encodes)

| Param | Type |
| --- | --- |
| hash | <code>Array.&lt;number&gt;</code> | 
| Encodes | <code>[Encodes](#Encodes)</code> | 

<a name="Hex"></a>
## Hex ⇐ <code>[BaseEncode](#BaseEncode)</code>
Hex encode

**Kind**: global class  
**Extends:** <code>[BaseEncode](#BaseEncode)</code>  
**Implements:** <code>[EncodeInterface](#EncodeInterface)</code>  

* [Hex](#Hex) ⇐ <code>[BaseEncode](#BaseEncode)</code>
  * [new Hex(hash)](#new_Hex_new)
  * _instance_
    * [.constructor](#new_BaseEncode+constructor_new)
      * [new BaseEncode.prototype.constructor(hash)](#new_Hex+constructor_new)
  * _static_
    * [.stringify()](#Hex.stringify) ⇒ <code>string</code>

<a name="new_Hex_new"></a>
### new Hex(hash)

| Param | Type |
| --- | --- |
| hash | <code>[HashArray](#HashArray)</code> | 

<a name="new_BaseEncode+constructor_new"></a>
### hex.constructor
**Kind**: instance class of <code>[Hex](#Hex)</code>  
**Implements:** <code>[constructor](#EncodeInterface+constructor)</code>  
<a name="new_Hex+constructor_new"></a>
#### new BaseEncode.prototype.constructor(hash)

| Param | Type |
| --- | --- |
| hash | <code>[HashArray](#HashArray)</code> | 

<a name="Hex.stringify"></a>
### Hex.stringify() ⇒ <code>string</code>
**Kind**: static method of <code>[Hex](#Hex)</code>  
<a name="Md2"></a>
## Md2 ⇐ <code>[BaseHasher](#BaseHasher)</code>
Md2 hasher

**Kind**: global class  
**Extends:** <code>[BaseHasher](#BaseHasher)</code>  
**Implements:** <code>[HasherInterface](#HasherInterface)</code>  

* [Md2](#Md2) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * [new Hmac#constructor(key, hasher, options)](#new_Md2.Hmac+constructor)
  * _instance_
    * [.constructor](#Md2+constructor)
    * [.piSubst](#Md2+piSubst) : <code>Array.&lt;number&gt;</code>
    * [.unitSize](#Md2+unitSize) : <code>number</code>
    * [.hasher](#Md2.Hmac+constructor+hasher) : <code>[HasherInterface](#HasherInterface)</code>
    * [.key](#Md2.Hmac+constructor+key) : <code>Array.&lt;number&gt;</code>
    * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
    * [.state.length](#BaseHasher+state.length) : <code>number</code>
    * [.state.options](#BaseHasher+state.options) : <code>Object</code>
  * _static_
    * [.processBlock(block)](#Md2.processBlock)
    * [.finalize()](#Md2.finalize) ⇒ <code>[HashArray](#HashArray)</code>

<a name="new_Md2.Hmac+constructor"></a>
### new Hmac#constructor(key, hasher, options)

| Param | Type |
| --- | --- |
| key | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 
| hasher | <code>string</code> | 
| options | <code>Object</code> | 

<a name="Md2+constructor"></a>
### md2.constructor
**Kind**: instance class of <code>[Md2](#Md2)</code>  
**Implements:** <code>[constructor](#HasherInterface+constructor)</code>  
<a name="Md2+piSubst"></a>
### md2.piSubst : <code>Array.&lt;number&gt;</code>
Constants from Pi

**Kind**: instance property of <code>[Md2](#Md2)</code>  
**Link**: https://github.com/e-sushi/MD2-S-box-creator  
<a name="Md2+unitSize"></a>
### md2.unitSize : <code>number</code>
Size of unit = 1 byte

**Kind**: instance property of <code>[Md2](#Md2)</code>  
<a name="Md2.Hmac+constructor+hasher"></a>
### md2.hasher : <code>[HasherInterface](#HasherInterface)</code>
Hasher instance

**Kind**: instance property of <code>[Md2](#Md2)</code>  
**Properties**

| Name |
| --- |
| hasher | 

<a name="Md2.Hmac+constructor+key"></a>
### md2.key : <code>Array.&lt;number&gt;</code>
**Kind**: instance property of <code>[Md2](#Md2)</code>  
**Properties**

| Name |
| --- |
| key | 

<a name="BaseHasher+state.message"></a>
### md2.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[Md2](#Md2)</code>  
<a name="BaseHasher+state.length"></a>
### md2.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[Md2](#Md2)</code>  
<a name="BaseHasher+state.options"></a>
### md2.state.options : <code>Object</code>
**Kind**: instance property of <code>[Md2](#Md2)</code>  
<a name="Md2.processBlock"></a>
### Md2.processBlock(block)
**Kind**: static method of <code>[Md2](#Md2)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="Md2.finalize"></a>
### Md2.finalize() ⇒ <code>[HashArray](#HashArray)</code>
**Kind**: static method of <code>[Md2](#Md2)</code>  
<a name="Md4"></a>
## Md4 ⇐ <code>[BaseHasher](#BaseHasher)</code>
Md4 hasher

**Kind**: global class  
**Extends:** <code>[BaseHasher](#BaseHasher)</code>  
**Implements:** <code>[HasherInterface](#HasherInterface)</code>  

* [Md4](#Md4) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * _instance_
    * [.constructor](#Md4+constructor)
    * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
    * [.state.length](#BaseHasher+state.length) : <code>number</code>
    * [.state.options](#BaseHasher+state.options) : <code>Object</code>
  * _static_
    * [.S](#Md4.S) : <code>Array.&lt;number&gt;</code>

<a name="Md4+constructor"></a>
### md4.constructor
**Kind**: instance class of <code>[Md4](#Md4)</code>  
**Implements:** <code>[constructor](#HasherInterface+constructor)</code>  
<a name="BaseHasher+state.message"></a>
### md4.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[Md4](#Md4)</code>  
<a name="BaseHasher+state.length"></a>
### md4.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[Md4](#Md4)</code>  
<a name="BaseHasher+state.options"></a>
### md4.state.options : <code>Object</code>
**Kind**: instance property of <code>[Md4](#Md4)</code>  
<a name="Md4.S"></a>
### Md4.S : <code>Array.&lt;number&gt;</code>
Transform constants

**Kind**: static constant of <code>[Md4](#Md4)</code>  
<a name="Md5"></a>
## Md5 ⇐ <code>[BaseHasher](#BaseHasher)</code>
Md5 hasher

**Kind**: global class  
**Extends:** <code>[BaseHasher](#BaseHasher)</code>  
**Implements:** <code>[HasherInterface](#HasherInterface)</code>  

* [Md5](#Md5) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * [.constructor](#Md5+constructor)
  * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
  * [.state.length](#BaseHasher+state.length) : <code>number</code>
  * [.state.options](#BaseHasher+state.options) : <code>Object</code>

<a name="Md5+constructor"></a>
### md5.constructor
**Kind**: instance class of <code>[Md5](#Md5)</code>  
**Implements:** <code>[constructor](#HasherInterface+constructor)</code>  
<a name="BaseHasher+state.message"></a>
### md5.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[Md5](#Md5)</code>  
<a name="BaseHasher+state.length"></a>
### md5.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[Md5](#Md5)</code>  
<a name="BaseHasher+state.options"></a>
### md5.state.options : <code>Object</code>
**Kind**: instance property of <code>[Md5](#Md5)</code>  
<a name="Sha0"></a>
## Sha0 ⇐ <code>[BaseHasher](#BaseHasher)</code>
Sha0 hasher

**Kind**: global class  
**Extends:** <code>[BaseHasher](#BaseHasher)</code>  
**Implements:** <code>[HasherInterface](#HasherInterface)</code>  

* [Sha0](#Sha0) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * [.constructor](#Sha0+constructor)
  * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
  * [.state.length](#BaseHasher+state.length) : <code>number</code>
  * [.state.options](#BaseHasher+state.options) : <code>Object</code>

<a name="Sha0+constructor"></a>
### sha0.constructor
**Kind**: instance class of <code>[Sha0](#Sha0)</code>  
**Implements:** <code>[constructor](#HasherInterface+constructor)</code>  
<a name="BaseHasher+state.message"></a>
### sha0.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[Sha0](#Sha0)</code>  
<a name="BaseHasher+state.length"></a>
### sha0.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[Sha0](#Sha0)</code>  
<a name="BaseHasher+state.options"></a>
### sha0.state.options : <code>Object</code>
**Kind**: instance property of <code>[Sha0](#Sha0)</code>  
<a name="Sha1"></a>
## Sha1 ⇐ <code>[BaseHasher](#BaseHasher)</code>
Sha1 hasher

**Kind**: global class  
**Extends:** <code>[BaseHasher](#BaseHasher)</code>  
**Implements:** <code>[HasherInterface](#HasherInterface)</code>  

* [Sha1](#Sha1) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * [.constructor](#Sha1+constructor)
  * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
  * [.state.length](#BaseHasher+state.length) : <code>number</code>
  * [.state.options](#BaseHasher+state.options) : <code>Object</code>

<a name="Sha1+constructor"></a>
### sha1.constructor
**Kind**: instance class of <code>[Sha1](#Sha1)</code>  
**Implements:** <code>[constructor](#HasherInterface+constructor)</code>  
<a name="BaseHasher+state.message"></a>
### sha1.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[Sha1](#Sha1)</code>  
<a name="BaseHasher+state.length"></a>
### sha1.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[Sha1](#Sha1)</code>  
<a name="BaseHasher+state.options"></a>
### sha1.state.options : <code>Object</code>
**Kind**: instance property of <code>[Sha1](#Sha1)</code>  
<a name="Sha256"></a>
## Sha256 ⇐ <code>[BaseHasher](#BaseHasher)</code>
Sha256 hasher

**Kind**: global class  
**Extends:** <code>[BaseHasher](#BaseHasher)</code>  
**Implements:** <code>[HasherInterface](#HasherInterface)</code>  

* [Sha256](#Sha256) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * [new Sha256(name, options)](#new_Sha256_new)
  * [.constructor](#Sha256+constructor)
    * [new Sha256.prototype.constructor(name, options)](#new_Sha256+constructor_new)
  * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
  * [.state.length](#BaseHasher+state.length) : <code>number</code>
  * [.state.options](#BaseHasher+state.options) : <code>Object</code>

<a name="new_Sha256_new"></a>
### new Sha256(name, options)

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| options | <code>Object</code> | 

<a name="Sha256+constructor"></a>
### sha256.constructor
**Kind**: instance class of <code>[Sha256](#Sha256)</code>  
**Implements:** <code>[constructor](#HasherInterface+constructor)</code>  
<a name="new_Sha256+constructor_new"></a>
#### new Sha256.prototype.constructor(name, options)

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| options | <code>Object</code> | 

<a name="BaseHasher+state.message"></a>
### sha256.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[Sha256](#Sha256)</code>  
<a name="BaseHasher+state.length"></a>
### sha256.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[Sha256](#Sha256)</code>  
<a name="BaseHasher+state.options"></a>
### sha256.state.options : <code>Object</code>
**Kind**: instance property of <code>[Sha256](#Sha256)</code>  
<a name="Hmac"></a>
## Hmac ⇐ <code>[BaseMac](#BaseMac)</code>
HMAC

**Kind**: global class  
**Extends:** <code>[BaseMac](#BaseMac)</code>  
**Implements:** <code>[MacInterface](#MacInterface)</code>  

* [Hmac](#Hmac) ⇐ <code>[BaseMac](#BaseMac)</code>
  * _instance_
    * [.state.message](#BaseHasher+state.message) : <code>Array.&lt;number&gt;</code>
    * [.state.length](#BaseHasher+state.length) : <code>number</code>
    * [.state.options](#BaseHasher+state.options) : <code>Object</code>
  * _static_
    * [.update(message)](#Hmac.update) ⇒ <code>[BaseHasher](#BaseHasher)</code>
    * [.processBlock(block)](#Hmac.processBlock)
    * [.finalize()](#Hmac.finalize) ⇒ <code>[HashArray](#HashArray)</code>

<a name="BaseHasher+state.message"></a>
### hmac.state.message : <code>Array.&lt;number&gt;</code>
Unprocessed Message

**Kind**: instance property of <code>[Hmac](#Hmac)</code>  
<a name="BaseHasher+state.length"></a>
### hmac.state.length : <code>number</code>
Length of message

**Kind**: instance property of <code>[Hmac](#Hmac)</code>  
<a name="BaseHasher+state.options"></a>
### hmac.state.options : <code>Object</code>
**Kind**: instance property of <code>[Hmac](#Hmac)</code>  
<a name="Hmac.update"></a>
### Hmac.update(message) ⇒ <code>[BaseHasher](#BaseHasher)</code>
Update message

**Kind**: static method of <code>[Hmac](#Hmac)</code>  

| Param | Type |
| --- | --- |
| message | <code>string</code> &#124; <code>Array.&lt;number&gt;</code> | 

<a name="Hmac.processBlock"></a>
### Hmac.processBlock(block)
**Kind**: static method of <code>[Hmac](#Hmac)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="Hmac.finalize"></a>
### Hmac.finalize() ⇒ <code>[HashArray](#HashArray)</code>
**Kind**: static method of <code>[Hmac](#Hmac)</code>  
