This document will outline how to renew the TLS Certificate on the DigitalOcean instance for HTTPS traffic to [mmcardle.ca](https://mmcardle.ca).

## Steps

1. Find the public IP via [DigialOcean](https://cloud.digitalocean.com/droplets/332194968/)
2. ssh into instance: `ssh root@{PUBLIC_IP}` (Password will be in LastPass)
3. Uncomment `#listen [::]:80;` and comment out `proxy_pass http://localhost:3000;` in `/etc/nginx/sites-enabled/my.website`
4. Ensure `snapd` is up to date: `sudo snap install core; sudo snap refresh core`
5. Run `sudo certbot renew`

## Common Errors

```
Certbot failed to authenticate some domains (authenticator: nginx). The Certificate Authority reported these problems:
  Domain: mmcardle.ca
  Type:   unauthorized
  Detail: {ADDRESS WAS HERE}: Invalid response from http://mmcardle.ca/.well-known/acme-challenge/{UUID WAS HERE}: 404

Hint: The Certificate Authority failed to verify the temporary nginx configuration changes made by Certbot. Ensure the listed domains point to this nginx server and that it is accessible from the internet.
```
The above error message usually indicates that `http` traffic was blocked by our NGINX configuration. Make sure that we uncommented `listen [::]:80;`.

## Useful Links

* [Certbot Instructions](https://certbot.eff.org/instructions?ws=nginx&os=ubuntufocal)