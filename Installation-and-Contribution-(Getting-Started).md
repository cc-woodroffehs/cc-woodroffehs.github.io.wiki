## Want to start contributing? First you need to install everything.

## Windows
### Ruby
* Just download [this ](http://rubyinstaller.org/)and run it

### Git Bash
* Just download [this](https://git-scm.com/downloads) and run it.

* Open git bash, type "gem install jekyll"

## Mac (OS X)
* Open terminal and run

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
brew install git
gem install jekyll
```

### The Repo!
* Create a github account or login [here](https://github.com/login).
* Go [here](https://github.com/cc-woodroffehs/cc-woodroffehs.github.io/tree/testing)
* Click the fork button at the top right
* Open git bash on Windows or terminal on Mac and Linux and type \(replacing [YOUR USERNAME] with your username\) ``` git clone https://github.com/[YOUR USERNAME]/cc-woodroffehs.github.io  ```
* Navigate into the repo by typing ``` cd cc-woodroffehs.github.io  ```
* Run jekyll by typing ``` jekyll serve ```

### Open your browser and visit localhost:4000 to view your local version of the site.
* Now start coding!

## Made some changes that you want to push?
(We are switching from directly pushing to master to using PR since the team is growing)

(Currently Mrs. O'Connor, Graham Littlewood, and Jason Le are the only people allowed to merge a PR)
* Kill your jekyll server by going to the window that has it open and pressing "CTRL + C"
* Delete the _site folder
* Type ```git add -A```
* Type ```git commit -m "some update message"```
* Type ```git push```
* Now go back [here](https://github.com/cc-woodroffehs/cc-woodroffehs.github.io/tree/testing)
* Under the colorful bar click New Pull request and make a meaningful description of what you did and create a pull request!
* In some time, an editor will review your pr and deny, merge, or comment on it..

