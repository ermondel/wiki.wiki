### global 

```
$ npm install -g typescript ts-node
$ npm install -g parcel-bundler  
$ npm install -g create-react-app  
$ npm install -g serve  
```
```
$ npm ls -g --depth 0
```
/usr/lib  
├── npm  
├── parcel-bundler  
├── ts-node  
├── create-react-app  
├── serve  
└── typescript 

### vs code

_Extension:_ Prettier - Code formatter (Esben Petersen)  

name | value
------------ | -------------
*format on save* | true
*single quote* | true
*tab size* | 2

### git

```
$ git config --global user.name "username"
$ git config --global user.email user@mail.com
$ git config --global core.editor "subl -w"
```

### ssh
1. `mkdir ~/.ssh`
2. `ls -a -l ~/.ssh`
3. `ssh-keygen -t rsa -b 4096 -C "your@email.com"`
4. [enter]
5. [enter]
6. [enter]
7. `ls -a -l ~/.ssh`
```
$ .
$ ..
$ id_rsa
$ id_rsa.pub
```
8. `eval "$(ssh-agent -s)"`
```
$ Agent pid 999999
```
9. `ssh-add ~/.ssh/id_rsa`
```
$ Identity added: /home/%username%/.ssh/id_rsa (your@email.com)
```
10. `cat ~/.ssh/id_rsa.pub`
11. [copy key to clipboard]
12. github -> settings -> SSH and GPG keys -> New SSH key  
form title: any name  
form key: put your key  
13. `ssh -T git@github.com`
14. [yes]
```
$ ...
$ Hi username! You've successfully authenticated,   
$ but GitHub does not provide shell access.
```
