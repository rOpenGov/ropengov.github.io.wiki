By following the (few) rOpenGov guidelines you can benefit from automated package build reports, online tutorials, visibility at [rOpenGov site](http://ropengov.github.io/projects/) and the developer community. The guidelines aim to promote high-quality, well documented, and interoperable software. 


Package Maintainer Responsibilities
------------------------------------------------

Acceptance of packages into rOpenGov comes with responsibility for package maintenance. The authors mentioned in the package DESCRIPTION file are requested to:

 * Subscribe to the [ropengov-forum](http://ropengov.github.io/contribute) mailing list. In addition, we recommend connecting with the community via [IRC, Google+, and other community forums](http://ropengov.github.io/contribute)
 * Response to feedback from users via the mailing list or Github issues
 * Update the software and documentation as needed  


We recommend following the related package guidelines:

  * [Writing R Extensions manual](http://cran.r-project.org/doc/manuals/R-exts.html)
  * [Bioconductor guidelines](http://bioconductor.org/developers/package-guidelines/)
  * [rOpenSci guidelines](https://github.com/ropensci/rOpenSci/wiki/_pages)
  * [Advanced R programming](http://adv-r.had.co.nz/) site


Package hosting
-----------------

Each rOpenGov R package is organized into its own Github repository. If you want your package listed in [rOpenGov projects](http://ropengov.github.io/projects/), just [send us the link](http://ropengov.github.io/contribute) to your package Github repository and we will add it on the list. The project information will be automatically fetched from the DESCRIPTION file of your package as described in more detail [here](https://github.com/rOpenGov/ropengov.github.io/wiki/Projects). You are also welcome to host the package under the [rOpenGov Github organization](http://github.com/ropengov) ([ask the admins for details](http://ropengov.github.io/contribute)) but this is not required. 


Using Github branches
--------------------------

Locate the R package in the [repository root directory](https://github.com/rOpenGov/sorvi) (not in a subdirectory). The repository and package name must be identical. Below, we use the [sorvi](https://github.com/rOpenGov/sorvi) package as an example.  

**Development version** Reserve the master branch for a fully tested version: validate your
package with R build and check before submitting material to the
master branch of the package repository. For instance with the sorvi
package, we always run [this
script](https://github.com/rOpenGov/sorvi/blob/master/inst/extras/build.cran.sh)
before pushing changes to the master branch. With a small delay, the
build report of your package will be publicly visible also in the
[Travis site](https://travis-ci.org/rOpenGov/sorvi) if you have set up
the travis scripts (see below).  

**Release version** The authors are recommended to submit a release version of the package to [CRAN](http://cran.r-project.org/submit.html). After CRAN release, add URLCRAN field to your [DESCRIPTION](https://github.com/rOpenGov/sorvi/blob/master/DESCRIPTION) file to ensure the CRAN link will be added to the [project table](http://ropengov.github.io/projects/).



Package development workflow
-----------------------------------

Overall, we follow the [rOpenSci guidelines](https://github.com/ropensci/rOpenSci/wiki/rOpenSci-Workflow-Document). The public can send [issues and bug reports]((https://github.com/ropengov/sorvi/issues)), [pull requests](https://github.com/louhos/sorvi/) etc. through Github. 


Automated build reports (Travis)
--------------------------

You can generate automated build reports for the package with [Travis](https://travis-ci.org/rOpenGov/sorvi):  add the [.travis.yml](https://github.com/rOpenGov/sorvi/blob/master/.travis.yml) script in your package root, and we will take of the rest. You can then check the build report for your package at https://travis-ci.org/rOpenGov/<yourpackagename>

You can also automatically add the latest package build status in your package [README](https://github.com/rOpenGov/sorvi/blob/master/README.md).


Documentation
-------------------

Include working examples in the documentation. These work also as a poor man's unit test.

1. Function man pages: preferably by [Roxygen](http://adv-r.had.co.nz/Documenting-functions.html). Include examples in all man pages.
1. Package documentation and examples (vignette). Use Rmarkdown and add the vignette to [/vignettes/<mypackagename>_tutorial.Rmd](https://github.com/rOpenGov/sorvi/blob/master/vignettes/sorvi_tutorial.Rmd); then the rOpenGov scripts will automatically generate an online tutorial for your package and link it to [rOpenGov website](http://ropengov.github.io/projects/) 

Authorship
----------------------

The lead author takes care that the co-author and contributors are properly acknowledged. Active developers with responsibilities of parts of the package, or significant input during development, can assume Co-authorship; smaller input can be credited with a Contributor title. The DESCRIPTION file can optionally have Co-author and Contributor fields. The individual functions in Roxygen docs can list different maintainers per each function. It is advisable to list authorship also elsewhere, for instance in the vignettes and other tutorials.


Network traffic statistics
----------------------------

Follow the package traffic statistics at your github site. See for instance the traffic analysis for [sorvi](https://github.com/rOpenGov/sorvi/graphs/traffic). We are planning to collect the statistics for all packages in one place soon.


License
-------------------------

Use an open license, preferably a [standard open license](http://wiki.fhcrc.org/bioc/opensource.org). The "License:" field in the DESCRIPTION file should name the license using one of R's standard specifications as in the Writing R Extensions manual. Be specific about the license version (e.g., GPL-2). You can look at examples from other rOpenGov packages.

Include only code that can be redistributed according to the package license. Be aware of the licensing agreements for packages you are depending on in your package. 

rOpenGov TaskViews
-------------------------

Specify one or more ropengov task-view categories in your DESCRIPTION
file. When the package base grows, we will need a way to automatically
categorize the packages by their themes, as in CRAN and
Bioconductor. Instructions to be added.


Package formatting
---------------

1. Follow an R style guide, or use formatR
1. Cite relevant methods and packages throughout package documentation
1. Avoid duplicating functionality available in other packages.
1. Use INCLUDE instead of DEPENDS for packages that provide functions purely for internal use 
1. Make a reproducible tutorial, preferably with Rmarkdown

Related material
-----------------

Related material that is not to be included in the package can be located in the [/inst/](https://github.com/rOpenGov/sorvi/tree/master/inst/extras) folder of the package and excluded from package build with the [.Rbuildignore](https://github.com/rOpenGov/sorvi/blob/master/.Rbuildignore) file in the root directory.  

Use a .Rbuildignore file to exclude unnecessary files such as .DS_Store, .project, .svn, cache file, log files, etc. from the package build. 