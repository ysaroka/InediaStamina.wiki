### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

[JSON validator](https://jsonlint.com) (https://jsonlint.com)

Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

You can also check crash reports, there may be errors in json files:

`%DayZserverDir%/profiles/crash_*.log` or `%DayZserverDir%/profiles/script_*.log`