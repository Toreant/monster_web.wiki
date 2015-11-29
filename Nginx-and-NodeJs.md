我用到了nginx作为nodejs的代理服务器，安装nginx很简单。  

- sudo apt-get update  
- sudo apt-get install nginx  

打开浏览器，输入localhost,显示nginx欢迎界面就是成功安装。  

## 作nodejs代理。  


所谓代理，就是，nginx接受所有的请求，接着把这些请求转发到nodejs程序上，就像这样一个中途岛。由于nodejs不能直接使用80端口，所以需要代理服务器转发请求。设置代理的方法很简单：

- sudo gedit /etc/nginx/sites-enabled/default
接着把下面的代码加到文件中(先把原本的内容删除)，  

```
server {
    	listen 80;

    	server_name monster.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```   

重启nginx 
- sudo service nginx restart 

打开浏览器，输入monster.com，显示正确的页面。  

接下啦，我们要配置ssl，因为这个社会的黑暗，我们需要对数据进行加密。Https(Http+secure),加密的Http协议，会对内容进行加密。 
配置ssl，需要ssl证书。（我们现在只是玩玩，所以不需要用到证书机构CA颁布的，我们可以自己颁布给自己）。  

### openssl 

Linux是自带openssl的，window下也可以通过xampp等软件，他们也会自带有openssl软件。 

- cd /etc/nginx/conf.d
- sudo openssl genrsa -des3 -out monster.key 1024
- sudo openssl req -new -key monster.key -out monster.csr
- sudo cp monster.key monster.key.org
- sudo openssl rsa -in monster.key.org -out monster.key
- sudo openssl x509 -req -days 365 -in monster.csr -signkey monster.key -out monster.crt 

接着配置nginx文件```/etx/nginx/sites-enabled```  

修改成一下代码  
```
server {
    	listen 443;

    	server_name monster.com;
	ssl on;
	ssl_certificate /etc/nginx/conf.d/monster.crt;
    	ssl_certificate_key /etc/nginx/conf.d/monster.key;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
重启nginx,打开浏览器，输入https://monster.com。