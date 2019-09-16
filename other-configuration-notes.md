### global 

```
$ npm install -g typescript ts-node
$ npm install -g parcel-bundler
```
```
$ npm ls -g --depth 0
```
/usr/lib  
├── npm  
├── parcel-bundler  
├── ts-node  
└── typescript 

### vs code

name | value
------------ | -------------
*format on save* | true
*single quote* | true
*tab size* | 2

### ssh

```
$ ls -al ~/.ssh
$ ssh-keygen -t rsa -b 4096 -C "user@mail.com”
$ eval "$(ssh-agent -s)”
$ ssh-add -k ~/.ssh/id_rsa
$ cat ~/.ssh/id_rsa.pub
$ ssh -T git@github.com
```

### git

```
$ git config --global user.name "username"
$ git config --global user.email user@mail.com
$ git config --global core.editor "subl -w"
```
