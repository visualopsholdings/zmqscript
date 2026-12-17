# zmqscript

ZMQ script caller.

## build and test

```
cmake -S . -B build
cmake --build build
ctest --test-dir build
```

## Commands

### Reload command scripts

```
{ "relaod": true }
```

### Run a script

```
{ 
  "name": "name of command",
  "args": {
    "arg1": "the first arg",
    "arg2": "the second arg"
  }
}
```

## depends on

### Dict
https://github.com/visualopsholdings/dict

### Flo

https://github.com/visualopsholdings/flo

### Dates

https://github.com/visualopsholdings/dates
