### v0.9, 
#### One of the methods can handle multiple properties in one call. 
- The name parameter of the addProperty method can be a list, set, or tuple of property names. If so, the addProperty method will add each of them as a property, using the same values for the other parameters. 

### v1.0
#### The same will be true for the propdoc and propobj methods as well. 
#### The addProperty method will accept a dictionary for the name parameter. 
- It will use the keys for the property names to be added, and each key's value as the initial value to pass to the setter at property creation time.
#### Old code that also stored the value of the property called `propname` as a class attribute called `_propname` will be removed.  