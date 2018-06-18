## HASH Functions
### `SHA256`
SHA256 Hash Function.  

**Function** : `.cryptoq.sha256 `  

**Syntax**:  `.cryptoq.sha256[string] -> hashed hex value   `

**Example**: ` q) .cryptoq.sha256["sha256"]   `  
output - 0x5d5b09f6dcb2d53a5fffc60c4ac0d55fabdf556069d6631545f42aa6e3500f2e  

### `SHA512`
SHA512 Hash Function.  

**Function** : `.cryptoq.sha512 `  

**Syntax**:  `.cryptoq.sha512[string] -> hashed hex value   `

**Example**: ` q) .cryptoq.sha512["sha512"]   `  
output - 0x1f9720f871674c18e5fecff61d92c1355cd4bfac25699fb7ddfe7717c9669b4d085193982402156122dfaa706885fd64741704649795c65b2a5bdec40347e28a

### `SHA224`
SHA224 Hash Function.  

**Function** : `.cryptoq.sha224 `  

**Syntax**:  `.cryptoq.sha224[string] -> hashed hex value   `

**Example**: ` q) .cryptoq.sha224["sha224"]   `  
output - 0x0c09da79784db99e87994ae6a7e0d87fdfcd1913f5d45d0b1c3ed975

### `SHA384`
SHA384 Hash Function.  

**Function** : `.cryptoq.sha384 `  

**Syntax**:  `.cryptoq.sha384[string] -> hashed hex value   `

**Example**: ` q) .cryptoq.sha384["sha384"]   `  
output - 0x7ce49e4dcba0ff9b73658f077b077d852e30405d1e2890f9b80e7fac4970bb405f6dfcf1ebc1642019f05a818e59d218

## HMAC Functions
### `SHA256 HMAC`
SHA256 HMAC Function.   
   
**Function** : `.cryptoq.hmac_sha256 `    

**Syntax**:  `.cryptoq.hmac_sha256[Key;Msg] -> hashed hex value   `  
Key and Msg both are strings.

**Example**: ` q) .cryptoq.hmac_sha256["key";"sha256"]   `  
output - 0x03a3d59e25cbbc43ee3efe3517163d248f03f83b26146a79200ebc11e947e0a5

### `SHA512 HMAC`
SHA512 HMAC Function.   
   
**Function** : `.cryptoq.hmac_sha512 `    

**Syntax**:  `.cryptoq.hmac_sha512[Key;Msg] -> hashed hex value   `  
Key and Msg both are strings.

**Example**: ` q) .cryptoq.hmac_sha512["key";"sha512"]   `  
output - 0xebfc45ad807a32cc1f17fcbf4003d83e8127242aca3f156e5de3a6a0b5dcbce0aad91d349ec7f13d5f3c32dbb95b9c925c30b9a522412d147e0b0505715d6891

### `MD5 HMAC`
MD5 HMAC Function.   
   
**Function** : `.cryptoq.hmac_md5 `    

**Syntax**:  `.cryptoq.hmac_md5[Key;Msg] -> hashed hex value   `  
Key and Msg both are strings.

**Example**: ` q) .cryptoq.hmac_md5["key";"md5"]   `  
output - 0x3710c1151691936d1de2b8fa3a76f083

### `HMAC`
General HMAC Function which accepts hash algorithm as input.   
   
**Function** : `.cryptoq.hmac `    

**Syntax**:  `.cryptoq.hmac[Key;Msg;HashFunction;BlockSize] -> hashed hex value   `  
Key and Msg both are strings. Hashfuntion is a function. BlockSize is an integer.  
BlockSize should confirm the hash function block size requirement else it will produce wrong result or error.
For example md5 hmac requires 512 block size.  


**Example**:  MD5 HMAC using general HMAC function   
` q) .cryptoq.hmac["key";"md5";md5;512]   `  
output - 0x3710c1151691936d1de2b8fa3a76f083  

output of this function is same as .cryptoq.hmac_md5["key";"md5"]