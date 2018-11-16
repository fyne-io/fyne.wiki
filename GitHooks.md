As there are many checks on our [continuous integration](https://travis-ci.org/fyne-io/fyne) server it's easy to accidentally forget something on a minor commit that could fail the build. No-one likes to be the one to cause a build to fail so instead why not install some of these git hooks to help avoid the extra work :smiley:?

_Make sure that your $GOPATH/bin is in your environment path or this may fail!_

## .git/hooks/pre-commit

    #!/bin/sh
    fail_if_err () {
            eval $2
            if [[ "$?" -ne 0 ]]; then
                    echo "FAILED " $1
                    exit 1
            fi
    }

    fail_if_err "FORMAT" "gofmt -w -s ."
    fail_if_err "TEST"   "go test -v -race ./... > /dev/null"
    fail_if_err "VET"    "go vet ./..."
    fail_if_err "LINT"   "golint -set_exit_status \$(go list ./...)"
