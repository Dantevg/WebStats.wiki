# Questions and things that can go wrong
TODO: add more possible issues / questions

### Default config file, webpage only shows `Player`?
Make sure that the scoreboard objectives are actually being populated. WebStats itself does not gather statistics, it merely collects and displays them.  
The default config file will gather all scoreboard objectives, but if you do not have any plugins or datapacks (like [VanillaTweaks](https://vanillatweaks.net/picker/datapacks/) track (raw) statistics) that fill the scoreboard, the statistics page will also be empty.

### HTTPS?
At the moment, the plugin itself does not support HTTPS, which means that the webpage cannot be served over HTTPS. This is something that is planned for the future.

In the meantime if you really want HTTPS, you may be able to set up a reverse proxy manually, but only if you don't have shared hosting. The following is an example Nginx configuration (thanks to [@coco0305](https://github.com/coco0325) for the example in [this issue](https://github.com/Dantevg/WebStats/issues/12#issuecomment-976046513)):
```nginx
location /stats.json {
    proxy_pass http://ip:port/stats.json;
}

location /online.json {
    proxy_pass http://ip:port/online.json;
}
```
Note that additional configuration will be required.