This page summarizes the recommended style for rOpenGov R packages. New contributors, please read carefully.



Package format
---------------

Each R package is organized into its own repository under the [rOpenGov Github organization](http://github.com/ropengov). An easy way to get started is to copy an existing package and use it as a template. Below, we use the [sorvi](https://github.com/rOpenGov/sorvi) package as an example.

1. The R package should be located in the [repository root directory](https://github.com/rOpenGov/sorvi) (not in a subdirectory)
1. Use message() and warning() to communicate with user in your functions. Please do not use print()
1. Use INCLUDE instead of DEPENDS for packages providing functions you use internally only.
1. Use a NAMESPACE instead of exporting all your internal functions 
1. Follow an R style guide, or use formatR
1. When calling another function internally, such as optim(), pass all the function options up to the user as options with defaults, rather than hard-coding in a certain choice, such as the method for optimization.
1. Check the devtools package and wiki for handy developer tools

Related material
-----------------

1. Related material that is not to be included in the package can be located in the [/inst/](https://github.com/rOpenGov/sorvi/tree/master/inst/extras) folder of the package and excluded from package build with the [.Rbuildignore](https://github.com/rOpenGov/sorvi/blob/master/.Rbuildignore) file in the root directory

Automated build reports
--------------------------

1. Generate automated build reports for the package with [Travis](https://travis-ci.org/rOpenGov/sorvi) by adding 
the [.travis.yml](https://github.com/rOpenGov/sorvi/blob/master/.travis.yml) script in the package root.


Documentation
-------------------

Include working examples in the documentation. These work also as a poor man's unit test.

1. Function man pages: preferably by [Roxygen](http://adv-r.had.co.nz/Documenting-functions.html)
1. Package documentation and examples (vignette). Use Rmarkdown and add the vignette to [/vignettes/<mypackagename>_tutorial.Rmd](https://github.com/rOpenGov/sorvi/blob/master/vignettes/sorvi_tutorial.Rmd); then the rOpenGov scripts will automatically generate an online tutorial for your package and link it to [rOpenGov website](http://ropengov.github.io/projects/) 

Package development workflow
-----------------------------------

1. We will add more on the rOpenGov package development workflow later. Overall, we follow the [rOpenSci guidelines](https://github.com/ropensci/rOpenSci/wiki/rOpenSci-Workflow-Document) but applied to the rOpenGov site.


