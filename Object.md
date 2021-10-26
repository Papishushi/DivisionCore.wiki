## `template <typename T> class Object`
> namespace `DivisionCore::Core`

Base class for all objects Division can reference. Object<T> is the base class of all built-in Division objects. Is a generic class so is able to upcast it's static methods.   
When inheriting from object you must pass the type of the recently created class as T in Object\<T>
    
    #include "Object.h"

    namespace Example
    {
        class Test : DivisionCore::Core::Object<Test>
        {
           //Your stuff...
        }
    }

Although Object is a class it is not intended to be used widely in script. However as an example Object<T> could be used to cast any object used by Division into a common type. Object can also be used to seamlessly expand the capacities of Division, integrating the new functionality with other modules. 

***

### Type Definitions
| typedef | Description     |
|--------------|------------------------------|
| `byte`         | Synonymous for uint8_t     |
| `dynamic_byte` | Synonymous for uint_least8_t |
### Private Properties
| Property | Description     |
|--------------|------------------------------|
| `instanceID`   | This is the object identification number for the current instance. To publicly access `instanceID` use `GetInstanceID()`     |
### Static Private Properties
| Property | Description     |
|--------------|------------------------------|
| `idInstanceDictionary`| It is used to keep fast track of the related instanced objects and `instanceID`. To publicly access `idInstanceDictionary` use `FindObjectOfType()` or `FindObjectsOfType()`  |
| `hideFlagsLookupTable `| A simple string to [HideFlags](https://github.com/Papishushi/DivisionCore/wiki/HideFlags) conversion lookup table. |
### Public Properties
| Property | Description     |
|--------------|------------------------------|
| `hideFlags`   | [HideFlags](https://github.com/Papishushi/DivisionCore/wiki/HideFlags) current state of the instance.      |
| `name` | The name of the instance. |
### Public Methods
| Method | Description     |
|-----------------|-------------------------------------|
| `GetInstanceID` | Returns the instance identificator. |
| `ToString`      | Return the name of the instance.    |
| `ToJson`        | Serialize your instance.            |
### Static Methods
| Method | Description     |
|-----------------|-------------------------------------|
| `Instantiate` | Clones the original and returns the clone as a pointer. |
| `Destroy`      | Destroy the input instance.    |
### Static Generic Methods 
| Method | Description     |
|-----------------|-------------------------------------|
| `ExpandAddArray`       | Expand and add an element to an array.            |
| `FindObjectOfType` | Find an instance of type Type.            |
| `FindObjectsOfType` | Find all the instances of type Type.             |
### Constructors & Destructors
| Function | Description     |
|-----------------|-------------------------------------|
| `Object`| Initialize instance properties, add id-instance pair to `idInstanceDictionary`. |
| `~Object`| Remove id-instance pair from `idInstanceDictionary`. |
### Operators
| Operator| Description     |
|-----------------|-------------------------------------|
| `-`| Does the object exist? |
| `!`| Does the object not exist? |
| `operator!=`| Compares if two objects refer to a different object. |
| `operator==`| Compares two object references to see if they refer to the same object. |