
If you just want to get it to Work, Read the Customized Description in the Template, and you should be good to go.

Here are the Sections where some "advanced" stuff is documented
- [Revoerse-Proxy Templates](#Reverse)
- [Custom Addons or Bookmarks](#Addons)
- [Run with Custom ip (br0)](#Custom-IP)
 
 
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

To add Custom Addons or Bookmarks, you first need to Overwrite the Path for the Configuration-File.
Create an New Path like that:

![Example Path image](https://raw.githubusercontent.com/Kippenhof/docker-templates/main/pictures/Docs/Neko/Path.png)
(You can customize the Name, Description & Host Path to your liking)

[CMD+C][CMD+V] Container Path: `/usr/lib/firefox/distribution/policies.json`

**Don't click done on the Template yet.**  
Open your Files and paste the Config on the Path you entered in **Host Path**.

Here are some Example Configs you can use **(YOU NEED TO RENAME THEM TO policies.json)**:

- [Surfshark, Ublock, Dark Reader, 600% Sound and Common Streaming-Services Bookmarks](https://raw.githubusercontent.com/Kippenhof/docker-templates/main/examples/neko/policies/1.json)
- [Just Ublock and Common Streaming-Services Bookmarks](https://raw.githubusercontent.com/Kippenhof/docker-templates/main/examples/neko/policies/2.json)

Or just paste [The Base File](https://github.com/m1k1o/neko/blob/master/.docker/firefox/policies.json) And Manipulate it to your likeings.


## Custom IP
1. Change the Network-Type from "Bridge" to "Custom: br0"
2. Change the Fixed IP Address and NEKO_NAT1TO1 to The IP of your liking.
3. Apply your Changes
4. You can now Access your Neko Instance on <Custom-Neko-IP>:8080 (This Port Can't be Changed, since Port Forwarding is handled differently in br0 Mode)
