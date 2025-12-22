## **Variables in python code (main)**

Inside a Python Node, variables can be accessed after creating input map:
```
input\_value \= variables.my\_variable
```
Variables from input map can be used as arguments inside main()

```
def main(input_value):
    name = input_value
    return {"result": f"Hello, {name}!"}
```