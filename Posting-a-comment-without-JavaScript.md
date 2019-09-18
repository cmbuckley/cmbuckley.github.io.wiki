Thanks to [Staticman comment spam](https://github.com/cmbuckley/cmbuckley.github.io/pulls?q=is:pr+label:spam), I have had to enable [reCAPTCHA](https://developers.google.com/recaptcha/) on the blog.

I chose to use invisible reCAPTCHA, which is the least obtrusive to visitors when commenting, however it _does_ require JavaScript to use. There is a `<noscript>` version of reCAPTCHA, but the [invisible version is not supported](https://developers.google.com/recaptcha/docs/faq#does-recaptcha-support-users-that-dont-have-javascript-enabled). It seemed best to use the JavaScript version (but I added some tracking out of interest, which showed that no-one really visited the site without JavaScript enabled).

## Posting without JavaScript

In order to post a comment, you'll need to do the job of [Staticman](https://staticman.net/) yourself: create a pull request.

In the folder [_data/comments](https://github.com/cmbuckley/cmbuckley.github.io/tree/master/_data/comments), you can see a number of folders where the name matches the post's `page.slug`. If the post folder doesn't exist, you'll need to create the correct folder name.

You can then create a YAML file with any name, as long as the content is as follows:

```
name: Your Name
comment: Your comment
date: TIMESTAMP
```

In this, `TIMESTAMP` must be a Unix timestamp. A timestamp can be obtained from https://www.unixtimestamp.com/.

Once you've created this comment file, [create a pull request](https://github.com/cmbuckley/cmbuckley.github.io/compare)!