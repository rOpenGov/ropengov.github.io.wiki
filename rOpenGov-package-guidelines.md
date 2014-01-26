This page summarizes the recommended style for rOpenGov R packages. New contributors, please read carefully. By following these guidelines, the rOpenGov contributors can benefit from automated package build reports, online tutorial pages, and standardized package usage instructions. 




Package formatting
---------------

Each R package is organized into its own repository under the [rOpenGov Github organization](http://github.com/ropengov). An easy way to get started is to copy an existing package and use it as a template. Below, we use the [sorvi](https://github.com/rOpenGov/sorvi) package as an example.

1. The R package should be located in the [repository root directory](https://github.com/rOpenGov/sorvi) (not in a subdirectory) that has the same name than the package itself
1. Use message() and warning() to communicate with user in your functions. Please do not use print()
1. Use INCLUDE instead of DEPENDS for packages providing functions you use internally only.
1. Use a NAMESPACE instead of exporting all your internal functions 
1. Follow an R style guide, or use formatR
1. When calling another function internally, such as optim(), pass all the function options up to the user as options with defaults, rather than hard-coding in a certain choice, such as the method for optimization.
1. Check the [Advanced R programming](http://adv-r.had.co.nz/) site for further tips


Using Github branches
--------------------------

Reserve the master branch for a fully tested version: validate your
package with R build and check before submitting material to the
master branch of the package repository. For instance with the sorvi
package, we always run [this
script](https://github.com/rOpenGov/sorvi/blob/master/inst/extras/build.cran.sh)
before pushing changes to the master branch. With a small delay, the
build report of your package will be publicly visible also in the
[Travis site](https://travis-ci.org/rOpenGov/sorvi) if you have set up
the travis scripts (see below).



Automated build reports (Travis)
--------------------------

You can generate automated build reports for the package with [Travis](https://travis-ci.org/rOpenGov/sorvi):  add the [.travis.yml](https://github.com/rOpenGov/sorvi/blob/master/.travis.yml) script in your package root, and we will take of the rest. You can then check the build report for your package at https://travis-ci.org/rOpenGov/<yourpackagename>

You can also automatically add the latest package build status in your package [README](https://github.com/rOpenGov/sorvi/blob/master/README.md).

Documentation
-------------------

Include working examples in the documentation. These work also as a poor man's unit test.

1. Function man pages: preferably by [Roxygen](http://adv-r.had.co.nz/Documenting-functions.html)
1. Package documentation and examples (vignette). Use Rmarkdown and add the vignette to [/vignettes/<mypackagename>_tutorial.Rmd](https://github.com/rOpenGov/sorvi/blob/master/vignettes/sorvi_tutorial.Rmd); then the rOpenGov scripts will automatically generate an online tutorial for your package and link it to [rOpenGov website](http://ropengov.github.io/projects/) 



Package development workflow
-----------------------------------

We will add more on the rOpenGov package development workflow later. Overall, we follow the [rOpenSci guidelines](https://github.com/ropensci/rOpenSci/wiki/rOpenSci-Workflow-Document) but applied to the rOpenGov site.

The public can send [issues and bug reports]((https://github.com/ropengov/sorvi/issues)), [pull requests](https://github.com/louhos/sorvi/) etc. through Github. 

Communication channels
-------------------------

* IRC: ropengov@Freenode

* Email list: ropengov-forum@googlegroups.com
    
* Google+: https://plus.google.com/s/rOpenGov



Related material
-----------------

Related material that is not to be included in the package can be located in the [/inst/](https://github.com/rOpenGov/sorvi/tree/master/inst/extras) folder of the package and excluded from package build with the [.Rbuildignore](https://github.com/rOpenGov/sorvi/blob/master/.Rbuildignore) file in the root directory


Network traffic statistics
----------------------------

Follow the package traffic statistics at your github site. See for instance the traffic analysis for [sorvi](https://github.com/rOpenGov/sorvi/graphs/traffic). We are planning to collect the statistics for all packages in one place soon.



