It has been agreed that the Namespace should be unified under "fyne" with "api" package for the main API and "desktop" for the default toolkit implementation.

---

Namespacing for Fyne is difficult as we need to balance ease of development and ease of understanding for API users. There are 3 main areas to the Fyne core:

  * api - the API that defines the capabilities of the Fyne platform
  * efl - the Desktop implementation of the Fyne API for Mac OS X, Linux and Windows
  * examples - a showcase of Fyne capabilities and ease of development

Currently these exist as separate repositories for historical testing purposes. When working with this setup a new user would need to get, at least, the APIs, such as:

    go get github.com/fyne-io/fyne
    go get github.com/fyne-io/fyne-app

And then a basic app import would be like:

    import "github.com/fyne-io/fyne/ui/widget"
    import "github.com/fyne-io/fyne-app"

## Proposed namespace

To make it clearer that this is all part of the core Fyne project it is proposed that "fyne", "fyne-app" and "examples" are made packages "api", "desktop" and "examples" within the main fyne repository (i.e. a [monorepo](https://danluu.com/monorepo/)). This would enable committing a change to API, implementation and example apps in a single commit where desired. The updated setup would then be:

  * go get github.com/fyne-io/fyne

And the imports would become:

    import "github.com/fyne-io/fyne/api/ui/widget"
    import "github.com/fyne-io/fyne/desktop"

Alternative implementations (alternatives to desktop) could then be added alongside existing desktop implementation in the same repository.

Comments and feedback welcome through this wiki or one of our [Contact methods](http://fyne.io/#contact).