# How to use the Github Activity Tracker
1) Make sure you have the css.  The first is for Github icons and the second is for the widget
```html
<link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/octicons/2.0.2/octicons.min.css">
<link rel="stylesheet" href="{{"assets/css/github-activity.css" | relative_url}}">
```
2) Make sure you got the Javascript.  Mustache is for templating and the second is for the widget
```html
<script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/mustache.js/0.7.2/mustache.min.js"></script>
<script type="text/javascript" src="{{"assets/js/github-activity.js" | relative_url}}"></script>
```
3) Create a root tag and place it where you want your activity tracker.
```html
<div id="myAwesomeFeed" style="height: 500px;"></div>
```
4) Finally, create the feed at the bottom with.  You **MUST** include `username`, `repository`, and `selector`!
```html
<script>
GitHubActivity.feed({
    username: "msoe-sse",
    repository: "msoe-sse.github.io",
    selector: "#myAwesomefeed",  // Should match the tag id used above
    limit: 20  // Optional, you can remove this
});
</script>
```


5) You're done!