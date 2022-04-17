WebStats has two commands that are there mainly for testing and debugging.

- **/webstats reload — reloads the plugin**  
  Mainly useful when changing the config file without having to restart the
  entire server every time.
- **/webstats debug — prints debug output**  
  When you report a bug, I may sometimes ask you to give me the output of this
  command. It reports which sources are active and their status. (beware: it
  also prints all loaded placeholder values, which may be a lot for large servers)