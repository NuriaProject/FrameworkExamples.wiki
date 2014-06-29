Nuria::LuaRuntime will create a table called 'Nuria' as global upon creation to export some LuaRuntime specific functions.

### Lua API
Please note that by default it is assumed that exposed function are member methods, meaning they're called with a 'self' argument. You can also expose static methods by using annotations, see below.

The value for 'self' as passed to methods is the object which was returned by Nuria.class() or Nuria.extend().

##### Nuria.class(*implementation*:Table, *name*:String):Object
Takes a table which contains the implementation of the class and a name and returns a UserData object. The implementation table is scanned and all fields, whose keys are non-empty strings not beginning with a underscore ("_"), are exposed through the internally created Nuria::MetaObject. Fields of type function are treated as member methods, else they become readable and writable fields accessible through Nuria::MetaField.

##### Nuria.extend(*implementation*:Table, *parent*:Object, *name*:String):Object
Works the same like *Nuria.class*, but takes a object as *parent*, meaning the implementation table will extend, in C++ terms sub-class, the parent class. To override a method, simply define a function with the same name in the implementation table.

**Note:** This method will take ownership of *parent*. You should not use it afterwards outside the class implementation.

### MetaObject features through Lua
When traversing the implementation table of *Nuria.class* and *Nuria.extend*, fields with a string key beginning with two underscore characters ("__") with a table as value are treated as directives to the runtime. For this to work you need to **append** the name of the field you're refering to after the two underscores, so if you want to define directives for the field ````foo````, you'd write ````__foo = {}````. Inside this table you can use the following fields to modify the behaviour of the field. (Format is 'name = type:allowedFor', where 'name' is the key you'd write, 'type' is the expected LUA type and 'allowedFor' is 'function' or 'field')

#### annotations = table:function/field
Defines a table which will be exposed as MetaObject annotation for this function or field.

#### verifier = function:function/field
Defines a function which is called before the refered to function is called. If this verifier returns *false*, the call will fail and the refered function is never called. Any other result will lead to a call. The arguments passed to the verifier are exactly the same as which are passed to the refered to method.
If applied to a field, the setter is called will only be called if the verifier was sucessful, like for functions. This works for manually written setters as well as those without.

#### name = string:function
Defines the C++-esque name of the function, allowing to overload methods or define which overload should be overriden. The format of the value string is similar to C++ prototypes: "return-type name (argument-type argument-name, ...)" Where types may be classes or lua types (The latter are translated to C++ types). Please note that references are to be omitted in types. When overriding a specific method, all types must be equal to the C++ method.

Example, to overload the C++ method "void foo (const QString &str)" you'd write:
````
__foo = { name = "void foo(string str)" }
foo: function(str) ... end
````

#### static = boolean:function
If the value is *true*, this function will be marked as static method. Static methods don't get passed the 'self' argument. If a verifier is defined for this function, it won't get one either.

#### type = string:field
Defines the type of the field. Defaults to "QVariant". The value can be a C++ type or a LUA type.

#### getter = function:field
Defines the getter function for this field. This function will be called whenever it is read through the meta system.

#### setter = function or *false*:field
Defines the setter function for this field. This function is called whenever it is written to through the meta system. If the value is not a function but the boolean value *false*, the field will be marked as read-only.