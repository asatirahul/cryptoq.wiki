## Encoding Functions
### `Base64 Encode`
**==>For Strings<==**

**Function** : `.cryptoq.b64_encode `  

**Syntax**:  `.cryptoq.b64_encode[string] -> encoded string   `

**Example**: ` q) .cryptoq.b64_encode["encode-me"]   `  
output - "ZW5jb2RlLW1l"

### `Base64 Json Encode`
Convert input to json first and then encode it.

**Used for encoding-decoding of data structures like dictionay, list.**

**Function** : `.cryptoq.b64_json_encode `  

**Syntax**:  `.cryptoq.b64_json_encode[string] -> encoded string   `

**Example**: ` q) .cryptoq.b64_json_encode["ab"! 1 2]   `  
output - "eyJhIjoxLCJiIjoyfQ=="

## Decoding Functions
### `Base64 Decode`
**==>For Strings<==**

**Function** : `.cryptoq.b64_decode `  

**Syntax**:  `.cryptoq.b64_decode[string] -> decoded string   `

**Example**: ` q) .cryptoq.b64_decode["ZW5jb2RlLW1l"]   `  
output - "encode-me"

### `Base64 Json Decode`
Accepts encoded Json structure and returns parsed data from original Json data.

**Used for encoding-decoding of data structures like dictionay, list.**

**Function** : `.cryptoq.b64_json_decode `  

**Syntax**:  `.cryptoq.b64_json_decode[string] -> decoded-parsed data structure    `

**Example**: ` q) .cryptoq.b64_json_decode["eyJhIjoxLCJiIjoyfQ=="]   `  
output - dict - "ab"!1 2 