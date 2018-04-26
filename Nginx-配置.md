Nginx静态网页访问需要将访问的路径放到location上
  比如访问/home/demo/spec路径
http://server:port/spec访问时需要配置的location如下：
...
```
 location /spec {
   root /home/demo/;
   index index.htm index.html main.html;
 }
```
...

感觉配置在前的优先满足。

带正则表达式的没有试过：
```
location  / {
     root   /usr/local/nginx/html;
     index  index.html index.htm;
 }
```

```
 location ~ image {
     root   /var/www/;
     index  index.html;
 }
```
如果我们访问http://xx.com/image/logo.png。此时uri为"/image/logo.png"命中了普通匹配"/",也命中了正则匹配"~ image"，但是根据上述图片中匹配过程分析,最终是正则匹配生效。

所以最终访问地址为:/var/www/image/logo.png。如果你想最终的匹配路径为/var/www/logo.png可以把正则匹配中的"root   /var/www/";修改为"alias   /var/www/"
