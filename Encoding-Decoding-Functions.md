## Encoding Functions
### `Base64 Encode`

**Function** : `.cryptoq.b64_encode `  

**Syntax**:  `.cryptoq.b64_encode[string] -> encoded string   `

**Example**: ` q) .cryptoq.b64_encode["encode-me"]   `  
output - "ZW5jb2RlLW1l"

## Decoding Functions
### `Base64 Decode`

**Function** : `.cryptoq.b64_decode `  

**Syntax**:  `.cryptoq.b64_decode[string] -> decoded string   `

**Example**: ` q) .cryptoq.b64_decode["ZW5jb2RlLW1l"]   `  
output - "encode-me"