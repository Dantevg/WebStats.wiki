# Questions and things that can go wrong
TODO: add more possible issues / questions

### Default config file, webpage only shows `Player`?
Make sure that the scoreboard objectives are actually being populated. WebStats itself does not gather statistics, it merely collects and displays them.  
The default config file will gather all scoreboard objectives, but if you do not have any plugins or datapacks (like [VanillaTweaks](https://vanillatweaks.net/picker/datapacks/) track (raw) statistics) that fill the scoreboard, the statistics page will also be empty.

### Why does my permission placeholder does not appear?
If you use placeholders like `%luckperms_check_permission_webstats.*%` (any placeholder that contains a `.`), you need to replace all dots in the placeholder with `[dot]`. So, this example becomes `%luckperms_check_permission_webstats[dot]*%`.

The reason for this is that the YAML parser does not handle these keys well. Internally, WebStats will convert these placeholders to dots again so it shows the correct placeholder.

### HTTPS?
If you have a webpage served over HTTPS, it cannot read data from HTTP connections. To get around this, it may be possible to set up WebStats to use HTTPS. It is not easy for a plugin to support HTTPS. There are a couple situations we can distinguish:
- **Without domain**: It is not possible to set up TLS in this situation, simply because the TLS certificate is tied to a hostname / domain.
- With **own domain**:
  - You **have web hosting**: [Reverse proxy](#reverse-proxy).
  - You have **no web hosting** (also services like Wix, Squarespace): It is not (yet?) possible to use WebStats over TLS in this situation. The problem lies in renewing the TLS certificate, see issue [#23](https://github.com/Dantevg/WebStats/issues/23) for more information.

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

You need to configure the [`index.html`](https://github.com/Dantevg/WebStats/blob/master/src/main/resources/web/index.html) so that it reads from this proxy, replace the `host` field with something like this:
```javascript
const stats = new WebStats({
    // required:
    ...
    connection: new Connection({
        all: "yourdomain.com/path/to/reverseproxied/stats.json",
        online: "yourdomain.com/path/to/reverseproxied/online.json",
    }),
    // optional:
    ...
})
```
If you are using the internal web server of the plugin, you can place this `index.html` at `plugins/WebStats/web/index.html` (create the `web/` folder if it does not already exist). Note that this file now does not get updated when you update the plugin, so you need to take care of that manually (`index.html` does not change every update, don't worry).