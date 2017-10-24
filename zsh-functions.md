## Commit and push repository to GitHub in one command
```Bash
function ggi() {
    git init
    mit
    git add .
    git commit -m "🌅 initial commit"
    git remote add origin $(osascript -e 'tell application "Safari" to return URL of front document')
    git push -u origin master
}
```

Say I created some project and wrote some code in it or added a simple README with some text in it. I then go on to create a [new GitHub repository](https://github.com/new) and give it a name. After that I just run this `ggi` command.

It will initialise my current directory with git if it wasn't already. It will then call this function :

```Bash
function mit() {
  license-up Nikita Voloboev nikitavoloboev.xyz
  git add LICENSE
  git commit -m 'MIT license'
}
```

Which using [this CLI tool](https://github.com/nikitavoloboev/license-up), will create a license file and git commit it. After that it will add all the remaining files with a commit message you like, take the URL of my current browser window which will be at the newly created repository, point the local git repo to push there and push it.

And thus in one command I initialised and pushed the repo. To create a new repo quickly I use [this Alfred workflow](https://github.com/nikitavoloboev/alfred-ask-create-share).

## Commit all with ✨
I use this command really often.

```Bash
function ggs() {
    git add .
    git commit . -m '✨'
    git push
}
```

It will simply add all files and commit them. I don't use this when working with code but for making some changes or for updating this dotfiles repo for example, I just use this. Saves a lot of time.

## Clone current url in clipboard
```Bash
function gll(){
    git clone "$(pbpaste)"
}
```

I use this very often to quickly clone the URL that I copied from GitHub.

## Trash files / folders
A lot more safer than `rm -rf` files as you can always check out `~/.Trash` in cases of emergency or mistakes.

```Bash
function re(){
  mv "$1" ~/.Trash
}
```
