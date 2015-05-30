## Q: Why are share counts are different than what they should be?

The main thing that can cause differences in share counts is different URL variants for the same post. For example, all of these URLs could represent the same blog post:

URL | Description
------|-----
http://www.example.com/my-post | Regular URL
https://www.example.com/my-post | HTTPS URL
http://example.com/my-post | without www.
https://example.com/my-post | HTTPS without www.
https://example.com/my-post/ | with an extra trailing slash
http://www.example.com/my-post?foo=abc | with query params
http://www.example.com/?p=45 | WordPress shortlink to post


Sometimes social networks are smart and combine counts of [canonical URLs](http://en.wikipedia.org/wiki/Canonical_link_element), and sometimes they do not combine them.

A good tool to figure out the "real" share count is [SharedCount.com](http://www.sharedcount.com/dashboard.php) where you can enter a URL and the tool will tell you what the social network APIs are reporting. Try a couple of possible URL variants with that tool and see if you can figure out if maybe there is more than one version of a post URL that has shares. I've found that users manage to share variations of URLs even when other version aren't promoted anywhere.

With the [WordPress Social Metrics Tracker plugin](https://wordpress.org/plugins/social-metrics-tracker/), you can configure it to check multiple versions of URLs and combine the share counts. Under **Configuration > Advanced URL / Domain Setup** there are some options which can help you capture more versions of your post URLs.

There's also an advanced feature which lets you set additional URLs to track using custom post fields (but I don't recommend that unless you're really comfortable working with code and understand what is happening under the hood of the SMT plugin).
