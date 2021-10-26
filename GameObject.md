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
### Private Methods
| Method | Description     |
|--------------|------------------------------|
| `UpdateMessageLink`|  Updates all the event links associated with this GameObject. See [sigslot](http://sigslot.sourceforge.net/) for more info.|
### Public Properties
| Property | Description     |
|--------------|------------------------------|
| `activeInHierarchy`| Is this GameObject active in hierarchy? Read & edit.      |
| `isStatic`| Is this GameObject marked ad static? Read & edit.   |
| `layer`| The current layer in which this GameObject is located. |
| `scene`| The scene of this GameObject. |
| `sceneCullingMask`| Scene culling mask used to determine which scene to render the GameObject in. |
| `tag`| This is a string you can use to identify your GameObject. |
| `transform`| The [Transform](https://github.com/Papishushi/DivisionCore/wiki/Transform) of this GameObject. This component isn't included in `attachedComponents` as is not a [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour). |
| `SendMessageLocal`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [sigslot](http://sigslot.sourceforge.net/) for more info.|
| `SendMessageChildren`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject's children in hierarchy. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [sigslot](http://sigslot.sourceforge.net/) for more info. |
| `SendMessageParent`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject's parent in hierarchy. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [sigslot](http://sigslot.sourceforge.net/) for more info. |

### Public Methods
| Method | Description     |
|-----------------|-------------------------------------|
| GetInstanceID() | Returns the instance identificator. |
| ToString      | Return the name of the instance.    |
| ToJson        | Serialize your instance.            |
### Static Methods
| Method | Description     |
|-----------------|-------------------------------------|
| Instantiate | Clones the original and returns the clone. |
| Destroy      | Destroy the input instance.    |
### Static Generic Methods 
| Method | Description     |
|-----------------|-------------------------------------|
| ExpandAddArray       | Expand and add an element to an array.            |
| FindObjectOfType | Find an instance of type Type.            |
| FindObjectsOfType | Find all the instances of type Type.             |
### Constructors & Destructors
| Function | Description     |
|-----------------|-------------------------------------|
| `GameObject`| Initialize instance properties, register this GameObject in `instancedGameObjects`. |
| `~GameObject`| Remove this GameObject from `instancedGameObjects`. |
### Operators
| Operator| Description     |
|-----------------|-------------------------------------|
| `-`| Does the GameObject exist? |
| `!`| Does the GameObject not exist? |
| `operator!=`| Compares if two GameObject refer to a different GameObject. |
| `operator==`| Compares two GameObject references to see if they refer to the same GameObject. |