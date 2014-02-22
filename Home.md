This wiki includes various instructions for developing the blog and rOpenGov R packages and contributing content.

# rOpenGov R packages

See the [rOpenGov package guidelines](https://github.com/rOpenGov/ropengov.github.io/wiki/rOpenGov-package-guidelines)

# rOpenGov Blog

## Quick-start

1. Set up your [[development environment|Setting up the development environment]].
1. Clone the website repo:
```
git clone git@github.com:rOpenGov/ropengov.github.io.git
cd ropengov.github.io
```
1. Checkout the development branch:
```
git checkout site-development
```
1. Install dependencies:
```
bundle install
```
1. Add/edit content.
1. Test the site by starting Jekyll
```
jekyll serve --watch
```
and by opening your browser at [http://localhost:4000](http://localhost:4000). Using the switch `--watch` ensures that all changes (except to `_config.yml`) you do while Jekyll is running are shown immediately.
1. Once the additions/edits are done, [[deploy the site|Deploying the site to GitHub pages (ropengov.github.io)]] using a custom Rakefile (**NOTE: this will overwrite everything in `master`-branch and all changes done manually to `master` will be lost)**:
```
rake site:publish
```
1. Finally, commit your changes to `site-development` and push the changes to origin. This stage is not needed in order to deploy the site, but it is needed for others to see the changes in the source files. 
```
# If you have new untracked files
git add [NEW FILES]
git commit -am "COMMIT MESSAGE"
git push
```

1. To browse your changes locally at [http://localhost:4000](http://localhost:4000), run
```
rake site:run_dev
```



## Development

1. [[Setting up the development environment]]
1. [[Running the site locally]]
1. [[Deploying the site to GitHub pages (ropengov.github.io)]]

## Content

1. Writing a blog post
1. Creating a new static page
1. [[Projects]]