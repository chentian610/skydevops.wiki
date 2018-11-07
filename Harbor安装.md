# 一、 Centos 7环境配置
1. 关闭防火墙，方便镜像调用<br>
`systemctl stop firewalld`<br>
`systemctl disable firewalld`<br>
2. 增加域名解析（如果有https域名请略过）<br>
在新版的docker中需要使用https协议，https需要域名，这里以skydevops.com为例子<br>
**修改host文件 **<br>
`vim /etc/hosts`<br>
修改下面的内容，wq保存 <br>
`127.0.0.1   localhost skydevops.com localhost4 localhost4.localdomain4`<br>
<br>