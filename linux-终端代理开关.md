.bashrc文件追加下面内容：

***
*  export proxy=http://username:passwd@ip:port;
*  alias setproxy="export https_proxy=$proxy; export http_proxy=$proxy; echo 'HTTP Proxy on';"
*  alias unsetproxy="unset http_proxy; unset https_proxy; echo 'HTTP Proxy off';"
***

如果密码中有特殊字符，需要使用%+16进制的ascll码
eg ： / => %2F