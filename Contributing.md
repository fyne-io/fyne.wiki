If you're thinking about contributing to the Fyne project - thanks!

To help ensure consistent code and user-experience we are building this list of standards we follow and ask all contributors to consider this when working on anything to feed into the project.

# Code

* Source control is using GitFlow - this means that develop is our default branch and master always follows our most recent release. New features should be branched from, and merge back into, develop.
* Each commit should have 1 purpose. Fixing whitespace or refactoring should be split from feature additions or bug fixing.
* Continuous integration is run on our main branches and any pull request must pass our standard checks
* Go code will be formatted in the Go default style - this means tab indents amongst other things. Your code can be updated with "goimports -w ." before pushing code

More information about higher level contributions can be found on our [website](http://fyne.io/contribute).