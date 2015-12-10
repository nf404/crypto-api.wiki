## Classes
<dl>
<dt><a href="#CryptoApi">CryptoApi</a></dt>
<dd><p>Main class</p>
</dd>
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
<dt><a href="#Md2">Md2</a> ⇐ <code>HasherInterface</code></dt>
<dd><p>Md2 hasher</p>
</dd>
<dt><a href="#Md4">Md4</a> ⇐ <code>HasherInterface</code></dt>
<dd><p>Md4 hasher</p>
</dd>
</dl>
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
  * _instance_
    * [.HasherInterface](#CryptoApi+HasherInterface)
      * [new HasherInterface(name, options)](#new_CryptoApi+HasherInterface_new)
  * _static_
    * [.Hashers](#CryptoApi.Hashers) : <code>[Hashers](#Hashers)</code>
    * [.Encodes](#CryptoApi.Encodes) : <code>[Encodes](#Encodes)</code>
    * [.Tools](#CryptoApi.Tools) : <code>[Tools](#Tools)</code>
    * [.BaseEncode](#CryptoApi.BaseEncode) : <code>[BaseEncode](#BaseEncode)</code>
    * [.hash(algo, message, options)](#CryptoApi.hash) ⇒ <code>[HashArray](#HashArray)</code>
    * [.hasher(algo, options)](#CryptoApi.hasher) ⇒ <code>HasherInterface</code>
    * [.hashArray(hash)](#CryptoApi.hashArray) ⇒ <code>[HashArray](#HashArray)</code>

<a name="CryptoApi+HasherInterface"></a>
### cryptoApi.HasherInterface
**Kind**: instance class of <code>[CryptoApi](#CryptoApi)</code>  
<a name="new_CryptoApi+HasherInterface_new"></a>
#### new HasherInterface(name, options)

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| options | <code>Object</code> | 

<a name="CryptoApi.Hashers"></a>
### CryptoApi.Hashers : <code>[Hashers](#Hashers)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.Encodes"></a>
### CryptoApi.Encodes : <code>[Encodes](#Encodes)</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.Tools"></a>
### CryptoApi.Tools : <code>[Tools](#Tools)</code>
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
### CryptoApi.hasher(algo, options) ⇒ <code>HasherInterface</code>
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

<a name="BaseEncode"></a>
## BaseEncode
Encode HashArray

**Kind**: global class  

* [BaseEncode](#BaseEncode)
  * [new BaseEncode(hash)](#new_BaseEncode_new)
  * _instance_
    * [.constructor](#BaseEncode+constructor)
      * [new BaseEncode.prototype.constructor(hash)](#new_BaseEncode+constructor_new)
      * [.hash](#BaseEncode+constructor+hash) : <code>[HashArray](#HashArray)</code>
  * _static_
    * [.stringify()](#BaseEncode.stringify) ⇒ <code>string</code>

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

<a name="BaseEncode.stringify"></a>
### BaseEncode.stringify() ⇒ <code>string</code>
Stringify hash

**Kind**: static method of <code>[BaseEncode](#BaseEncode)</code>  
<a name="Hashers"></a>
## Hashers
Collection of hashers

**Kind**: global class  

* [Hashers](#Hashers)
  * [.hashers](#Hashers.hashers) : <code>Object</code>
  * [.add(name, hasher)](#Hashers.add)
  * [.add(name, options)](#Hashers.add) ⇒ <code>HasherInterface</code>

<a name="Hashers.hashers"></a>
### Hashers.hashers : <code>Object</code>
**Kind**: static property of <code>[Hashers](#Hashers)</code>  
<a name="Hashers.add"></a>
### Hashers.add(name, hasher)
**Kind**: static method of <code>[Hashers](#Hashers)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| hasher | <code>HasherInterface</code> | 

<a name="Hashers.add"></a>
### Hashers.add(name, options) ⇒ <code>HasherInterface</code>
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
  * [.encodes](#Encodes.encodes) : <code>Object</code>
  * [.add(name, encode)](#Encodes.add)
  * [.get(name, hash)](#Encodes.get) ⇒ <code>[BaseEncode](#BaseEncode)</code>

<a name="Encodes.encodes"></a>
### Encodes.encodes : <code>Object</code>
**Kind**: static property of <code>[Encodes](#Encodes)</code>  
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
## Md2 ⇐ <code>HasherInterface</code>
Md2 hasher

**Kind**: global class  
**Extends:** <code>HasherInterface</code>  

* [Md2](#Md2) ⇐ <code>HasherInterface</code>
  * _instance_
    * [.piSubst](#Md2+piSubst) : <code>Array.&lt;number&gt;</code>
    * [.unitSize](#Md2+unitSize) : <code>number</code>
  * _static_
    * [.state.hash](#Md2.state.hash) : <code>Array.&lt;number&gt;</code>
    * [.state.checksum](#Md2.state.checksum) : <code>Array.&lt;number&gt;</code>
    * [.processBlock(block)](#Md2.processBlock)
    * [.finalize()](#Md2.finalize)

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
### Md2.finalize()
**Kind**: static method of <code>[Md2](#Md2)</code>  
<a name="Md4"></a>
## Md4 ⇐ <code>HasherInterface</code>
Md4 hasher

**Kind**: global class  
**Extends:** <code>HasherInterface</code>  

* [Md4](#Md4) ⇐ <code>HasherInterface</code>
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
