# Quack for Scoop

[![Tests](https://github.com/QuackEditor/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/QuackEditor/scoop-bucket/actions/workflows/ci.yml) [![Install](https://github.com/QuackEditor/scoop-bucket/actions/workflows/install.yml/badge.svg)](https://github.com/QuackEditor/scoop-bucket/actions/workflows/install.yml)

Install the [Quack](https://github.com/QuackEditor/Quack) code editor on Windows with [Scoop](https://scoop.sh):

```pwsh
scoop bucket add quack https://github.com/QuackEditor/scoop-bucket
scoop install quack/quack
```

Then run `quack .` in your project folder. To upgrade, run `scoop update quack`.

A workflow checks for new Quack releases every four hours and updates the manifest. Report problems with the editor in the [Quack repository](https://github.com/QuackEditor/Quack/issues).
