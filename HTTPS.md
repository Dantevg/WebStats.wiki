It is possible to use HTTPS for WebStats, although it can be hard to set up and it is not always necessary (the data from WebStats is not sensitive). If you serve everything with the internal web server (using the `serve-webpage` config option), you do not need HTTPS. In this situation, it is easier to not bother setting up HTTPS. But if you use WebStats on an external webpage served over HTTPS, the WebStats data must be served over HTTPS as well. There are a couple situations we can distinguish:
- **Without domain name**: It is not possible to set up TLS in this situation, simply because the TLS certificate is tied to a hostname / domain.
- With **your own domain**, **with web hosting** and access to the server configuration: [Reverse proxy](#reverse-proxy). This is the recommended solution, if possible.
- With **your own domain** and **access to its DNS settings** (also services like Wix, Squarespace): [In-plugin HTTPS](#in-plugin-https).

## Reverse proxy
If you have your own hosting (regardless of if you use it for WebStats), you can set up a reverse proxy. The following is an example Nginx configuration (thanks to [@coco0305](https://github.com/coco0325) for the example in [this issue](https://github.com/Dantevg/WebStats/issues/12#issuecomment-976046513)):
```nginx
location /stats.json {
    proxy_pass http://ip:port/stats.json;
}

location /online.json {
    proxy_pass http://ip:port/online.json;
}

location /tables.json {
    proxy_pass http://ip:port/tables.json;
}
```

You need to configure the [`index.html`](https://github.com/Dantevg/WebStats/blob/master/src/main/resources/web/index.html) so that it reads from this proxy. Also explicitly specify to use HTTPS in the host field:
```javascript
const stats = new WebStats({
    // required:
    ...
    host: "https://yourdomain.com/path/to/reverseproxy",
    // optional:
    ...
})
```
If you are using the internal web server of the plugin, you can place this `index.html` at `plugins/WebStats/web/index.html` (create the `web/` folder if it does not already exist). Note that this file now does not get updated when you update the plugin, so you need to take care of that manually (`index.html` does not change every update, don't worry).

## In-plugin HTTPS
Since version 1.9, it is possible for WebStats to serve its content over HTTPS. Be warned, though, that this method is still quite a hassle and requires maintenance multiple times a year; you should only use this when you have no other option. Make sure to read all steps before starting!

Upcoming version 1.11 will likely contain a more automated way of achieving this.

1. **Setting up a subdomain**  
   In your domain's DNS settings, add a subdomain with an A record pointing to your Minecraft server's IP.
2. **Getting a certificate**  
   You need to get a TLS certificate for the subdomain. One way to get one is from Let's Encrypt via certbot using DNS validation:
   ```
   sudo certbot certonly --manual --preferred-challenges dns
   ```
3. **Combine the keys into a PKCS12 file**  
   Once you have `fullchain.pem` and `privkey.pem` files, you need to combine them into a PKCS12 file with a command like the following: (make sure to change the paths to the files)
   ```
   sudo openssl pkcs12 -export -out webstats.p12 -in /etc/letsencrypt/live/your.sub.domain/fullchain.pem -inkey /etc/letsencrypt/live/your.sub.domain/privkey.pem -name webstats
   ```
4. **Upload the p12 file**  
   Place the p12 file from the previous step in `plugins/WebStats/`.
5. **Update config file**  
   In `config.yml`, uncomment the `http` section and enter the name of the p12 file and its password.

You have now set up HTTPS within the plugin. You yourself are responsible for renewing the certificate! WebStats cannot do that for you. When renewing the certificate, you need to re-do steps 2, 3 and 4 each time and reload WebStats afterwards using `/webstats reload`.