## The module consists of one function. 

### When invoked, the function defines a class, creates an instance of that class, and returns the instance.
The class defines methods. 

The structure of the module is unusual and deep.

### The module's structure, condensed without **`():`**, the details of the parameters and returns, or other lines of code:
<pre>
def PropertyShopFactory 
    class PropertyShop 
       def addProperty 
           def pgetter  
           def psetter 
           def pdeleter
           setattr (cls,name, property( fget=pgetter, fset=psetter, fdel=pdeleter, doc=doc) )
       def inventory       
       def propdoc 
       def empty
       def recalculate                   
       def propobj
       def makealias
    return PropertyShop() # returns an instance of the class.
</pre>

### Every call to the `PropertyShopFactory` function produces a new instance of a class newly defined by the function. 
Each unique `PropertyShop` class has its own objectID and namespace for properties. This lets different parts of a program create and independently use their own totally independent PropertyShop.

### Similarly, the `addProperty` method defines and customizes new unique setter, getter, deleter, and docstring methods for each new property. 
The method creates, in the class, a property which refers uniquely to them. No other property points to these same function instances.

### Your code must use the PropertyShop instance, not the class. 
`ps=PropertyShopFactory()` sets `ps` to the instance. Your code sets ( `ps.x=12` ) and gets ( `y=ps.x` ) through the instance, not the class.

- **Warning**: Code such as **`ps.__class__.x=12`** or **`y=type(ps).x`**  does **not** invoke the setter or the getter.


### Where a property's value is stored: 
- A common convention for properties is to store the internal value of a property named **`foobar`** in a class attribute named **`_foobar`**. Both are attributes in the class containing the property.

  -- Instead, this module stores the property's value as an attribute, **`_pvalue`** of the property's getter function, **`pgetter`**.  These names can safely be the same for all PropertyShop properties because each property has its own unique instances of its getter, setter, and deleter functions.

### Handling multiple properties:

One of the methods can handle multiple properties in one call. The name parameter of the addProperty method can be a list, set, or tuple of property names. If so, the addProperty method will add each of them as a property, using the same values for the other parameters. In version 1.0, the same will be true for the propdoc and propobj methods as well. Also, in version 1.0, the addProperty method will accept a dictionary for the name parameter. It will use the keys for the property names to be added, and each key's value as the initial value to pass to the setter at property creation time.