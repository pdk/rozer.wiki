Welcome to the rozer wiki!

### Operators/Precedence

(lowest to highest)

```
: , []                   LR map entries
:= += == != <= >= < >    LR
|| &&                    LR
!                        unary
+ -                      LR
* / %                    LR
f()                      function invocation
.                        RL member selection
()                       grouping

[ "a": "alpha", "b": "beta" ]

```

 