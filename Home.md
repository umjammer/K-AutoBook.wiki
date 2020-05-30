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

----

# FAQ

## Q. I got error when the chrome driver creation

A. Use same version `Google Chrome.app`.

```sh
$ ./run.sh 
/Applications/Google Chrome.app/Contents/MacOS/Google Chrome
Traceback (most recent call last):
  File "./k_auto_book.py", line 123, in <module>
    _main()
  File "./k_auto_book.py", line 62, in _main
    _browser = _initialize_browser(_config)
  File "./k_auto_book.py", line 37, in _initialize_browser
    options=chrome_options)
  File "/Users/nsano/.virtualenvs/K-AutoBook/lib/python3.7/site-packages/splinter/browser.py", line 90, in Browser
    return get_driver(driver, *args, **kwargs)
  File "/Users/nsano/.virtualenvs/K-AutoBook/lib/python3.7/site-packages/splinter/browser.py", line 68, in get_driver
    raise e
UnboundLocalError: local variable 'e' referenced before assignment
```

 Caution! recently (80>?) chrome updates automatically even though old version chrome.app installed at different place.