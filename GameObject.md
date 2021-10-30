## `class GameObject` 
> namespace `DivisionCore::Core::EntitySystem` inherits from [`DivisionCore::Core::Object<T>`](https://github.com/Papishushi/DivisionCore/wiki/Object)

Base class for all entities in a scene. You should use GameObject for non specific entities, whilst the [Entity](https://github.com/Papishushi/DivisionCore/wiki/Entity) class is a better starting point for unique entities. Although GameObject will be invoked primarily when working with [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/Entity).

To get access to a GameObject component use `GetComponent<Type>()` or another of his derivatives.

***

### Private Properties
| Property | Description     |
|--------------|------------------------------|
| `attachedComponents`| The complete list of components attached to this GameObject. To publicly access it use `GetComponent<Type>()` or another of his derivatives      |
| `isActive`| Does this GameObject is active? For public access to this property use `activeSelf()` to read it or `SetActive(const bool)` to modify it.    |
### Static Private Properties
| Property | Description     |
|--------------|------------------------------|
| `instancedGameObjects`|  The complete list of instanced GameObjects.  |
### Protected Methods
| Method | Description     |
|--------------|------------------------------|
| `UpdateMessageLink`|  Updates all the event links associated with this GameObject. See [EventHandling](https://github.com/Papishushi/DivisionCore/wiki/EventHandling) for more info.
### Public Properties
| Property | Description     |
|--------------|------------------------------|
| `activeInHierarchy`| Is this GameObject active in hierarchy? Read & edit.      |
| `isStatic`| Is this GameObject marked as static? Read & edit.   |
| `layer`| The current layer in which this GameObject is located. |
| `scene`| The scene of this GameObject. |
| `sceneCullingMask`| Scene culling mask used to determine which scene to render the GameObject in. |
| `tag`| This is a string you can use to identify your GameObject. |
| `transform`| The [Transform](https://github.com/Papishushi/DivisionCore/wiki/Transform) of this GameObject. This component isn't included in `attachedComponents` as is not a [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour). |
| `SendMessageLocal`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [EventHandling](https://github.com/Papishushi/DivisionCore/wiki/EventHandling) for more info.|
| `SendMessageChildren`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject's children in hierarchy. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [EventHandling](https://github.com/Papishushi/DivisionCore/wiki/EventHandling) for more info. |
| `SendMessageParent`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject's parent in hierarchy. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [EventHandling](https://github.com/Papishushi/DivisionCore/wiki/EventHandling) for more info. |

### Inline Public Methods
| Method | Description     |
|-----------------|-------------------------------------|
| `activeSelf`| Call this method to read `isActive` in a public manner. |
| `SetActive`| Call this method to set the value of `isActive` in a public manner. |
| `CompareTag`| Compare this GameObject tag with another tag. |
### Public Generic Methods 
| Method | Description     |
|-----------------|-------------------------------------|
|`AddComponent`| Add a component of type T to this GameObject.|
|`DestroyComponent`| Destroy the pointer to a component of this GameObject of type T.|
|`TryGetComponent`| Check if the type of component exists. If true the method returns true and the component as an out parameter. In the other hand return false and nullptr as the out parameter.|
|`GetComponent`| Get a component of type T in this GameObject.|
|`GetComponentInChildren`| Get a component of type T in this GameObject's childrens.|
|`GetComponentInParent`|Get a component of type T in this GameObject's parent.|
|`GetComponents`|Get all components of type T in this GameObject.|
|`GetComponentsInChildren`| Get all components of type T in this GameObject's childrens.|
|`GetComponentsInParent`|Get all components of type T in this GameObject's parent.|
### Static Methods
| Method | Description     |
|-----------------|-------------------------------------|
|`CreatePrimitive`| Instantiate a default primitive described in enum class [PrimitiveType](https://github.com/Papishushi/DivisionCore/wiki/PrimitiveType)|
|`Find`| Find a GameObject by name. Return nullptr if none was found.|
|`FindGameObjectsWithTag`| Find all GameObjects tagged tag. Return nullptr if none was found.|
|`FindWithTag`| Find a GameObject tagged tag. Return nullptr if none was found.|

### Constructors & Destructors
| Function | Description     |
|-----------------|-------------------------------------|
| `GameObject`| Initialize instance properties, register this GameObject in `instancedGameObjects`. Initialize all message links. |
| `~GameObject`| Remove this GameObject from `instancedGameObjects`. |
### Operators
| Operator| Description     |
|-----------------|-------------------------------------|
| `-`| Does the GameObject exist? |
| `!`| Does the GameObject not exist? |
| `operator!=`| Compares if two GameObject refer to a different GameObject. |
| `operator==`| Compares two GameObject references to see if they refer to the same GameObject. |