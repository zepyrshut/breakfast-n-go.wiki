# Go

__For faster compiling and executing, you can create a run.bat__, only for Windows
>     go build -o name-of-app.exe ./directory/of/main/. || exit b
>     name-of-app.exe

__Same as above for Mac and Linux, create a run.sh__
>     #!/bin/bash
>     go build -o name-of-app directory/of/main/*.go && ./name-of-app

__Go test, coverage and analysis__
>     go test -coverprofile=coverage.out && go tool cover -html=coverage.out

# Soda

With pop package. Come with Buffalo, but can use it outside of Buffalo. [More info](https://gobuffalo.io/en/docs/db/getting-started).

__Droppping database__
>     soda drop -a

__Generate a new empty migration__
>     soda generate sql name_of_migration

__Apply migration__
>     soda migrate` | `soda mirgate up

__Rollback migration__
>     soda migrate down

# Git

__Remove committed files from repository__
>     First add folder/file to .gitignore, then
>     git rm --cached path/to/file