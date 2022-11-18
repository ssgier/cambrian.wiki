This page describes the protocol that has to be implemented by the objective function program. It is designed to be simple:

- The last command line argument passed to the objective function program contains the parameters in form of a JSON. The JSON encodes a value from the parameter space.
  
- The objective function program maps this JSON to its internal parameter representation.
  
- It can then decide whether to accept or reject the parameter instance.
  
  - To reject the parameters, the program must print the following on the standard output: `{}`
    
  - To accept the parameters, the program computes the objective function value and then prints it in the following format on the standard output: `{"objFuncVal":0.1234}`
    

##### Example:

This is how a manual invocation of a conforming objective function program in the terminal emulator might look like:

```
$ python obj_func.py '{"x":1.0,"y":1.0}'
{"objFuncVal": 2.0}
```

This is how the implementation of the objective function, obj_func.py, might look like:
```
import sys
import json

data = json.loads(sys.argv[1])
x = data['x']
y = data['y']

result = {
    "objFuncVal": x * x + y * y
}

print(json.dumps(result))
```