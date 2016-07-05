# Welcome to the Parse_Config wiki!

## Purpose: 
> Allows a consumer to parse a simple configuration file in the form: "key = value".

### Set Up:
* Config.php in the root of the project will allow you to modify your specific environment variables. Including:

> $config['mysql.host'] = 'your_host';

> $config['mysql.dbname'] = 'parse_config';

> $config['mysql.username'] = 'username';

> $config['mysql.password'] = 'password';

* Create the database "parse_config".
* Run the sql dump script inside the project root.

### How to Run:

**Run from terminal:**

> $ _php parseConfig.php_

The script will accept an optional "-f" option for a user-defined file path to a configuration text.

> Example:

> $ _php parseConfig.php -f ~/Desktop/config.txt_

If this option is not used, the program will automatically use the test "config.txt" inside the project.

### Options:

> $configurationMapper = new ConfigurationMapper(DatabaseSettings::getMySqlPdo());

> $configValue = $configurationMapper->getByKey('debug_mode');