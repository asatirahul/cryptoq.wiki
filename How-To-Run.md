### How to use Binary operations
***
File for binary operations is cryptoq_binary.q . It has no dependency on other file so just load this file and you can start using functions inside its namespace.

### How to use Cryptographic Functions
***
File for cryptographic functions is cryptoq.q . Code in this file uses binary operations and hence has dependency on file cryptoq_binary.q .    

That file is not loaded internally by this file so please make sure that you load Q file for binary operations first and then load this file. After that you can start using functions inside its namespace.  

Functions List on page: [Cryptographic Funtions](https://github.com/asatirahul/cryptoq/wiki/Cryptographic-Functions)