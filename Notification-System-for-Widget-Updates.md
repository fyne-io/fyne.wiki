Currently containers are not aware of changes to the widgets they contain.
This leads to unwanted effects and even invisible content if the container's size does not match the content's size.

This could be fixed by a notification system where the changed widgets notifies the container.
The container would register itself as a receiver for update notifications. The widget would notify all registered receivers on update. Thus the widget does not get a dependency to its parent.

```go
type Widget interface {
  …

  RegisterUpdateHandler(WidgetUpdateHandler)
}

type WidgetUpdateHandler interface {
  WidgetUpdated(Widget)
}
```