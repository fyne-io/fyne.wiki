Collection widgets are used to efficiently display and interact with a collection of data.

## Types
- List - 1 Dimensional - []binding.Binding
- Table - 2 Dimensional - [][]binding.Binding
- Tree - Hierarchical - map[string]binding.Binding

# Background
// TODO

# Previous Work
[Data API](https://github.com/fyne-io/fyne/wiki/Data-API)

[Data API 2](https://github.com/fyne-io/fyne/wiki/Data-API-2:-Binding-Package)

[List Proposal](https://github.com/fyne-io/fyne/wiki/Fyne-List-Proposal)

# Design
// TODO

# Architecture

There are four main components involved with displaying a list of items;
* binding.List - provides access to the underlying data slice and triggers listeners when it changes.
* canvas.Adapter - configures a fyne.CanvasObject to display the data item.
* canvas.Pool - maintains a collection of fyne.CanvasObject to be reused rather than allocating a new one.
* widget.List - renders a range of items from the data binding and receives events.

## binding.List

See [Data API 2](https://github.com/fyne-io/fyne/wiki/Data-API-2:-Binding-Package#list-interface)

## canvas.Adapter

```go
type Adapter interface {
    // Return the number of different types of cells.
    Types() int
    // Returns the type of the cell at the given index.
    TypeOf(index int) int
    // Creates a cell of the given type.
    Create(type int) fyne.CanvasObject
    // Binds the given canvas object to the binding.
    Bind(fyne.CanvasObject, binding.Binding)
}
```

## canvas.Pool

```go
type Pool interface {
    Obtain() fyne.CanvasObject
    Release(fyne.CanvasObject)
}
```

## widget.List

```go
list := &widget.List{}
list.BindItems(binding.List)
list.SetAdapter(canvas.Adapter)
list.SetPool(canvas.Pool)
list.OnSelected = func(index int) {
    log.Println("Selected:", index)
}
```