[Nginx docs](https://nginx.org/en/docs/)

## installation
[Here is a guide](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04)
## setup
Add the file
```
/etc/nginx/sites-available/tagcloud.online
```
with content:
```text

upstream tagcloud-server {
        server localhost:8080;
}

server {
    listen 80;
    server_name tagcloud.online;

    location / {
        proxy_pass http://tagcloud-server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}

```
Enable server block with:
```
sudo ln -s /etc/nginx/sites-available/tagcloud.online /etc/nginx/sites-enabled/
```
Restart nginx with
```
sudo service restart nginx
```
If it fails run:
```
sudo nginx -t
```
to print problems with nginx files.