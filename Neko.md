# WIP (Ignore me)

If you just want to get it to Work, Read the Customized Description in the Template, and you should be good to go.

Here are the Sections where some "advanced" stuff is documented
- [Revoerse-Proxy Templates](##Reverse)
- [Custom Addons or Bookmarks](##Addons)
 
 
 
## Reverse



### NGINX Sample Config
```
server {
    server_name neko.example.com;
    listen 80;
    return 301 https://$server_name$request_uri;
}

server {
        listen 443 ssl http2;
        server_name neko.hof.bar;
        location / {
                        proxy_pass http://192.168.178.113:6530;
                        proxy_http_version 1.1;
                        proxy_set_header Upgrade $http_upgrade;
                        proxy_set_header Connection "upgrade";
                        proxy_read_timeout 86400;
                        proxy_set_header Host $host;
                        proxy_set_header X-Real-IP $remote_addr;
                        proxy_set_header X-Forwarded-For $remote_addr;
                        proxy_set_header X-Forwarded-Host $host;
                        proxy_set_header X-Forwarded-Port $server_port;
                        proxy_set_header X-Forwarded-Protocol $scheme;

        }
  }
```
 
 
 
## Addons



