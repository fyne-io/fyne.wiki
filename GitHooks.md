As there are many checks on our [continuous integration](https://travis-ci.org/fyne-io/fyne) server it's easy to accidentally forget something on a minor commit that could fail the build. No-one likes to be the one to cause a build to fail so instead why not install these git hooks to help avoid the extra work :smiley:?

_Make sure that your $GOPATH/bin is in your environment path or this may fail!_
You also need to have installed these utilities:
- gofumpt (`go install mvdan.cc/gofumpt@latest`)
- goimports (`go install golang.org/x/tools/cmd/goimports@latest`)
- golangci-lint (https://golangci-lint.run/docs/welcome/install/local/)
- lian (`go install lucor.dev/lian@latest`)

## .git/hooks/pre-commit

```bash
#!/bin/sh
fail_if_err () {
        output=$(eval $2)
        if [ "$?" -ne 0 ]; then
                echo "$output"
                echo "FAILED " $1
                exit 1
        fi
}

fail_if_err "FORMAT"  'test -z "$(goimports -e -d . 2>&1 | tee /dev/stderr)"'
fail_if_err "TEST"    'go test ./... > /dev/null'
fail_if_err "FUMPT"   'gofumpt -d -e .'
fail_if_err "LINT"    'golangci-lint run'
fail_if_err "LICENSE" 'lian -d --allowed="Apache-2.0, BSD-2-Clause, BSD-3-Clause, MIT, ISC"'
```