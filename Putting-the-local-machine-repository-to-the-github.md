# Init and commit to the local repos
```console
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git init
Initialised empty Git repository in /var/www/localhost/public_html/.git/
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git init -b main
error: unknown switch `b'
usage: git init [-q | --quiet] [--bare] [--template=<template-directory>] [--shared[=<permissions>]] [<directory>]

    --template <template-directory>
                          directory from which templates will be used
    --bare                create a bare repository
    --shared[=<permissions>]
                          specify that the git repository is to be shared amongst several users
    -q, --quiet           be quiet
    --separate-git-dir <gitdir>
                          separate git dir from working tree

maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git add .
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git commit -m
error: switch `m' requires a value
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git commit

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect e-mail address (got 'maxwkf@maxwkf-ThinkPad-P14s-Gen-1.(none)')
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git commit -m "Initial configuration for laravel"

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: unable to auto-detect e-mail address (got 'maxwkf@maxwkf-ThinkPad-P14s-Gen-1.(none)')
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git config user.email maxwkf@gmail.com
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git config "Max Wong"
error: key does not contain a section: Max Wong
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git config user.name "Max Wong"
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git commit -m "Initial configuration for laravel"
```

# Push to the GitHub
I need to create a repos before I can successfully do the following actions.
```console
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git remove add origin https://github.com/maxwkf@gmail.com/laravel.git
git: 'remove' is not a git command. See 'git --help'.

The most similar command is
        remote
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git remote add origin https://github.com/maxwkf@gmail.com/laravel.git
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git remote -v
origin  https://github.com/maxwkf@gmail.com/laravel.git (fetch)
origin  https://github.com/maxwkf@gmail.com/laravel.git (push)
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push
fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin master

maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin master
fatal: unable to access 'https://github.com/maxwkf@gmail.com/laravel.git/': The requested URL returned error: 400
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin ^C
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin https://github.com/maxwkf@gmail.com/laravel.git
fatal: invalid refspec 'https://github.com/maxwkf@gmail.com/laravel.git'
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin
fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin master

maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin master
fatal: unable to access 'https://github.com/maxwkf@gmail.com/laravel.git/': The requested URL returned error: 400
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin https://github.com/maxwkf/laravel.gi
fatal: invalid refspec 'https://github.com/maxwkf/laravel.gi'
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin https://github.com/maxwkf/laravel.git
fatal: invalid refspec 'https://github.com/maxwkf/laravel.git'
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git remote add origin https://github.com/maxwkf/laravel.git
fatal: remote origin already exists.
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git remote set-url https://github.com/maxwkf/laravel.git
usage: git remote set-url [--push] <name> <newurl> [<oldurl>]
   or: git remote set-url --add <name> <newurl>
   or: git remote set-url --delete <name> <url>

    --push                manipulate push URLs
    --add                 add URL
    --delete              delete URLs

maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git remote set-url origin https://github.com/maxwkf/laravel.git https://github.com/maxwkf@gmail.com/laravel.git
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git remote -v
origin  https://github.com/maxwkf/laravel.git (fetch)
origin  https://github.com/maxwkf/laravel.git (push)
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push
fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin master

maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin master
remote: Repository not found.
fatal: repository 'https://github.com/maxwkf/laravel.git/' not found
maxwkf@maxwkf-ThinkPad-P14s-Gen-1:/var/www/localhost/public_html$ git push --set-upstream origin master
Enumerating objects: 165, done.
Counting objects: 100% (165/165), done.
Delta compression using up to 8 threads
Compressing objects: 100% (144/144), done.
Writing objects: 100% (165/165), 710.75 KiB | 5.26 MiB/s, done.
Total 165 (delta 20), reused 0 (delta 0)
remote: Resolving deltas: 100% (20/20), done.
To https://github.com/maxwkf/laravel.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```