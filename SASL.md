## Confguration
| Option  | Description |
| ------------- | ------------- |
| sasl-mechanism| <ul><li>0 - disabled</li><li>1 - PLAIN</li><li>2 - EXTERNAL</li><li>3 - SCRAM-SHA-1</li><li>4 - SCRAM SHA-256</li><li>5 - SCRAM-SHA-512</li>  |
| sasl-username  | Your login ID  |
| sasl-password | Your password |

## Example
```
.bc <bot> cfg sasl-mechanism 1
.bc <bot> cfg sasl-username patrick
.bc <bot> cfg sasl-password password123
.bc <bot> cfg +server ipv4:dev.ircnet.ca 6667
.bc <bot> cfg-save
```