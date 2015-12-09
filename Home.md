## Classes
<dl>
<dt><a href="#CryptoApi">CryptoApi</a></dt>
<dd><p>Main class</p>
</dd>
<dt><a href="#HashArray">HashArray</a></dt>
<dd><p>Array of hash bytes</p>
</dd>
<dt><a href="#Md2">Md2</a> ⇐ <code>HasherInterface</code></dt>
<dd><p>Md2 hasher</p>
</dd>
</dl>
<a name="CryptoApi"></a>
## CryptoApi
Main class

**Kind**: global class  
**Access:** public  

* [CryptoApi](#CryptoApi)
  * [new HasherInterface(name, options)](#new_CryptoApi.HasherInterface)
  * [.Hashers](#CryptoApi.Hashers) : <code>Hashers</code>
  * [.Encodes](#CryptoApi.Encodes) : <code>Encodes</code>
  * [.Tools](#CryptoApi.Tools) : <code>Tools</code>
  * [.EncodeInterface](#CryptoApi.EncodeInterface) : <code>EncodeInterface</code>
  * [.hash(algo, message, options)](#CryptoApi.hash) ⇒ <code>[HashArray](#HashArray)</code>
  * [.hasher(algo, options)](#CryptoApi.hasher) ⇒ <code>HasherInterface</code>
  * [.hashArray(hash)](#CryptoApi.hashArray) ⇒ <code>[HashArray](#HashArray)</code>

<a name="new_CryptoApi.HasherInterface"></a>
### new HasherInterface(name, options)

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| options | <code>Object</code> | 

<a name="CryptoApi.Hashers"></a>
### CryptoApi.Hashers : <code>Hashers</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.Encodes"></a>
### CryptoApi.Encodes : <code>Encodes</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.Tools"></a>
### CryptoApi.Tools : <code>Tools</code>
**Kind**: static property of <code>[CryptoApi](#CryptoApi)</code>  
<a name="CryptoApi.EncodeInterface"></a>
### CryptoApi.EncodeInterface : <code>EncodeInterface</code>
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

<a name="HashArray"></a>
## HashArray
Array of hash bytes

**Kind**: global class  
**Instanceof**: <code>Array</code>  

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
<a name="Md2"></a>
## Md2 ⇐ <code>HasherInterface</code>
Md2 hasher

**Kind**: global class  
**Extends:** <code>HasherInterface</code>  

* [Md2](#Md2) ⇐ <code>HasherInterface</code>
  * [.state](#Md2.state) : <code>Object</code>
    * [.hash](#Md2.state.hash) : <code>Array.&lt;number&gt;</code>
    * [.checksum](#Md2.state.checksum) : <code>Array.&lt;number&gt;</code>
  * [.piSubst](#Md2.piSubst) : <code>Array.&lt;number&gt;</code>
  * [.unitSize](#Md2.unitSize) : <code>number</code>
  * [.processBlock(block)](#Md2.processBlock)
  * [.finalize()](#Md2.finalize)

<a name="Md2.state"></a>
### Md2.state : <code>Object</code>
**Kind**: static property of <code>[Md2](#Md2)</code>  

* [.state](#Md2.state) : <code>Object</code>
  * [.hash](#Md2.state.hash) : <code>Array.&lt;number&gt;</code>
  * [.checksum](#Md2.state.checksum) : <code>Array.&lt;number&gt;</code>

<a name="Md2.state.hash"></a>
#### state.hash : <code>Array.&lt;number&gt;</code>
Hash state

**Kind**: static property of <code>[state](#Md2.state)</code>  
<a name="Md2.state.checksum"></a>
#### state.checksum : <code>Array.&lt;number&gt;</code>
Checksum

**Kind**: static property of <code>[state](#Md2.state)</code>  
<a name="Md2.piSubst"></a>
### Md2.piSubst : <code>Array.&lt;number&gt;</code>
Constants from Pi

**Kind**: static property of <code>[Md2](#Md2)</code>  
**Link**: https://github.com/e-sushi/MD2-S-box-creator  
<a name="Md2.unitSize"></a>
### Md2.unitSize : <code>number</code>
Size of unit = 1 byte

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
