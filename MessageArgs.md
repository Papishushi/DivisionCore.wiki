## `struct MessageArgs` 
> namespace `DivisionCore::Core`

This is an structure used to supply information in a Message property call. See [GameObject](https://github.com/Papishushi/DivisionCore/wiki/GameObject) for more information on Message properties. 
 
Use example:

    #include "RunningBehaviour.h"

    namespace Example
    {
        class Test : RunningBehaviour
        {
        private:
            void* testArgs[3] = {(void*)"Test", (void*)true, new Vectors::Vector2(2,5)};
            MessageArgs args = MessageArgs("ReceiverMethod", true, testArgs, 3);

            inline void TriggerTest()
            {
               gameObject->SendMessageLocal.emit(this, args);
            }

        public:
            void ReceiverMethod(const String& a, const bool& b, const Vectors::Vector2);
        }
    }

### Public Properties
| Property | Description     |
|--------------|------------------------------|
|`methodName`| The name of the message reciver method.|
|`selfApply`| Does this message self apply to the event trigger instance.|
|`params`| You can insert here an initialization list of parameters of any kind, matching the parameters of the receiver method. If the input parameter doesn't match the receiver method parameters, in the best case scenario nothing will happen, in the worst case scenario bugs, casting errors, and crashes may occur.
 ### Constructors & Destructors
| Function| Description     |
|--------------|------------------------------|
|`MessageArgs`| Initializes all the parameters of MessageArgs based on the input parameters.|