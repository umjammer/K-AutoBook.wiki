Welcome to the K-AutoBook wiki!

# How To

## list episode urls

at developper console

```javascript
var el = document.querySelectorAll('.series-episode-list-container');
var x = "";
el.forEach(function(el, i) {
  x += el.href + "\n";
});
console.log(x);
```

## reverse cat

use mac osx's `tail`

```shell
/usr/bin/tail -r copied_episode_urls.txt > ordered_episode_urls.txt
```