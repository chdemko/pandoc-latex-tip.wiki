Explanation
-----------

In the metadata block, specific set of classes can be defined to decorate HTML `span` and `div` tags by icons generated from the [Font-Awesome icons collection](http://fontawesome.io/) created by Dave Gandy and licensed under the [SIL OFL 1.1](http://fontawesome.io/license/)

The metadata block add information using the `pandoc-latex-tip` entry by a list of definitions:

~~~
pandoc-latex-tip:
  - classes: [tip, error]
    icons: [bug]
  - classes: [tip]
~~~

The metadata block above is used to add a `bug` icon to `span`s and `div`s which have `tip` and `error` classes and a generic icon to `span`s and `div`s that have only a `tip` class.

Each entry of `pandoc-latex-tip` is a YAML dictionary containing:

* `classes`: the set of classes of the `span`s and `div`s to which the transformation will be applied. This parameter is mandatory.
* `icons`: the list of icons that will decorate the `span`s and `div`s (`[exclamation-circle]` by default)
* `size`: the size of the rendered icons (`18` by default)
* `position`: the position of the icons (`left` by default or `right`)

Each icon is either:

* an icon name taken from the [Font-Awesome icons collection](http://fontawesome.io/icons/)
* a YAML object containing
  - a `name` property (for the icon)
  - a `color` property taken from the [X11 color collection](https://www.w3.org/TR/2002/WD-css3-color-20020219/#x11-color)

If only an icon name is specified, the color is assumed to be `Black`.

The following LaTeX packages are required:

* `marginnote`
* `etoolbox`

Example
-------

Demonstration: Using [pandoc-latex-tip-sample.txt] as input gives output file in [pdf].

[pandoc-latex-tip-sample.txt]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-latex-tip/images/pandoc-latex-tip-sample.txt
[pdf]: https://raw.githubusercontent.com/wiki/chdemko/pandoc-latex-tip/images/pandoc-latex-tip-sample.pdfWelcome to the pandoc-latex-fontsize wiki!
