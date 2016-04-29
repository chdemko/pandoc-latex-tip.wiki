In the metadata block, specific set of classes can be defined to decorate HTML `div` tag icons generated from the [Font-Awesome icons collection](https://fortawesome.github.io) created by Dave Gandy and licensed under the [SIL OFL 1.1](http://fontawesome.io/license/)

The metadata block add information using the `latex-tip` entry by a list of definitions:

~~~
latex-tip:
  - classes: [tip, error]
    icons: [bug]
  - classes: [tip]
~~~

The metadata block above is used to add a `bug` icon to `div` which have `tip` and `error` classes and a generic icon to `div` that have only a `tip` class.