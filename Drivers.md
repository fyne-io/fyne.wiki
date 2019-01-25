A driver in Fyne is responsible for providing all of the operating system specific implementation and rendering detail of the API to create a complete application.
There are currently 3 drivers available **gl**, **efl** and **test**.

# GL

The main Fyne driver uses OpenGL to render a user interface. Th Go bindings from go-gl and go-glfw support many operating systems including Windows, Linux, macOS and BSD and so power all standard Fyne installations.

You can see this in use in the example applications - invoking the `app.New()` is setting up the GL driver by default. From this point onwards any call like `app.CreateWindow()` will call into the GL code for operating system specifics.

```go
import "fyne.io/fyne/app" 
```

# EFL

The EFL driver is much like the GL driver except that it uses the more complete EFL (Enlightenment Foundation Libraries) render (Evas) to draw.
To use this driver will require EFL installed on the development, and runtime, computer. EFL offers wider platform support but it is typically not installed by default and so is not normally enabled. You can activate it with the `efl` build tag

```sh
go run -tags efl main.go
```

# Test

The test driver is really helpful for unit testing the Fyne code and also application logic. This driver never renders anything to screen but executes all other code as expected. This driver can be used without invoking an application constructor, if you include the following import in your _test.go file you can simulate an application in memory.

```go
import _ "fyne.io/fyne/test"
```

# New drivers

Over time it may become useful to add a new driver or migrate portions of an existing one to new technologies.
For example a new driver may enable Fyne to run on a mobile device or in a web browser, and an update to the existing **gl** driver may add support for new platforms or better performance.

## From scratch

A new driver would need to implement all of the `fyne.Driver` interface which is mainly responsible for managing native windows within an application. Every window that a driver creates will need to contain a canvas, and this is the link to the core responsibility of a driver - rendering. 

A driver must be capable of rendering all the types of canvas object defined in the canvas package (currently line, rectangle, text and image (both bitmap and SVG)). Widgets and GUIs are drawn using these primitive objects and so the driver does not need to have any widget rendering programmed in. It will need to traverse the object tree from each Window instance and so must understand how `fyne.Container` and `fyne.Widget` wrap child objects. Layouts are not part of the driver, all the positioning is handled in Go code and pushed into the object state ready to be rendered.

A driver must also handle user input, typically mouse, keyboard and touch screen. It should create the appropriate `fyne.KeyEvent` and `fyne.MouseEvent` objects and send them to the objects that are set up to handle the events.

Take a look at the desktop/*.go package to see how this has been implemented for the current driver.

## Adding to existing

To work on adding a new renderer to an existing driver is going to be less work, but not much. It would need to cover the canvas requirements in the section above - draw the primitive types in the correct place and handle user input. To include this in the existing driver would require build tags or OS specific files - if adding support for another operating system note that there is a top level interface, `fyne.Application`, which may need to be implemented as well.