Thinking experimentally of a higher level abstraction, using reflect and a functional approach.

I dont expect this to compile or run .. but its useful to play with the idea.

## Top level interfaces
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

// String implements a data item based on a string
// and provides a basic string handler
type String struct {
  Binding
  value string
}

func NewString(value string) *String {
  return &String{value: value}
}

func (s *String) Kind() reflect.Value {
  return reflect.String  
}

// Get/Set pair to implement a Handler
func (s *String) Get() Value {
  return reflect.ValueOf(s.value)
}

// Set/Get pair to implement a Handler
func (s *String) Set(v Value) {
  s.value = v.Elem().String()
  s.Data.Update()
}

// Float64
type Float64 struct {
  Binding
  value float64
}

func NewFloat64(value float64) *Float64 {
  return &Float64{value: value}
}

func (f *Float64) Kind() reflect.Kind {
  return reflect.Float64
}

func (f *Float64) Get() Value {
  return reflect.ValueOf(f.value)
}

func (f *Float64) Set(v Value) {
  f.value = v.Elem().Float()
  s.Data.Update()
}

func (f *Float64) GetFloat64() float64 {
  return f.value
}

func (f *Float64) SetFloat64(value float64) {
  f.value = value
  f.Data.Update()
}

```

## Type Conversion wrappers
```go
package binding

type WrapHandler struct {
  Parent Handler
  Kind   reflect.Kind
  Getter func(Value) Value
  Setter func(Value) Value
}

func (w WrapHandler) Kind() reflect.Kind {
  return w.Kind
}

func (w WrapHandler) Get() Value {
  return w.Getter(Parent.Get())
}

func (w WrapHandler) Set(v Value) {
  Parent.Set(w.Setter(v))
}

// now lets provide some pre-baked wrappers !! 
// this is all generate-able in most cases

// StringHandler wraps any existing handler and 
// returns a new handler that always Gets/Sets strings
// regardless of the next-in-chain type
func StringHandler(h Handler) wrapper {
  return WrapHandler {
    Parent: h,
    Kind: reflect.String,
    Getter: func(v Value) Value {
      // v is anything, return string
      str := fmt.Sprintf("%v", v.Elem())
      return reflect.ValueOf(str) 
    },
    Setter: func(v Value) Value {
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

// Celcius is a wrapped handler that converts from/to celcius/kelvin
func Celcius(t *Temperature) Handler {
  return binding.WrapHandler{
    Parent: t.Handler,
    Kind: reflect.Float64,
    Getter: func(v Value) Value {
      // assert v.Kind is float64, which we know is true 
      c := v.Float()-KC
      return reflect.ValueOf(c)
    },
    Setter: func(v Value) Value {
      k := v.Float()+KC
      return reflect.ValueOf(k)
    },
  }
}


// Farenheit is a wrapped handler that converts from/to farenheit/kelvin
func Farenheit(t *Temperature) Handler {
  return binding.WrapHandler{
    Parent: t.Handler,
    Kind: reflect.Float64,
    Getter: func(v Value) Value {
      // assert v.Kind is float64, which we know is true 
      f := ((v.Float() - KC) * 1.8) + 32.0
      return reflect.ValueOf(c)
    },
    Setter: func(v Value) Value {
      k := (v.Float() - 32.0) / 1.8 - 32.0
      return reflect.ValueOf(k)
    },
  }
}
```

## Inside the widget lib
```go
// Entry widget deals with strings
func (e *Entry) Bind(b binding.Binding) {
 o.AddListener(binding.Binding{
 })
}

func (w *myWidgetType) Notify(b binding.Binding) {
   // we can get the data from the binding
   value := b.Handler.Get()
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
 
  w := a.NewWindow("Temp Converter")
  w.SetContent(widget.NewVBox(
    widget.NewLabel("Celcius"),
    widget.NewEntry().Bind()
    ))
  w.ShowAndRun()
}
```