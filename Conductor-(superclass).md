`Conductor` is abstract class that defines conductor behavior for each of LCS grid objects. It allows different elements to interact between each other by use of `ReceiveSignal` public method.

## Inheritances
`Object` -> `Conductor` (+ `IDisposable`)

## Methods
### Public
+ ```void ReceiveSignal(Int32, Single, Single)``` -- Handles incoming signal of certain voltage and current. Must have implementation.
+ ```void Link(Int32, Conductor, Int32)``` -- Links one of outputs to other conductor's input.
+ ```void Dispose()``` Clears object's output connection lists.
### Protected
+ ```void SendToAll(Int32, Single, Single)``` -- Send signal to all connected conductors from certain channel.

## Members
### Public
+ ```String[] InputNames``` -- Defines input names used by conductor. Example: `signal_a_in`, `signal_b_in`, `value_if_true`
+ ```String[] OutputNames``` -- Defines output names used by conductor. Example: `state_out`
### Protected
+ ```List<LinkTagret>[] Connections``` -- Array of connection data. Defines conductors that will receive signal when object's code requires to do so.