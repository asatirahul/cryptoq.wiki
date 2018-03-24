## HASH Functions
***
### `SHA256`
SHA256 Hash Function.  

**Function** : `.cryptoq.sha256 `  

**Syntax**:  `.cryptoq.sha256[string] -> hashed hex value   `

**Example**: ` q) .cryptoq.sha256["sha256"]   `  
output - 0x5d5b09f6dcb2d53a5fffc60c4ac0d55fabdf556069d6631545f42aa6e3500f2e  

## HMAC Functions
### `SHA256 HMAC`
SHA256 HMAC Function.   
   
**Function** : `.cryptoq.hmac_sha256 `    

**Syntax**:  `.cryptoq.hmac_sha256[Key;Msg] -> hashed hex value   `  
Key and Msg both are string.

**Example**: ` q) .cryptoq.hmac_sha256["key";"sha256"]   `  
output - 0x03a3d59e25cbbc43ee3efe3517163d248f03f83b26146a79200ebc11e947e0a5

### `MD5 HMAC`
MD5 HMAC Function.   
   
**Function** : `.cryptoq.hmac_md5 `    

**Syntax**:  `.cryptoq.hmac_md5[Key;Msg] -> hashed hex value   `  
Key and Msg both are string.

**Example**: ` q) .cryptoq.hmac_md5["key";"md5"]   `  
output - 0x3710c1151691936d1de2b8fa3a76f083