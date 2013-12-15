Jekyll-project includes [a Rakefile](https://github.com/rOpenGov/ropengov.github.io/blob/jekyll-incorporated/Rakefile) that contains few simple tasks that are helpful in managing the blog. Because of the way Jekyll treats tag `site.url`, using relative HTML linkpaths may be problematic. Liquid tag `{{ site.url }}` needs to point to different URLs depending whether the site is being run locally or deployed to the actual production environment (i.e. GitHub). Setting `site.url` is controlled as discussed [in this blog](http://www.jaredwolff.com/blog/jekyll-local-preview/).

### 1. Run Jekyll using development configuration

You can run Jekyll in development configuration locally by:

```
rake site:run_dev
```

This will set `site.url` to http://localhost:4000. Jekyll is also run using switch `--watch`. 

### 2. Run Jekyll using productions configuration

You can run Jekyll in production configuration (is it will be on GitHub) locally by:

```
rake site:run
```

This will set `site.url` to https://ropengov.github.com. Jekyll is also run using switch `--watch`. 