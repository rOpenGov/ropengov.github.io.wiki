This wiki includes various instructions for developing the blog and rOpenGov R packages and contributing content.

# rOpenGov R packages

See the [rOpenGov package guidelines](https://github.com/rOpenGov/guidelines-docs/blob/master/ropengov-guidelines/rOpenGov-package-guidelines.md)

# rOpenGov Blog

## Quick-start

1 - Set up your [[development environment|Setting up the development environment]].  
2 - Clone the website repo:  
```
git clone git@github.com:rOpenGov/ropengov.github.io.git
cd ropengov.github.io
```
3 - Checkout the development branch:  
```
git checkout site-development
```
4 - Install dependencies:  
```
bundle install
```
(if install does not pass, try running `bundle update` before googlin further)

5 - Add/edit content.  
6 - Test the site locally in [[development mode|Running the site locally]]  
```
rake site:run_dev
```
and by opening your browser at [http://localhost:4000](http://localhost:4000).  

7 - [[Deploy the site|Deploying the site to GitHub pages (ropengov.github.io)]] using rake (**NOTE: this will overwrite everything in `master`-branch and all changes done manually to `master` will be lost)**:
```
rake site:publish
```
8 - Finally, commit your changes to `site-development` and push the changes to origin.
```
# If you have new untracked files
git add [NEW FILES]
git commit -am "COMMIT MESSAGE"
git push
```

## Development

1. [[Setting up the development environment]]
1. [[Running the site locally]]
1. [[Deploying the site to GitHub pages (ropengov.github.io)]]

## Content

1. [[Writing a blog post]]
1. Creating a new static page
1. [[Projects]]