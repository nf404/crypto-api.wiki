## Classes
<dl>
<dt><a href="#CryptoApi">CryptoApi</a></dt>
<dd><p>Main class</p>
</dd>
<dt><a href="#BaseHasher">BaseHasher</a></dt>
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
</dl>
## Members
<dl>
<dt><a href="#name">name</a> : <code>string</code></dt>
<dd><p>Hasher name</p>
</dd>
<dt><a href="#message">message</a> : <code>Array.&lt;number&gt;</code></dt>
<dd><p>Message</p>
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
    * [.finalize()](#HasherInterface.finalize) ⇒ <code>[HashArray](#HashArray)</code>

<a name="HasherInterface+constructor"></a>
### hasherInterface.constructor
**Kind**: instance class of <code>[HasherInterface](#HasherInterface)</code>  
<a name="HasherInterface.processBlock"></a>
### HasherInterface.processBlock(block)
Process one block

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="HasherInterface.finalize"></a>
### HasherInterface.finalize() ⇒ <code>[HashArray](#HashArray)</code>
Finalize hash computing

**Kind**: static method of <code>[HasherInterface](#HasherInterface)</code>  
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
  * [.Hashers](#CryptoApi.Hashers) : <code>[Hashers](#Hashers)</code>
  * [.Encodes](#CryptoApi.Encodes) : <code>[Encodes](#Encodes)</code>
  * [.Tools](#CryptoApi.Tools) : <code>[Tools](#Tools)</code>
  * [.BaseHasher](#CryptoApi.BaseHasher) : <code>[BaseHasher](#BaseHasher)</code>
  * [.BaseEncode](#CryptoApi.BaseEncode) : <code>[BaseEncode](#BaseEncode)</code>
  * [.hash(algo, message, options)](#CryptoApi.hash) ⇒ <code>[HashArray](#HashArray)</code>
  * [.hasher(algo, options)](#CryptoApi.hasher) ⇒ <code>[BaseHasher](#BaseHasher)</code>
  * [.hashArray(hash)](#CryptoApi.hashArray) ⇒ <code>[HashArray](#HashArray)</code>

<a name="CryptoApi.Hashers"></a>
### CryptoApi.Hashers : <code>[Hashers](#Hashers)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.Encodes"></a>
### CryptoApi.Encodes : <code>[Encodes](#Encodes)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.Tools"></a>
### CryptoApi.Tools : <code>[Tools](#Tools)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.BaseHasher"></a>
### CryptoApi.BaseHasher : <code>[BaseHasher](#BaseHasher)</code>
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
### CryptoApi.hasher(algo, options) ⇒ <code>[BaseHasher](#BaseHasher)</code>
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

<a name="BaseHasher"></a>
## BaseHasher
**Kind**: global class  
**Access:** public  

* [BaseHasher](#BaseHasher)
  * [new BaseHasher(name, options)](#new_BaseHasher_new)
  * [.length](#BaseHasher.length) : <code>number</code>
  * [.state](#BaseHasher.state) : <code>Object</code>
  * [.unitSize](#BaseHasher.unitSize) : <code>number</code>
  * [.unitOrder](#BaseHasher.unitOrder) : <code>number</code>
  * [.blockSize](#BaseHasher.blockSize) : <code>number</code>
  * [.processBlock(block)](#BaseHasher.processBlock)
  * [.finalize()](#BaseHasher.finalize) ⇒ <code>[HashArray](#HashArray)</code>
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

<a name="BaseHasher.length"></a>
### BaseHasher.length : <code>number</code>
Length of message

**Kind**: static property of <code>[BaseHasher](#BaseHasher)</code>  
<a name="BaseHasher.state"></a>
### BaseHasher.state : <code>Object</code>
All algorithm variables that changed during process

**Kind**: static property of <code>[BaseHasher](#BaseHasher)</code>  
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
<a name="BaseHasher.processBlock"></a>
### BaseHasher.processBlock(block)
Process ready block

**Kind**: static method of <code>[BaseHasher](#BaseHasher)</code>  

| Param | Type |
| --- | --- |
| block | <code>Array.&lt;number&gt;</code> | 

<a name="BaseHasher.finalize"></a>
### BaseHasher.finalize() ⇒ <code>[HashArray](#HashArray)</code>
Process last block and return hash

**Kind**: static method of <code>[BaseHasher](#BaseHasher)</code>  
**Returns**: <code>[HashArray](#HashArray)</code> - hash  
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
  * [.hashers](#Hashers.hashers) : <code>Object</code>
  * [.add(name, hasher)](#Hashers.add)
  * [.add(name, options)](#Hashers.add) ⇒ <code>[HasherInterface](#HasherInterface)</code>

<a name="Hashers.hashers"></a>
### Hashers.hashers : <code>Object</code>
**Kind**: static property of <code>[Hashers](#Hashers)</code>  
<a name="Hashers.add"></a>
### Hashers.add(name, hasher)
**Kind**: static method of <code>[Hashers](#Hashers)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| hasher | <code>[BaseHasher](#BaseHasher)</code> | 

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
  * _instance_
    * [.constructor](#Md2+constructor)
    * [.piSubst](#Md2+piSubst) : <code>Array.&lt;number&gt;</code>
    * [.unitSize](#Md2+unitSize) : <code>number</code>
  * _static_
    * [.state.hash](#Md2.state.hash) : <code>Array.&lt;number&gt;</code>
    * [.state.checksum](#Md2.state.checksum) : <code>Array.&lt;number&gt;</code>
    * [.processBlock(block)](#Md2.processBlock)
    * [.finalize()](#Md2.finalize) ⇒ <code>[HashArray](#HashArray)</code>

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
<a name="Md2.state.hash"></a>
### Md2.state.hash : <code>Array.&lt;number&gt;</code>
Hash state

**Kind**: static property of <code>[Md2](#Md2)</code>  
<a name="Md2.state.checksum"></a>
### Md2.state.checksum : <code>Array.&lt;number&gt;</code>
Checksum

**Kind**: static property of <code>[Md2](#Md2)</code>  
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

* [Md4](#Md4) ⇐ <code>[BaseHasher](#BaseHasher)</code>
  * [.state](#Md4.state) : <code>Object</code>
    * [.hash](#Md4.state.hash) : <code>Array.&lt;number&gt;</code>
  * [.S](#Md4.S) : <code>Array.&lt;number&gt;</code>

<a name="Md4.state"></a>
### Md4.state : <code>Object</code>
**Kind**: static property of <code>[Md4](#Md4)</code>  
<a name="Md4.state.hash"></a>
#### state.hash : <code>Array.&lt;number&gt;</code>
Hash state

**Kind**: static property of <code>[state](#Md4.state)</code>  
<a name="Md4.S"></a>
### Md4.S : <code>Array.&lt;number&gt;</code>
Transform constants

**Kind**: static constant of <code>[Md4](#Md4)</code>  
<a name="name"></a>
## name : <code>string</code>
Hasher name

**Kind**: global variable  
<a name="message"></a>
## message : <code>Array.&lt;number&gt;</code>
Message

**Kind**: global variable  
