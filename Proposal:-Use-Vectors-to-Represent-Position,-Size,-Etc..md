**Note**: I wrote this up, then realized that it's a bad idea for several reasons, namely that it's going to create a lot of overhead by dealing with `gonum`'s types, since now instead of just a pair of values you've got slices and extra pointer dereferences and such. However, some of the information in here is potentially useful, so I want it to show up in the edit history. I plan to create a new version of this shortly and overwrite this one in-place.

---

I'm new around here, and this was something that niggled me while I was writing my first application to get a feel for Fyne.

There are at least two different types: [fyne.Position](https://github.com/fyne-io/fyne/blob/a0665a73f46213ce9d9353858039132a09e15359/geometry.go#L5) and [fyne.Size](https://github.com/fyne-io/fyne/blob/a0665a73f46213ce9d9353858039132a09e15359/geometry.go#L33) that are different ways of thinking of a 2-tuple.

I propose that the `geometry.go` should be modified to be backed by a common vector/matrix type, possible based on [`gonum/mat`](https://pkg.go.dev/gonum.org/v1/gonum/mat?tab=doc) or else our own internal vector representation. I argue this position based on the following points:

* This would help with #835, since the underlying type could store values as `float64`, and optionally cast back to int as needed.
* This would allow for easier polymorphism between `fyne.Size` and `fyne.Position`, which could be useful for some geometry people may want to do when defining widgets.
* Using a standard library (such as gonum, as I advocate) would allow interoperability with existing, validated matrix/vector code now or in the future.
* This would allow for operations like scaling or rotating to be easily implemented using transform matrices in the future. For example, one could envision having a list of transform matrices to apply to a canvas, which all of the canvas object size/pos objects are run through before rendering.

Here is some sample code:

```go
package main

import "gonum.org/v1/gonum/mat"
import "fmt"

// Vector in R2
type Vec2 struct {
	// backing store, a 2-element matrix, row-major
	mat *mat.Dense
}

type Position interface {
	X() float64
	Y() float64
}

func (v Vec2) X() float64 {
	return v.mat.At(0, 0)
}

func (v Vec2) Y() float64 {
	return v.mat.At(0, 1)
}

func NewVec2(X, Y float64) Vec2 {
	m := mat.NewDense(1, 2, []float64{X, Y})
	return Vec2{mat: m}
}

func (v Vec2) Add(u Vec2) Vec2 {
	var m mat.Dense
	m.Add(v.mat, u.mat)
	return Vec2{mat: &m}
}

func (v Vec2) String() string {
	return fmt.Sprintf("[%f, %f]", v.X(), v.Y())
}

func main() {
	v1 := NewVec2(1, 2)
	v2 := NewVec2(2, 3.5)
	v3 := v1.Add(v2)

	fmt.Printf("v1=%s, v2=%s, v3=%s\n", v1, v2, v3)
}
```

A comparable interface could be written for `type Size` which could also be implemented for `Vec2` as shown. In cases where integer operations could be needed, one could implement something like an `IntegerPosition` which abstracts the type-casting.

