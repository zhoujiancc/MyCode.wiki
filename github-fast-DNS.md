此时，我们需要加入github的host地址，接下来我们需要知道github.com和github.global.ssl.fastly.net域名对应的ip地址。
用浏览器访问 **IPAddress.com** 使用 IP Lookup 工具， 或者 http://tool.chinaz.com/dns ,（查询域名映射关系）
获得这个域名的ip地址，分别获得github.com和github.global.ssl.fastly.net对应的ip，比如192.168.xx.xx和185.31.17.xx。

> sudo nano /etc/hosts 
在打开的hosts文件中添加如下格式：

> 192.30.253.112 github.com

> 151.101.88.249 github.global.ssl.fastly.net

> 192.30.253.112 assets-cdn.github.com

保存hosts文件，修改hosts结束。

刷新DNS 使hosts生效
> sudo /etc/init.d/dns-clean start