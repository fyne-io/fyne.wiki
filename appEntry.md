On this page, I will make an application that has entry fields.
I will explain with comments inside, what it does.

```go
func main() {
	// create a new application
	a := app.New()

	// set the theme
	// you can choose 2: LightTheme / DarkTheme
	a.Settings().SetTheme(theme.LightTheme())

	// create a new window
	// the name will appear on the top bar of the window
	w := a.NewWindow("appEntry")

	// create an entry
	// this is type multiline (so comparable with an html textarea)
	textArea := widget.NewMultiLineEntry()

	// now we create a form
	// all entry fields have to be inside a form
	// the form has 2 buttons that will be at the bottom of the form
	form := &widget.Form{
		OnCancel: func() {
			w.Close()
		},
		OnSubmit: func() {
			fmt.Println("Form submitted")
		},
	}

	// append the "textarea" to the form
	// it has the label "Text" in front of it
	form.Append("Text", textArea)

	// put the form  as the content of the window
	w.SetContent(form)

	// show the window and run
	w.ShowAndRun()

	// this is the end of the application where it will come after
	// the application-window is closed

	// we still have the value from the form so we can do something with it
	println(textArea.Text)
}