The objective of this page is to define a Data Binding API that could be used by all widgets that need to update data and also be updated whenever the data is changed;
- Button
- Check
- Entry
- Hyperlink
- Icon
- Label
- List*
- ProgressBar
- Radio
- Select
- Slider
- Table*
- Tree*

*The List, Table, and Tree widgets have not been designed / implemented yet, however an initial proposal for list is available ([List Proposal](https://github.com/fyne-io/fyne/wiki/Fyne-List-Proposal)).

# Previous Work
In a previous iteration ([Data API](https://github.com/fyne-io/fyne/wiki/Data-API)) the reflection package was used to establish a binding between a widget and a piece of data, however this had some shortcoming that this new API is intended to resolve;
- Implicity < Explicity - reflection was used to establish a binding by setting a function field in a widget and would perform type conversion behind the scenes. This opacity made it difficult for developers to understand, and harder to test and debug.
- Single Binding Only - since reflection would lookup the function field by name, it was only possible to have one binding per widget.
- Performance and Deadlock Susceptibility - when a binding was updated it would trigger all listeners on the same thread, and a circular dependency could cause locking issues and race conditions.

# Notifiable Interface

Notifiable is a simple interface that represents an object that can be notified.
```go
type Notifiable interface {
	Notify(Binding)
}
```

# NotifyFunction

NotifyFunction is a type that implements Notifiable by called the encompassed function field, which makes it possible for a function closure to listen to a binding.

# Binding Interface

Binding is the base interface of the Data Binding API and defines the functions to add and remove the listeners notified when the bound data changes.

```go
type Binding interface {
	AddListener(Notifiable)
	DeleteListener(Notifiable)
}
```

# BaseBinding

BaseBinding implements the basic behaviour of a binding, including managing and notifying listeners.

```
type BaseBinding struct {...}
func (b *BaseBinding) AddListenerFunction(listener func(Binding)) *NotifyFunction
func (b *BaseBinding) AddListener(listener Notifiable)
func (b *BaseBinding) DeleteListener(listener Notifiable)
```

# Generated Type-Specific Bindings

BaseBinding is extended by Typed Bindings to provide type-specific constructors, getters, setters, and listeners for a single data item.

```
type String struct {...}
func NewString(value string) *String
func (b *String) Get() string
func (b *String) Set(string)
func (b *String) AddStringListener(func(string)) *NotifyFunction
```

## Supported Types
- Bool
- Float64
- Int
- Int64
- fyne.Resource
- Rune
- String
- *url.URL

## Proposed Types
- Byte
- Float32
- Int8, Int16, Int32
- Uint, Uint8, Uint16, Uint32, Uint64

# ListBinding
ListBinding encompasses a list of bindings and provides methods to get the Length of the list, Append to the list, and get/set individual elements of the list. ListBinding will notify its listeners whenever the list is append to, or an index is set. ListBinding will _not_ notify its listeners when an individual element is updated, instead the UI is expected to bind to ListBinding as well as the individual element bindings within it.

```
type ListBinding struct {...}
func (b *ListBinding) Length() int
func (b *ListBinding) Get(int) Binding
func (b *ListBinding) Append(Binding)
func (b *ListBinding) Set(int, Binding)
```

# MapBinding
MapBinding is similar to ListBinding but encompasses a map of string to binding and provides methods to get the Length of the map, and get/set individual elements of the map. MapBinding will notify its listeners whenever a key/value is set. Like ListBinding, MapBinding will _not_ notify its listeners when an individual element is updated, instead the UI is expected to bind to MapBinding as well as the individual element bindings within it.

```
type MapBinding struct {...}
func (b *MapBinding) Length() int
func (b *MapBinding) Get(string) Binding
func (b *MapBinding) Set(string, Binding)
```

# Impact on existing widgets

The Data Binding API extends the current Widget API to provide Bind methods for individual parts of the Widget. For example, ProgressBar has BindMin(Float64), BindMax(Float64), BindStep(Float64), and BindValue(Float64).