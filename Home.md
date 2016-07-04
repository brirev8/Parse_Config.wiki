# Welcome to the Parse_Config wiki!

**Purpose:** Allows a consumer to parse a simple configuration file in the form: "key = value".

Run from terminal:

_php parseConfig.php_

The script will accept an optional "-f" option for a user-defined file path to a configuration text.

Example:

_ php parseConfig.php -f ~/Desktop/config.txt_

If this option is not used, the program will automatically use the test "config.txt" inside the project.