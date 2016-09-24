## Hash#slice vs Hash#except 

```
- slice  => ONLY
- except => EXCEPT
```

## Hash#fetch vs Hash#delete

```
hash.fetch(:some_key) { [] }   # Returns the value or default value
hash.delete(:some_key) { [] }  # Returns the value or default value
```