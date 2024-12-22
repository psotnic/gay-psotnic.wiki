## Confguration
| Option  | Description |
| ------------- | ------------- |
| sasl-mechanism| 0 - disabled<br>1 - PLAIN<br>2 - EXTERNAL<br>3 - SCRAM-SHA-1<br>4 - SCRAM SHA-256<br>5 - SCRAM-SHA-512 |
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