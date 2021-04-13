# Introduction

The next major release (probably Abelour) will feature a refactor of the text handling parts to address the issues and limitations encountered.

# Background

Text handling and typesetting is one of the hardest and most complex piece of a UI toolkit. The current implementation was a good first step, but as the project has matured and developers have shared their feedback, it is clear that we're ready to take the next step.

# Problems

* No rich text support; eg bulleted/numbered lists, headings, paragraphs, images, links
* Hard to convey semantic meaning of text; eg cannot configure widgets to be H1-H6, Subtitle, Body, Caption, et al. (https://gophers.slack.com/archives/CK5U4BU87/p1607524897399600, https://gophers.slack.com/archives/CK5U4BU87/p1610012275206000)
* No support for mixing styles; eg neither widget.Label nor widget.Entry cannot show a clickable hyperlink
* Difficult for devs to customize existing widgets; eg cannot create monospaced, center-aligned, widget.Entry (https://gophers.slack.com/archives/CB4QUBXGQ/p1554989104009500, https://gophers.slack.com/archives/CK5U4BU87/p1603126884485900)
* Difficult for devs to create custom text widgets and access toolkit behaviour such as wrapping, selecting, and editing. For example, a dev cannot render multiple editable lines in a custom font without re-implementing textProvider and Entry.
* Performance is low as the entire text must be rendered - could be improved with "bindingification" and "collectionification" (applying lessons learned from Data Bindings, List, Table, and Tree)

# Exploration of Possible Solutions

The desired solution will have;
* Extensibility - developers can create custom widgets and leverage the text handling utilities
* Functionality - developers can provide a rich user experience
* Accessibility - users can read and write text via accessibility tools (eg screen readers)
* Internationalization - users can configure an app to their mother-tongue
* Testability & Performance - developers can test and benchmark their apps across all supported languages, locales, and regions.

## State

Text state is passed to the driver through canvas.Text.

### Alignment
* Leading (default)
* Trailing
* Center
* Justified (new)

### Colour
* Foreground
* Background - Selection, Highlighting (new)

### Direction
* Left-to-Right (default)
* Right-to-Left (new)

### Font

### Placement
* Normal
* Subscript (new)
* Superscript (new)

### Size

### Style
* Normal
* Bold
* Italic
* Monospaced

### Text
This is the content to render, the string content can either be passed by value or by data binding.

#### Indirection / Internationalization
Data binding provides a level of indirection and could assist in internationalizing a GUI by using a String Binding to bind to an individual ID in a mapping of ID to string value. The map will be populated by the user's preferred language, and can be changed at runtime - when this happens the values in the map are changed which triggers the String Binding and refreshes the UI element.

Some language changes will also require the text alignment and/or direction to be flipped which would be trivial if these fields also supported data bindings.

## Functionality

Functionality is implemented above canvas.Text and is used by widgets to provide a rich interactions.

### Selection

Affords cursor start + end position and displays a rectangle behind the text - // TODO what about multi select?

### Wrapping

Wrapping controls how text is rendered when it is longer than the available space.
* Off - no wrapping is applied, the length of text determines the CanvasObject's minimum size.
* Truncate - no wrapping is applied, as many characters as can fit will be rendered and the rest are discarded.
* Truncate w/ Ellipsis - same as above, except the rendered text will end with '...'.
* Break - wrapping is applied, as many characters as can fit will be rendered and the rest is recursively broken and put onto a new lines.
* Break w/ Hyphenation - same as above but if a word gets broken, a hyphen will be inserted.
* Word - same as Break, except the text is broken on word boundaries.

### Editing

Handles keyboard & clipboard input to modify the underlying text data.

## UI Elements

The UI elements display text and in some cases provide wrapping, selecting, and editing capabilities. They are broken down by package boundaries where canvas.Text provides the greatest flexibility and the widget package offers standardized themed fyne.CanvasObjects. The widgets are further distinguished by their capabilities;
* widget.Hyperlink and widget.Label cannot be edited by the user.
* widget.TextField is for entering a single line and widget.TextArea is for entering multiple lines.

### canvas.Text
Provides direct control of state which is passed to text renderer.

Supports;
* Alignment (maybe remove this? https://gophers.slack.com/archives/CK5U4BU87/p1606044011114700)
* Colour
* Direction (new, or maybe the creator provides a pre-reversed string?)
* Font
* Size
* Text

### widget.Label
A widget for displaying one or more lines of text.

Supports;
* Alignment
* Direction (new)
* Selection (maybe for copy/cut/paste?)
* Text
* Wrapping

### widget.TextArea
A widget for the user to enter a multiple lines of text where pressing Shift+Enter would submit the text.

Styled by a primary-coloured border.

Supports;
* Alignment
* Direction (new)
* Selection
* Text
* Wrapping
* Editing
* Validation

### widget.TextField
A widget for the user to enter a single line of text where pressing Enter would submit the text.

Styled by a primary-coloured underline.

Supports;
* Alignment
* Direction (new)
* Selection
* Text
* Editing
* Validation

Note: widget.Entry would be deprecated and replaced with widget.TextArea and widget.TextField allowing the single and multiple line use cases to be addressed independently, eg visual styling, and "Enter-to-Submit" behaviour.

# Ideas
- Content Hinting - enable devs to hint at the content of a UI Text element to leverage platforms APIs for providing suggestions (from dictionary or contacts), check spelling, keyboard tayloring (numeric vs alphanumeric, action button type, input language)
- Mathematical expressions
- Wrapping Binding - takes a mode, width, and string binding as inputs, then splits the text from the binding into lines less than or equal to the given length depending on the wrapping mode, providing as output a list binding which can be bound to a text line list collection.
- Using a `strings.Builder` or `bytes.Buffer` for providing an efficient way to append a lot of information to the string (like when typing). It would also open up for having `canvas.Text` be an `io.Writer` (and `io.Reader` In the case of the buffer).
- Text Measurement Cache - measuring text is a time consuming operation and is called frequently, we could see a performance increase by caching the result for a given input (text, font, size, and style).
- Adding `MeasureTextDistanceToBaseline` function (or something like this) to `canvas.Text` to enable future alignment according to widgets text baseline.
- String Bundling - to assist in internationalization `fyne bundle` could be used to bundle string resources into the binary in such a way that they can be keyed with language tag (eg. "en-US") and ID (eg. "welcome_message")