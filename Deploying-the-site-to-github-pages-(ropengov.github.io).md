All the editing of the website is done in branch `jekyll-incorporated`. Note that this is just a regular branch which is not processed by Jekyll when you push it to origin. Only `master`-branch is processed by Jekyll, but **never edit `master` as all the edits to it will be lost upon next deployment**. To deploy changes in `jekyll-incorporated`, run a rake task: 

```
rake site:publish
```

After the deployment, remember also to commit your changes to `jekyll-incorporated` and push those to origin.