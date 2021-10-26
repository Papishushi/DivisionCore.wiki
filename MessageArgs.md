## `struct MessageArgs` 
> namespace `DivisionCore::Core`

### Public Properties
| Property | Description     |
|--------------|------------------------------|
|`methodName`| The name of the message reciver method.|
|`selfApply`| Does this message self apply to the event trigger instance.|
|`params`| You can insert here an initialization list of parameters of any kind, matching the parameters of the receiver method. If the input parameter doesn't match the receiver method parameters, in the best case scenario nothing will happen, in the worst case scenario bugs or casting errors may occur. 