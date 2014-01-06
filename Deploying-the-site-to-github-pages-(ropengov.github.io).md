All the editing of the website is done in branch `jekyll-incorporated`. Note that this is just a regular branch which is not processed by Jekyll when you push it to origin. Only `master`-branch is processed by Jekyll, but **never edit `master` as all the edits to it will be lost upon next deployment**. To deploy changes in `jekyll-incorporated`, run a rake task: 

```
rake site:publish
```

This rake task will do the following:

1. Run Jekyll to generate a fresh `_site`.
1. Create a temporary directory and copy the content of `_site` into it.
1. `cd` to the temporary directory.
1. Create a new git repository into the temporary directory.
1. Add all the copied content of `_site` into the new git repository.
1. Commit everything using a timestamp as a commit message.
1. Add git@github.com:ropengov.github.io.git as a remote.
1. Push all the changes into the `master`-branch of the remote using `--force` switch.

After the deployment, remember also to commit your changes to `jekyll-incorporated` and push those to origin.