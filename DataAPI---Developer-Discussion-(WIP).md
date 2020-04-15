Thinking experimentally of a higher level abstraction, using reflect and a functional approach.

I dont expect this to compile or run .. but its useful to play with the idea.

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

// Handler provides Get and Set methods and 
// tracks internally what type it operates with
type Handler interface {
  Kind() reflect.Kind
  Get() Value
  Set(Value)
}

// Notifiable is an object that gets notified when data changes
// typically a widget - but could be any UI element
type Notifiable interface {
  Notify(Binding)
}
```

## Base Observer implementation with processing queue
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
  value string
}

func NewStringBinding() *StringBinding {
  return &StringBinding{}
}

func (s *StringBinding) Kind() reflect.Value {
  return reflect.String  
}

// Get/Set pair to implement an Accessor
func (s *StringBinding) Get() Value {
  return reflect.ValueOf(s.value)
}

// Set/Get pair to implement an Accessor
func (s *StringBinding) Set(v Value) {
  s.value = v.Elem().String()
  s.Data.Update()
}

// Float64Binding
type Float64Binding struct {
  Binding
  value float64
}

func NewFloat64Binding() *Float64Binding {
  return &Float64Binding{}
}

func (f *Float64Binding) Kind() reflect.Kind {
  return reflect.Float64
}

func (f *Float64Binding) Get() Value {
  return reflect.ValueOf(f.value)
}

func (f *Float64Binding) Set(v Value) {
  f.value = v.Elem().Float()
  
}

func (f *Float64Binding) GetFloat64() float64 {
  return f.value
}

func (f *Float64Binding) SetFloat64(value float64) {
  f.value = value
}

```

## Type Conversion wrappers
```go
package binding

type wrapper struct {
  parent      Handler
  kind        reflect.Kind
  convertFrom func(Value) Value
  convertTo   func(Value) Value
}

func (w wrapper) Kind() reflect.Kind {
  return w.kind
}

func (w wrapper) Get() Value {
  return w.convertFrom(parent.Get())
}

func (w wrapper) Set(v Value) {
  parent.Set(convertTo(v))
}

// now lets provide some wrappers !! 
// this is all generate-able in most cases

// StringHandler wraps any existing handler and 
// returns a new handler that always Gets/Sets strings
// regardless of the next-in-chain type
func StringHandler(h Handler) wrapper {
  return wrapper {
    parent: h,
    convertFrom: func(v Value) Value {
      // v is anything, return string
      str := fmt.Sprintf("%v", v.Elem())
      return reflect.ValueOf(str) 
    },
    convertTo: func(v Value) Value {
      // v is string, convert it into the target type
      switch h.Kind() {
        // massive set of cases .... take a string, convert to kind
      case reflect.String:
        return v
      case reflect.Float64:
        f,_ := strconv.ParseFloat(v,64)
        return reflect.ValueOf(f)     
      }
    },
  }
}

```

## Custom DataItem implementation inside user app
```go
package main

import (
  "fyne.io/fyne/binding"
)

// 7GUI temp converter again
const KC = 273.15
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