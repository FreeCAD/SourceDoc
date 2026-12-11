This is the source documentation of FreeCAD. Read it online at https://freecad.github.io/SourceDoc/

#### How it is published

The [publish workflow](.github/workflows/publish.yml) builds the documentation from FreeCAD's `main`
branch every Wednesday and deploys it to GitHub Pages. To publish at any other time, run the workflow
from the Actions tab.

#### To build it locally

In a [FreeCAD](https://github.com/FreeCAD/FreeCAD) checkout:
```
pixi run configure-release
pixi run cmake --build build/release --target WebDoc
```

The result is in `build/release/doc/SourceDocu/html`.

Documentation at https://wiki.freecad.org/Source_documentation
