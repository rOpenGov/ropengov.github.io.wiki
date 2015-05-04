# Writing a blog post

1. .Rmd posti kansioon _Rmdposts
2. ajoin komennon kansion juuressa `./_knitposts.R`
3. ajoin uudestaan `rake site:run_dev` ja postaus näkyi kuvinen päivineen 
4. "rake site:publish" Joonan ohjeiden kohdan 8 mukaisesti muutokset vielä site-development branchiin

## Example post



    ---
    layout: post
    title:  "fmi-package published"
    date:   2014-09-29 21:53:45
    categories: general
    draft: false

    excerpt: "This post will demostrate the use of fmi-package"

    author:
      name: Markus Kainu
      image: markus.jpg
    ---

    This is an R Markdown document. Markdown is a simple formatting syntax for authoring HTML, PDF, and MS Word documents. For more details on using R Markdown see <http://rmarkdown.rstudio.com>.

    When you click the **Knit** button a document will be generated that includes both content as well as the output of any embedded R code chunks within the document. You can embed an R code chunk like this:

    ```{r}
    summary(cars)
    ```

    You can also embed plots, for example:

    ```{r, echo=FALSE}
    plot(cars)
    ```

    Note that the `echo = FALSE` parameter was added to the code chunk to prevent printing of the R code that generated the plot.

    [jekyll-gh]: https://github.com/mojombo/jekyll
    [jekyll]:    http://jekyllrb.com

### Redistributing blog post in social media

**Do not forget `#rstats`-hastag!**
