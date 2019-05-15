The objective of this page is to define a Data API that could be used by all widget that need to handle data like Select, Radio, Checkbox and Table. 

The Table widget has not been designed / implemented yet, but some discussion have been done with regard to the Select widget and are summarized in the next sections.

# Introducing the Datable interface

The Datable interface that embeds the `fmt.Stringer` interface should allow to handle complex types and at the same time allow to use the `String` method to handle labels.

```go
type Datable interface{
  String() string
}
```

## The data type and helpers

A `data` type should be added for internal usage along with some helpers functions that allow the creation of `data` from other types.

```go
package widget

type data struct {
	value string
}

func (d *data) String() string {
	return d.value
}

func newDataFromSlice(s []string) []Datable {
	d := []data{}
	for _, v := range s {
		data = append(d, data{value: v})
	}
	return data
}
```

# Impact on existing widgets

The introduction of the Datable interface will **break** the current API for the Radio and Checkbox widgets.
The BC is related to the type changes for the `Selected`, `Options` and `OnChanged` fields.

## Example implementation for the Select widget

```go
package widget

import "fmt"

type Select struct {
	baseWidget
	Selected Datable
	Options  []Datable

	OnChanged func(Datable) `json:"-"`
	hovered   bool
	popover   *PopOver
}

func NewSelect(options []string, changed func(string)) *Select {
	data := newDataFromSlice(options)
	dataChanged := func(s fmt.Stringer) {
		changed(s.String())
	}
	combo := &Select{baseWidget{}, nil, data, dataChanged, false, nil}

	Renderer(combo).Layout(combo.MinSize())
	return combo
}

func NewSelectWithData(options []Datable, changed func(Datable)) *Select {
	combo := &Select{baseWidget{}, nil, options, changed, false, nil}

	Renderer(combo).Layout(combo.MinSize())
	return combo
}
```

