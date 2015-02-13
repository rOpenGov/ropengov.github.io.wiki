### Project structure

Projects - or R-packages - included in or associated with rOpenGov project are represented as markdown-files in the [_projects](https://github.com/rOpenGov/ropengov.github.io/tree/jekyll-incorporated/_projects) folder.

Each markdown-file has only a [YAML front matter](http://jekyllrb.com/docs/frontmatter/) and no other content. Markdown-file itself and the front matter are used to define projects and their properties included in rOpenGov. These files are automatically produced by the 'rake site:projecttable' command from R package DESCRIPTION files for those projects that are listed on [master.list](https://github.com/rOpenGov/ropengov.github.io/tree/jekyll-incorporated/_projects/master.list). 

A complete front matter has the following entries:

```
title: sorvi
description: Finnish open government data
maintainer: Leo Lahti <louhos@googlegroups.com>
link: http://louhos.github.io/sorvi/
github: https://github.com/rOpenGov/sorvi
cran: http://cran.r-project.org/web/packages/sorvi/index.html
bugreports: https://github.com/ropengov/sorvi/issues
category: ropengov
tutorial: true
```
`title` = Name of the package  
`description` = Short description of the package  
`maintainer` = Package maintainer and email (optional)
`link` = URL to project home page (optional)  
`github` =   URL to project GitHub repository (optional)  
`cran` = URL to project CRAN page (optional); this is picked from R package DESCRIPTION field named URLCRAN  
`bugreports` = URL for issues / bug reports 
`category` = "ropengov" or "related". Former are projects directly under rOpenGov umbrella while latter are other projects associated with rOpenGov in a way or another.  
`tutorial` = "true" or "false", indicates whether a HTML tutorial for package basic usage is available or not. This entry in the YAML front matter is updated automatically by the site building rake task.  

Project markdown-files are primarily used to define 

1. Where package tutorial files are searched from
1. To build the tables on rOpenGov [Project page](http://ropengov.github.io/projects/)

----

### Project management

[Rakefile](https://github.com/rOpenGov/ropengov.github.io/blob/jekyll-incorporated/Rakefile) used to build the rOpenGov website has a couple of tasks that can be used to work with included projects.

#### Listing available projects and tutorials

Projects included in the site `_projects` directory can be listed by running

```
rake projects:list
```

Furthermore, this task will look for a URL to project GitHub repository in order to look for a package Rmd-vignette that can be used to generate a tutorial web page. 


Project markdown files in the site `_projects` directory can be generated from the `_projects/master.list` file based on the R package DESCRIPTION files with:

```
rake site:projecttable
```


#### Generating tutorial pages from package vignettes

If a Rmd-vignette is found in the GitHub-repo, it can be used to build a tutorial web page that is included in rOpenGov main web site. The task can be triggered by:

```
rake projects:convert_tutorials
```

In summary, the task will do the following:

1.