Welcome to the PropertyShop wiki!

PropertyShop is a python module which makes it trivial to create python properties, without a lot of verbose code for each one, or you having to create an object oriented class and instance to contain and access your properties. The module does all that for you.

You remain empowered to specify customizations for each property's setter and getter. That lets you make your properties behave the way you want.

Just a quick example:
```python
from PropertyShop import PropertyShopFactory

ps=PropertyShopFactory() # create a Property Shop

ps.addProperty("z")      # create a trivial minimal property, used as ps.z

# create properties a and b within ps. Initialize them to 0. 
# Customize their setters, so they are always cast to float, 
# Customize their getters so they are reported out as string.
ps.addProperty(["a","b"],0,sc=float,gc=str) 

# Create a property which is the product of ps.a * ps.b and is recalculated by ps.recalculate(), or whenever assigned a value. 
# It is like a manually recalculated spreadsheet cell.
ps.addProperty("c",0,sc=lambda x:float(ps.a)*float(ps.b),gc=str,recalc=True,doc="ps.c = ps.a*ps.b")

# create a property which is the product of ps.a * ps.b and is automatically recalculated whenever retrieved.
ps.addProperty("d",0,gc=lambda x:float(ps.a)*float(ps.b),doc="ps.c = ps.a*ps.b")

ps.b=3.141592654   # set properties
ps.a=2.718281828

print([ps.a, ps.b,ps.c, ps.d]) # get properties

for item in ps.inventory(): print(item) # print the inventory of properties in this Property Shop

# recalculate the properties specified with recalc=True, such as ps.c
ps.recalculate()    
  
print(ps.a,ps.b,ps.c, ps.d) # print their values

# get the object id of the property ps.c
objidpsc=ps.propobj("c") 

# ps.x will be an alias for ps.c (not a copy), with the same recalculation characteristics.
ps.makealias("c",ps,"x") 

# print the docstring for ps.c
print(ps.propdoc("c") )

del ps.b    # delete a property

ps.empty()  # delete all properties in ps
```
