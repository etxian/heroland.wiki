#猴子都能学会的git简易教程

## 如何下载网上的代码？
在命令行敲
```
git clone https://github.com/etxian/heroland.git
```

## 如何更新当前代码库？
在heroland目录下敲
```
git pull
```

## 如何提交当前代码?
1. 修改文件后,在heroland目录下敲下面命令来添加所有修改文件
```
git add .
```

1. 敲下面命令来提交到本地代码库
```
git commit -m "提交内容"
```
注意：引号内的提交内容可以自己更改，最好说明自己改了啥！
1. 敲下面命令来推送到远程代码库
```
git push
```
如果碰到说什么rejected,那说明别人在你提交前提交了代码，就用`git pull`更新一下先！如果`git pull`之后`git push`依然出错，很有可能是发生了代码冲突！请联系ET或放弃更改！
