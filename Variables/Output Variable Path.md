## **Output Variable Path**

If your node **returns a result**, you can store that result in a new variable using this field.

Example:

* You write Python code that returns a value like:

```
return {"result": greeting}
```

* In **Output Variable Path**, you type:

```
variables.my_result
```

Now, a new variable with path **variables.`my_result.result`** will be available for the next nodes.

More about nodes here: [Nodes](<../wiki/About-Nodes>)