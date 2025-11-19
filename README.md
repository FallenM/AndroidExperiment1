# 实验一 HelloWorld 实验报告

## 实验目的

下载Android Studio（版本自选，最新汉化较差），然后成功运行系统默认的工程（HelloWorld），并通过命令行形式上传到GitHub。

## 实验环境

Win11 + Android Studio 2025.1.3

## 第一部分 下载Android Studio

### 下载安装包

浏览器搜索Android Studio可以轻松找到官网下载最新版本。

### 安装并添加第一个项目

就安装。   

如果安装过程中有碰到下载不了什么的可能是网络访问不了外网，有时候配置了镜像都不一定有用，所我选择流量（因为校园网真的很烂）。

如果有惊无险通过了安装步骤（个人感觉最容易遇到问题），就建一个项目，虚拟机建议用middle或者small的，用高端了容易把笔记本干碎，反正我这个不插电省电模式打开Android Studio必死机，不开省电模式也是过一会再死机。    

## 第二部分 Github上传对应项目

### 上传注意事项

1.出于一个不知道什么原因的问题，找了半天没解决，就是一直不能通过HTTP或者SSH的验证，所以干脆关闭了验证直接上传（实际工作中不建议这样做）。     
2.本来是需要一个ignore文件来避免上传不必要的文件的，但是高版本的Android Studio自带忽视文件，太爽了。     
3.大概流程：在Github建立一个仓库-->在项目文件目录打开Git Bash初始化本地仓库后提交到本地-->连接远程仓库（git remote origin github@com:GitHub仓库的HTTP）后提交。     

## 总结

学会了使用Github来管理自己的项目，用MarkDown语言来编写README。
下载Android Studio并启动第一个HelloWorld项目，你已经是一个成熟的Android开发者了，现在独立完成一个超级大项目罢。
