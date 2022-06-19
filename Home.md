欢迎使用mdserver-web软件,请查看说明,如果你有更好的想法，请提issue。


# Debian10安装FAQ
```
sudo sed -i 's/deb.debian.org/mirrors.ustc.edu.cn/g' /etc/apt/sources.list
apt update -y
apt install curl -y
```

#### 手动执行插件
~~~
cd /www/server/mdserver-web && python3 /www/server/mdserver-web/plugins/swap/index.py status 1.0

~~~

```
cd /www/server/mdserver-web && python3 /www/server/mdserver-web/plugins/varnish/index.py run_info
```

```
cd /www/server/mdserver-web/plugins/php && /bin/bash install.sh install 74
```

#### DEBUG[PHP]
```
cd /www/server/mdserver-web/plugins/php && sh -x /www/server/mdserver-web/plugins/php/versions/56/install.sh install
```

```
cd /www/server/mdserver-web && python3 /www/server/mdserver-web/plugins/php/index.py install_lib 53 {"name":"intl","version":"53","type":"1"}
```