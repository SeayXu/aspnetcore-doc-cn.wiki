##1.init local repository
```
mkdir aspnetcore-doc-cn
cd aspnetcore-doc-cn
git init
```

##2.add remote repository
```
#this repository address is origin repository which is forked,
#just use https protocol,do not use ssh protocol.
git remote add parent https://github.com/dotnetcore/aspnetcore-doc-cn.git

#this repository address is yourself repository,
#best to use ssh protocol.
git remote add origin git@github.com:SeayXu/aspnetcore-doc-cn.git
```

##4.pull remote repository
```
git pull parent dev
```

##5.commit local repository
```
git add -A
git commit -m "updated at:$(date '+%Y-%m-%d %H:%M:%S')"
```

##6.push remote repository
```
git push origin dev
```
