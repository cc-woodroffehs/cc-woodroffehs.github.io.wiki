## Adding items to the top navbar
The navbar is divided intro three sections in files
* "/_data/navbarLeft.yml"
* "/_data/navbarRight.yml"
* "/_data/navbarExtra.yml"

Items in navbarLeft and navbarRight are only shown when the screen is large (desktop or iPad Pro sized tablet).
* navbarLeft contains items that are on the left side of the school logo.
![http://i.imgur.com/4dQcQeG.png](http://i.imgur.com/4dQcQeG.png)

* navbarRight contains items that are on the rigth side of the school logo.
![http://i.imgur.com/Jzwo20P.png](http://i.imgur.com/Jzwo20P.png)

Items in navbarLeft and navbarRight are automatically put into the side menu aswell.
The pop out side menu follows this order when displaying items: navbarLeft, navbarRight, and navbarExtra
![http://i.imgur.com/9ZZcTMp.png](http://i.imgur.com/9ZZcTMp.png)
(Items in navbarExtra only appear in the side menu and never on the top bar)


When adding to any of the three files, it follows this format
```
- title: Example Title
  link: /link/to_file.html
```