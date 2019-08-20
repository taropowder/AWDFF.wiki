**本虚拟机为弱口令,如部署服务请一定修改密码**
# 密码
## ssh
* root 密码 root
* awdff 密码 awdff
## 后台管理员密码
*  awdff 密码 awdff

新手指南
# 默认为桥接模式,首先找到其ip地址
由于显示出虚拟网卡较多,虚拟机中查看时候可能会将我们需要的ip地址顶到最上端,故建议采用`ifconfig | grep inet`命令,
![](http://img.taropowder.cn/1566271474.png?imageMogr2/thumbnail/!70p)      
找到ip地址`172.16.253.134`     
# 开始比赛
访问这个地址     
为了方便联系,减少配置步骤,已经把赛题开启,注册账户可以直接开始比赛
## 注册账户
![](http://img.taropowder.cn/1566271670.png?imageMogr2/thumbnail/!70p)
## 登录账户
![](http://img.taropowder.cn/1566271796.png?imageMogr2/thumbnail/!70p)
## 加入队伍
我们可以在`公告`中找到队伍token,选择一个加入
![](http://img.taropowder.cn/1566271884.png?imageMogr2/thumbnail/!70p)
![](http://img.taropowder.cn/1566271922.png?imageMogr2/thumbnail/!70p)
## 开始攻击
我们可以在这里找到其他队伍的服务,选择一个开始攻击
![](http://img.taropowder.cn/1566271991.png?imageMogr2/thumbnail/!70p)
以这个dvwa为例,我们获取一下flag
### 登录
![](http://img.taropowder.cn/1566272072.png?imageMogr2/thumbnail/!70p)
### 命令注入
等级设置为low
![](http://img.taropowder.cn/1566272122.png?imageMogr2/thumbnail/!70p)
获取flag
![](http://img.taropowder.cn/1566272162.png?imageMogr2/thumbnail/!70p)
![](http://img.taropowder.cn/1566272180.png?imageMogr2/thumbnail/!70p)
### 提交flag
![](http://img.taropowder.cn/1566272214.png?imageMogr2/thumbnail/!70p)
成功后我们可以从这里看到自己的攻陷记录   
![](http://img.taropowder.cn/1566272253.png?imageMogr2/thumbnail/!70p)
排行榜也已经更新   
![](http://img.taropowder.cn/1566272270.png?imageMogr2/thumbnail/!70p)

## 防御
### ssh登录
从这里可以看到ssh用户名密码
![](http://img.taropowder.cn/1566272547.png?imageMogr2/thumbnail/!70p)  
你可以利用`xshell`,`putty`等ssh客户端登录,为了方便我这里直接用命令行演示
![](http://img.taropowder.cn/1566272697.png?imageMogr2/thumbnail/!70p)
成功ssh进入服务,我们可以直接在容器内更改,也可以用sftp将网站拖下来审计修复后再传上去

# 后台管理
用管理员账户登录进入后台   
url为你的ip后加上`admin`   
用户名密码我们前文提到过   
![](http://img.taropowder.cn/1566272917.png?imageMogr2/thumbnail/!70p)
在后台我们可以管理一些比赛信息,这里我们主要介绍当选手无法恢复服务重置服务的步骤
点击题目实例   
![](http://img.taropowder.cn/1566273025.png?imageMogr2/thumbnail/!70p)
选择要重启的题目,点击进入后点击右下角的黄色按钮    
![](http://img.taropowder.cn/1566273080.png?imageMogr2/thumbnail/!70p)
即可对此队伍的题目进行重启

