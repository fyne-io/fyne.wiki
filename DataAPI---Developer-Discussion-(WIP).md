Thinking experimentally of a higher level abstraction.

I dont expect this to compile or run .. but its useful to throw the idea down.

##Top level interfaces
```go
package binding

// Value - bare with me here please
type Value reflect.Value

// Binding records an instance of a connection bewteen 
// some data (type Observable)
// some widget/UI element (type Notifiable)
// the accessor methods used (type Handler)
type Binding struct {
  Data Observable  
  Element Notifiable
  Handler Handler
}

// Observable is some data that can have listeners attached
type Observable interface {
  AddListener(Binding)
  DeleteListener(Binding)
  Update() // fire all the listeners
}

// Handler provides Get and Set methods  
type Handler interface {
  Get() Value
  Set(Value)
}

// Notifiable is an object that gets notified when data changes
// typically a widget - but could be any UI element
type Notifiable interface {
  Notify(Binding)
}
```

## Base Type implementations
```go
package binding

// Observer implements a basic observable
type Observer struct {
  sync.RWMutex  // because locking
  listeners []Binding
}

// NewObserver returns a new *Observer
// implements Observable
func NewObserver() *Observer {
  return &Observer{}
}

// AddListener adds the binding
func (o *Observer) AddListener(b Binding) {
  o.Lock()
  defer o.Unlock()
  for _,v := range o.listeners {
    if v == b {
      return // dont double up
    }
  }
  o.listeners = append(o.listeners, b)
}

// DeleteListener deletes the matching binding if found
func (o *Observer) DeleteListener(b Binding) {
  o.Lock()
  defer o.Unlock()
  for k,v := range o.listeners {
    if v == b {
      o.listeners = append(o.listeners[:k], slice[k+1:]...)
      return
    }
  }
}

// Update fires all the listeners
func (o *Observer) Update() {
  o.RLock()
  defer o.RUnlock()
  for _,v := range o.listeners {
    updateChan <- v
  }
}

// primitive processing loop using a queue
var updateChan = make(chan Binding, 1000)

// run me in a go-routine to do all the notification processing please
func processingLoop() {
  for {
    select {
      case b <- updateChan:
        b.Element.Notify(b)
    }
  }
}

```

## Type Specific Implementations
```go
package binding

// StringBinding implements a data item based on a string
// and provides a basic string accessor
type StringBinding struct {
  Binding
  data string
}

// NewStringBinding returns a new *StringBinding
// implements: Observable
func NewStringBinding() *StringBinding {
}

// Get/Set pair to implement an Accessor
func (s *StringBinding) Get() Value {
  return reflect.ValueOf(s.data)
}

// Set/Get pair to implement an Accessor
func (s *StringBinding) Set(v Value) {
  s.data = v.Elem().String()
}
```

## Type Conversion helpers
```go
package binding

// TODO
```

## Custom DataItem implementation inside user app
```go
package main

import (
  "fyne.io/fyne/binding"
)

const KC = 273.15

// Temperature is a listenable object that stores a base temp in Kelvin
// and which provides getters and setters for Celcius and Farenheit computed values
type Temperature struct {
	binding.Float64
}

func NewTemperature() *Temperature {
	return &Temperature{}
}

func (t *Temperature) GetCelcius() float64 {
	return t.GetFloat64() - KC
}

func (t *Temperature) SetCelcius(f float64) {
	t.SetFloat64(f + KC)
}

func (t *Temperature) GetFarenheit() float64 {
	return (t.GetFloat64()-KC)*1.8 + 32.0
}

func (t *Temperature) SetFarenheit(f float64) {
	t.SetFloat64(((f - 32) / 1.8) + KC)
}

```

## Usage in user code / widget lib
```go
package main

import (
  "fyne.io/fyne/app"
  "fyne.io/fyne/binding"
  "fyne.io/fyne/widget"
)

func main() {
  a := app.New()
  myString := "my string variable"
  widget.NewEntry().Bind(binding.NewStringBinding(myString))

  w := a.NewWindow("String Editor")
  w.SetContent(widget.NewVBox(
    widget.NewLabel("My String"),
    ))
  w.ShowAndRun()
}
```