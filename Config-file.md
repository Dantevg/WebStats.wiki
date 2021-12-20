At first startup, the config file is created. Be sure to also look there as it
contains the default values and the format in which the file is expected. By
default it only enables the scoreboard source, and it will use all objectives.

- [General](#General-configuration)
- [Scoreboard](#Scoreboard-source)
- [Database](#Database-connectivity)
- [PlaceholderAPI](#PlaceholderAPI-connectivity)

# General configuration
### port <sub><sup>since v1.0</sup></sub>
The port number to use. Set this to the port you opened in [[getting Started]] step 2.
> Example:
> ```yaml
> port: 8080
> ```

### columns <sub><sup>since v1.5</sup></sub>
A list of columnn names, to specify a custom column order. Columns not present
in this list will be hidden (you don't need to specify the 'player' column; it
is always present, and always as the first column). By default, all columns
are displayed in alphabetical order.
> Example: this will only display the columns with names *Mine Diamond*,
> *Biome* and *Deaths*, in that order. (these names correspond to scoreboard
> objectives / placeholder names / database items defined in their respective
> configuration sections)
> ```yaml
> columns: [Mine Diamond, Biome, Deaths]
> ```
> ![The columns "Player", "Mine Diamond", "Biome" and "Deaths"](https://github.com/Dantevg/WebStats/blob/master/img/config-columns.png)

# Scoreboard source
### objectives <sub><sup>since v1.1</sup></sub>
The list of scoreboard objectives to collect. `*` means all objectives.
> Example: this will add the scoreboard objectives called *Deaths* and
> *Mine Diamond*
> ```yaml
> objectives: [Deaths, Mine Diamond]
> ```

# Database connectivity
### database <sub><sup>since v1.4</sup></sub>
The configuration for the MySQL database connectivity: (TODO)
- `hostname`: if you use the database on the same server as your Minecraft
  server, this will be `localhost`. Otherwise, this is the IP or URL to the
  database server.
- `username` and `password`: you know what to do.
- `config`: a list of database-table configurations. Each item contains:
  - `database`: the name of the database to use.
  - `table`: the name of the table within the database to use.
  - `convert`: a list of conversion commands. Each item (each command) is
    in itself also a list of the command followed by its arguments. See the
    segment on database functionality for command-specific information. The
    `config.yml` contains an example usage which may be helpful.

# PlaceholderAPI connectivity
### placeholders <sub><sup>since v1.4</sup></sub>
The configuration for the PlaceholderAPI connectivity. The key of every entry
here specifies the placeholder to use, the value sets the displayed name.
> Example: This will add a column called *Biome* from the placeholder
> `%player_biome%`
> ```yaml
> placeholders:
>   '%player_biome%': Biome
> ```

### store-placeholders-database <sub><sup>since v1.5</sup></sub>
The name of the database to use for storing offline players' placeholders
(many placeholderAPI sources don't have data for offline players). When you
use this, you need to set the `hostname`, `username` and `password` fields
under the `database` config. (see above, you can leave the `config` option
commented out)
> Example: this is what our configuration looks like (with PebbleHost). If you
> have created a database called *customer_12345_mydatabase* with
> corresponding username and password, this will store the placeholder values
> of offline players in a table called *WebStats_placeholders* (it will create
> this table automatically)
> ```yaml
> database:
>   hostname: localhost
>   username: customer_12345_mydatabase
>   password: 'GYEXMn7dA$11Nvb9pWZt' # not my password, don't worry
> 
> store-placeholders-database: customer_12345_mydatabase
> ```