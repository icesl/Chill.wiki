#Add an Input
The general definition of a new input is as following:

```lua
var = input('var name', 'var_type', args)
```

The **args** parameter depends on the 'var_type', they can all be given either per value or with a string.
For more information about the parameters, see [Node Inputs](../Node-Inputs).

> Note: There is an other type of input that cannot be linked, it is used exactly like `input()` but is called **data**.
> ```lua
> var = data('var name', 'var_type', args)
> ```