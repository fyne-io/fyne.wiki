I'm new around here, and this was something that niggled me while I was writing my first application to get a feel for Fyne.

There are at least two different types: [fyne.Position](https://github.com/fyne-io/fyne/blob/a0665a73f46213ce9d9353858039132a09e15359/geometry.go#L5) and [fyne.Size](https://github.com/fyne-io/fyne/blob/a0665a73f46213ce9d9353858039132a09e15359/geometry.go#L33) that are different ways of thinking of a 2-tuple.

I propose that the `geometry.go` should be modified to be backed by a common vector/matrix type. This would make polymorphism between the Position and Size types easier. This also possibly gives an avenue by which to solve [#835](https://github.com/fyne-io/fyne/issues/835). The proposed approach here does break compatibility with the existing types though, to accommodate switching from a struct-based position and size type to an interface-based approach. However, refactoring code to instead use the vector type would be very straightforward.

Using this interface-based style also has the advantage of allowing polymorphism with other future types we may not be able to anticipate yet. It would also allow us to wrap third-party types, which may be convenient for us or for other developers using our library.

The following code is provided to illustrate this idea:

```go
package main

import (
	"fmt"
	"math"
)

type Vec2 struct {
	X float64
	Y float64
}

func NewVec2(x, y float64) Vec2 {
	return Vec2{x, y}
}

func (v Vec2) Add(u Vec2) Vec2 {
	return NewVec2(u.X+v.X, u.Y+v.Y)
}

func (v Vec2) String() string {
	return fmt.Sprintf("[%f, %f]", v.X, v.Y)
}

type Position interface {
	GetX() float64
	GetY() float64
}

func (v Vec2) GetX() float64 {
	return v.X
}

func (v Vec2) GetY() float64 {
	return v.Y
}

type Size interface {
	GetWidth() float64
	GetHeight() float64
	Max(Size) Size
}

func (v Vec2) GetWidth() float64 {
	return v.X
}

func (v Vec2) GetHeight() float64 {
	return v.Y
}

func (s1 Vec2) Max(s2 Vec2) Vec2 {
	return NewVec2(math.Max(s1.GetWidth(), s2.GetWidth()), math.Max(s1.GetHeight(), s2.GetHeight()))
}

func main() {
	v1 := NewVec2(1, 2)
	v2 := NewVec2(2, 3.5)
	v3 := v1.Add(v2)

	fmt.Printf("v1=%s, v2=%s, v3=%s\n", v1, v2, v3)

	fmt.Printf("v1.Max(v2)=%s\n", v1.Max(v2))
}
```

It would be worthwhile to consider and discuss the merits of having `GetX()`, `GetY()` and `GetWidth()` `GetHeight()` methods, versus just updating the things that operate on `Position` and `Size` to use the `X` and `Y` fields of `Vec2` directly, which might be simpler, though is potentially harder to read (I would argue that this is a common enough convention in UI toolkits that the additionally difficulty to read such could would be negligible).

As a point in favor of the interface-based approach, it would become very easy to build say a `PhysicalScreenPosition` interface that returned integers, abstracting over the typecast inside of the interface methods. 

It may also be worth considering whether or not the same types are sensible for both drawing to the screen, and for developers to implement canvases with. There is some (valid) concern about resource utilization with floating point values. This makes sense for implementing arbitrary geometry, but maybe not when rendering buttons.
