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
| `SendMessageLocal`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [EventHandling](https://github.com/Papishushi/DivisionCore/wiki/EventHandling) for more info. This is equal to `gameObject->SendMessageLocal.Emit(GameObject*, MessageArgs*)`.|
| `SendMessageChildren`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject's children in hierarchy. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [EventHandling](https://github.com/Papishushi/DivisionCore/wiki/EventHandling) for more info. This is equal to `gameObject->SendMessageChildren.Emit(GameObject*, MessageArgs*)`.  |
| `SendMessageParent`| This is an event trigger for all [RunningBehaviour](https://github.com/Papishushi/DivisionCore/wiki/RunningBehaviour) of this GameObject's parent in hierarchy. Requires a reference to a [MessageArgs](https://github.com/Papishushi/DivisionCore/wiki/MessageArgs) instance. See [EventHandling](https://github.com/Papishushi/DivisionCore/wiki/EventHandling) for more info. This is equal to `gameObject->SendMessageParent.Emit(GameObject*, MessageArgs*)`. |
 ### Public Generic Method
| Method| Description     |
|--------------|------------------------------|
|`TryGetComponent`| Check if the type of component exists in `gameObject`. If true the method returns true and the component as an out parameter. In the other hand return false and nullptr as the out parameter. This is the same as `gameObject->TryGetComponent<T>(T&)`.|
|`GetComponent`| Get a component of type T in `gameObject`. This is the same as `gameObject->GetComponent<T>()`.|
|`GetComponentInChildren`| Get a component of type T in this `gameObject` childrens. This is the same as `gameObject->GetComponentInChildren<T>()`.|
|`GetComponentInParent`|Get a component of type T in this `gameObject` parent. This is the same as `gameObject->GetComponentInParent<T>()`.|
|`GetComponents`|Get all components of type T in this `gameObject`. This is the same as `gameObject->GetComponents<T>()`.|
|`GetComponentsInChildren`| Get all components of type T in this `gameObject` childrens. This is the same as `gameObject->GetComponentsInChildren<T>()`.|
|`GetComponentsInParent`|Get all components of type T in this `gameObject` parent. This is the same as `gameObject->GetComponentsInParent<T>()`.|
 ### Constructors & Destructors
| Function| Description     |
|--------------|------------------------------|
|`Component`| Tries to initialize `gameObject`, `transform`, and initialize tag as nullptr if `gameObject` is nullptr.|