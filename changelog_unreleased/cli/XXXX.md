#### Fix absolute negative patterns containing `..` segments (#XXXX by @carlosrobert0)

An absolute negative pattern with `.` or `..` segments never matched any file, so the files it was meant to exclude were still processed.

<!-- prettier-ignore -->
```console
$ prettier --list-different "$PWD/src/../**/*.json" "!$PWD/src/../vendor/data.json"

# Prettier stable
vendor/data.json

# Prettier main
```
