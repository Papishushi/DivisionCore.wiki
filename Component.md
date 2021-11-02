## `class Component`
> namespace `DivisionCore::Core::BehaviourSystem` inherits from [`DivisionCore::Core::Object<T>`](https://github.com/Papishushi/DivisionCore/wiki/Object) 
          
Base class for all behaviours, it can be used to create non auto-updated components as [Transform](https://github.com/Papishushi/DivisionCore/wiki/Transform).

### Public Properties
| Property | Description     |
|--------------|------------------------------|
|`gameObject`| The associated runtime [GameObject](https://github.com/Papishushi/DivisionCore/wiki/GameObject) of this component. This property will be `nullptr` if none [GameObject](https://github.com/Papishushi/DivisionCore/wiki/GameObject)is currently associated.|
|`transform`| The [Transform](https://github.com/Papishushi/DivisionCore/wiki/Transform) from `gameObject`. This property will be `nullptr` if none [GameObject](https://github.com/Papishushi/DivisionCore/wiki/GameObject)is currently associated.|
|`tag`| This is the tag associated to this component instance. If `gameObject` is not nullptr, tag is equal to `gameObject->tag`.|
 ### Public Method
| Method| Description     |
|--------------|------------------------------|
|`CompareTag`| Compare this component tag with another input tag. If they are equal returns `true`.|
|`SendMessageLocal`| This is equal to `gameObject->SendMessageLocal.Emit(GameObject*, MessageArgs*)`.|
|`SendMessageParent`| This is equal to `gameObject->SendMessageParent.Emit(GameObject*, MessageArgs*)`.|
|`SendMessageChildren`| This is equal to `gameObject->SendMessageChildren.Emit(GameObject*, MessageArgs*)`.|
 ### Public Generic Method
| Method| Description     |
|--------------|------------------------------|

 ### Constructors & Destructors
| Function| Description     |
|--------------|------------------------------|
|`Component`| Initializes all the parameters of MessageArgs based on the input parameters.|