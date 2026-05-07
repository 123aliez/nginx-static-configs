# Nginx Static Configs

Nginx configuration files for static file serving services.

## Services

| Service | Domain | Directory |
|---------|--------|-----------|
| file-static | `file.0131229.xyz` | `file-static/` |
| img-static | `img.hybaliez.com` | `img-static/` |

## Deploy

Copy the config file to Nginx conf.d directory, then reload:

```bash
sudo cp file-static/file.0131229.xyz.conf /usr/local/nginx/conf/conf.d/
sudo cp img-static/img.hybaliez.com.conf /usr/local/nginx/conf/conf.d/
sudo /usr/local/nginx/sbin/nginx -t && sudo /usr/local/nginx/sbin/nginx -s reload
```
