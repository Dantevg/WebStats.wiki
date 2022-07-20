# Questions and things that can go wrong
TODO: add more possible issues / questions

### Default config file, webpage only shows `Player`?
Make sure that the scoreboard objectives are actually being populated. WebStats itself does not gather statistics, it merely collects and displays them.  
The default config file will gather all scoreboard objectives, but if you do not have any plugins or datapacks (like [VanillaTweaks](https://vanillatweaks.net/picker/datapacks/) track (raw) statistics) that fill the scoreboard, the statistics page will also be empty.

### HTTPS?
If you have a webpage served over HTTPS, it cannot read data from HTTP connections. To get around this, it may be possible to set up WebStats to use HTTPS. It is not easy for a plugin to support HTTPS. There are a couple situations we can distinguish:
- **Without domain**: It is not possible to set up TLS in this situation, simply because the TLS certificate is tied to a hostname / domain.
- With **own domain**:
  - You **have web hosting**: [Reverse proxy](#reverse-proxy).
  - You have **no web hosting** (also services like Wix, Squarespace): [Native HTTPS](#native-https).

If you serve everything with the internal web server, there is nothing that requires HTTPS, so you may as well leave it plain HTTP.

#### Reverse proxy
If you have your own hosting (regardless of if you use it for WebStats), you can set up a reverse proxy. The following is an example Nginx configuration (thanks to [@coco0305](https://github.com/coco0325) for the example in [this issue](https://github.com/Dantevg/WebStats/issues/12#issuecomment-976046513)):
```nginx
location /stats.json {
    proxy_pass http://ip:port/stats.json;
}

location /online.json {
    proxy_pass http://ip:port/online.json;
}
```

You need to configure the [`index.html`](https://github.com/Dantevg/WebStats/blob/master/src/resources/index.html) so that it reads from this proxy, replace the `ip` and `port` fields with something like this:
```javascript
const stats = new WebStats({
    // required:
    table: ...,
    connection: new Connection({
        all: "yourdomain.com/path/to/reverseproxied/stats.json",
        online: "yourdomain.com/path/to/reverseproxied/online.json",
    }),
    // optional:
    ...
})
```
If you are using the internal web server of the plugin, you can place this `index.html` at `plugins/WebStats/resources/index.html` (create the resources folder if it does not already exist). Note that this file now does not get updated when you update the plugin, so you need to take care of that manually (`index.html` does not change every update, don't worry).

#### Native HTTPS
From version 1.8 on, WebStats will support serving the stats and `index.html` over HTTPS. The main problem here is getting (and renewing) a certificate. More documentation will come once WebStats 1.8 is out.