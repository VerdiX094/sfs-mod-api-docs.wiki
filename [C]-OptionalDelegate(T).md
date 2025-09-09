* Modifiers: `public`
* Implements/inherits: Nothing

A subscribable event, where the subscribing Actions can, but don't have to, include its generic parameter.

# [P] CallCount
* Modifiers: `public`
* Type: `System.Int32 (int)`
* Accessors: `get, set`

Stores the amount of Actions that will be invoked along with this OptionalDelegate.

# [P] IsEmpty
* Modifiers: `public`
* Type: `System.Boolean (bool)`
* Accessors: `get`

Checks if the OptionalDelegate doesn't have any subscribing Actions.

# [M] operator +

## OptionalDelegate\<T\>, System.Action
* Modifiers: `public static`
* Type: `OptionalDelegate<T>`
* Arguments:
  - `OptionalDelegate<T>` a
  - `Action` b

Combines the two and returns the combined OptionalDelegate.

## OptionalDelegate\<T\>, System.Action\<T\>
* Modifiers: `public static`
* Type: `OptionalDelegate<T>`
* Arguments:
  - `OptionalDelegate<T>` a
  - `Action<T>` b

Combines the two and returns the combined OptionalDelegate.

# [M] operator -

## OptionalDelegate\<T\>, System.Action
* Modifiers: `public static`
* Type: `OptionalDelegate<T>`
* Arguments:
  - `OptionalDelegate<T>` a
  - `Action` b

Removes `b` from `a` and returns the result OptionalDelegate.

## OptionalDelegate\<T\>, System.Action\<T\>
* Modifiers: `public static`
* Type: `OptionalDelegate<T>`
* Arguments:
  - `OptionalDelegate<T>` a
  - `Action<T>` b

Removes `b` from `a` and returns the result OptionalDelegate.

# [M] Invoke
* Modifiers: `public`
* Type: `void`
* Arguments:
  - `T` data

Invokes all Actions, and where applicable, passes the parameter `data`

# [M] Clear

* Modifiers: `public`
* Type: `void`

Removes all Actions from the OptionalDelegate.