Alognside their new marketplace, Donalo also migrated the most relevant posts from the old blog to a new Wordpress saas account. To keep their SEO we added a bunch of redirections to their new blog post equivalents. These were implemented in Nginx in https://github.com/coopdevs/donalo/pull/78.

## Adding a new blog post redirect

To do that, first, create a new git branch off `master` (ask a dev if you're not confident enough).

Then, in [inventory/group_vars/all.yml](https://github.com/coopdevs/donalo/blob/master/inventory/group_vars/all.yml) append the id of the original post and its new URL under the `old_blog_posts_redirects` list.

Now open a pull request and ask a dev to review, merge and provision these changes.

## Adding a new tag redirect

Some of the tags are also redirected. To add a new one, proceed with a new branch as above. Then, provide the tag name and its new URL under the `old_blog_tags_redirects` list.

As above, open a pull request and ask a dev to review, merge and provision these changes.

## Removing a redirect

Simply do the reverse. Branch off `master`, remove the entry from either `old_blog_posts_redirects` or `old_blog_tags_redirects`, open a PR and ask a dev to take it from there.