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
