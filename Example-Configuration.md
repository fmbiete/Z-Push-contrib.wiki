We will configure Z-Push-contrib, step by step, so you will get a functional ActiveSync server with IMAP, CardDAV and CalDAV functionality.

In others page you will learn to configure the HTTP server, PHP backend or DAViCal.

If you want to contribute with another server or configuration feel free to it.

# Configuration Description
In your Z-Push-contrib you will find a lots of config.php files. One file for each backend and another one in the root foolder as the main configuration.

> Remember to never commit and push your config.php files.

# Main (Basic) Configuration
This file _(/config.php)_ contains the main configuration for Z-Push-contrib. We will only change some parameters, but you can look across the file for more options, it's pretty well documented.

**define('TIMEZONE', '');**

Here we will put our timezone. You will find the supported list in [PHP Timezones](http://www.php.net/manual/en/timezones.php)
> define('TIMEZONE', 'Europe/London');

**define('LOGLEVEL', LOGLEVEL_INFO);**

This parameter will set the log detail. It's safe to leave it as LOGLEVEL_INFO in a production system.
> define('LOGLEVEL', LOGLEVEL_INFO);

**$specialLogUsers = array();**

I use this option with my testing users. The users in this array will have a more detailed log, and in individual files. Pretty nice to debug in production.
> $specialLogUsers = array("test@domain.com","debug@domain.com");

**define('BACKEND_PROVIDER', '');**

Here we will choose the backend to use.
> define('BACKEND_PROVIDER', 'BackendCombined');

# Combined Configuration

# IMAP Configuration

# CalDAV Configuration

# CardDAV Configuration