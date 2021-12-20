At first startup, the [config file](https://github.com/Dantevg/WebStats/blob/master/src/config.yml)
is created. Be sure to also look there as it contains the default values and
the format in which the file is expected. By default it only enables the
scoreboard source, and it will use all objectives.

- [General](#General-configuration)
- [Scoreboard](#Scoreboard-source)
- [Database](#Database-connectivity)
- [PlaceholderAPI](#PlaceholderAPI-connectivity)

# General configuration
### port
<sup>(since v1.0)</sup>  
The port number to use. Set this to the port you opened in [[getting Started]] step 2.
> Example:
> ```yaml
> port: 8080
> ```

### columns
<sup>(since v1.5)</sup>  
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
> Player | Mine Diamond | Biome | Deaths
> -------|--------------|-------|-------
> 
> ![The columns "Player", "Mine Diamond", "Biome" and "Deaths"](https://github.com/Dantevg/WebStats/blob/master/img/config-columns.png)

# Scoreboard source
### objectives
<sup>(since v1.1)</sup>  
The list of scoreboard objectives to collect. `*` means all objectives.
> Example: this will add the scoreboard objectives called *Deaths* and
> *Mine Diamond*
> ```yaml
> objectives: [Deaths, Mine Diamond]
> ```

# Database connectivity
### database
<sup>(since v1.4)</sup>  
The database credentials, as used by both the MySQL database connectivity
and the placeholder storer. You can use multiple databases, as long as they
are located on the same machine. (this was just convenience, open an issue
if you want multiple databases on multiple machines)

##### database.hostname
If you use the database(s) on the same server as your Minecraft server, this
will be `localhost`. Otherwise, this is the IP or URL to the database server.

##### database.username & database.password
You know what to do.

##### database.config
A list of database-table configurations. This item is specific to the MySQL
connectivity, the placeholder storer does not use this. To enable the MySQL
source, uncomment this. Each item contains:
- `database`: the name of the database to use.
- `table`: the name of the table within the database to use.
- `convert`: a list of conversion commands. See the wiki page on
  [[MySQL database connectivity]] for command-specific information. The
  `config.yml` contains an example usage which may be helpful.
> Example: This will connect to localhost with given username and
> password. On request, the table 'mytable' in database 'mydatabase'
> is loaded. First, the JSON in column 'value' is read and the value
> in each key of the object is stored in the corresponding column.
> Then, the UUIDs in column 'id' are converted to player names and
> the column is renamed to 'Player'.
> ```yaml
> database:
>   hostname: localhost
>   username: mydatabaseuser
>   password: mypassword123
>   config:
>     - database: mydatabase
>       table: mytable
>       convert:
>         - [json, value]
>         - [uuid, id]
> ```
> With this config, the following database table:
> id                                   | value
> :------------------------------------|:-------------------------------------------------
> 8fe4d255-bdb4-48fc-a364-e8c94a22b421 | <pre lang="json">{"exp": 42.0, "offlineExp": 0.0}</pre>
> 8fe4d255-bdb4-48fc-a364-e8c94a22b421 | <pre lang="json">{"money": 0.0}</pre>
> 069a79f4-44e9-4726-a5be-fca90e38aaf5 | <pre lang="json">{"exp": 16.0, "offlineExp": 16.0}</pre>
> 
> Is converted to this output on the webpage:
> Player     | exp  | offlineExp | money
> -----------|------|------------|------
> RedPolygon | 42.0 | 0.0        | 0.0
> Notch      | 16.0 | 16.0       |

# PlaceholderAPI connectivity
### placeholders
<sup>(since v1.4)</sup>  
The configuration for the PlaceholderAPI connectivity. The key of every entry
here specifies the placeholder to use, the value sets the displayed name.
> Example: This will add a column called *Biome* from the placeholder
> `%player_biome%`
> ```yaml
> placeholders:
>   '%player_biome%': Biome
> ```

### store-placeholders-database
<sup>(since v1.5)</sup>  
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
>   username: customer_12345_mydatabaseuser
>   password: 'GYEXMn7dA$11Nvb9pWZt' # not my password, don't worry
> 
> store-placeholders-database: customer_12345_mydatabase
> ```