Some notes regarding coding with Visual Studio Code:

1. Obviously XDebug will need to be installed, and you will have to have a web server to run the code on. 
2. The following entries will have to be added to the php.ini file:

**Windows (Wamp64):**

<pre>
	[xdebug]
	zend_extension ="c:/wamp64/bin/php/php7.0.10/zend_ext/php_xdebug-2.4.1-7.0-vc14-x86_64.dll"

	xdebug.remote_enable = On
	xdebug.remote_autostart = On
	xdebug.profiler_enable = On
	xdebug.profiler_enable_trigger = On
	xdebug.profiler_output_name = cachegrind.out.%t.%p
	xdebug.profiler_output_dir ="c:/wamp64/tmp"
	xdebug.show_local_vars=0
</pre>

**Mac (MAMP): **

<pre>
[xdebug]
 
xdebug.default_enable=1
xdebug.remote_enable=1
xdebug.remote_handler=dbgp
xdebug.remote_host=localhost
xdebug.remote_port=9000
xdebug.remote_autostart=1

zend_extension="/Applications/MAMP/bin/php/php7.0.0/lib/php/extensions/no-debug-non-zts-20151012/xdebug.so"
</pre>

3. You need to setup a Virtual Host called "digiozphpportal" to your Development machine's host file:

<pre>
	&lt;VirtualHost *:80&gt;
		DocumentRoot "C:\wamp64\digiozphpportal\digiozphpportal\public"
		ServerName digiozphpportal
		ErrorLog "logs/digiozphpportal-error.log"
		CustomLog "logs/digiozphpportal-access.log" common
		&lt;Directory  "C:\wamp64\digiozphpportal\digiozphpportal\public"&gt;
			Options +FollowSymLinks
			AllowOverride all
			Require all granted
		&lt;/Directory&gt;
	&lt;/VirtualHost&gt;
</pre>

For Windows, your host file will be at "C:\Windows\System32\drivers\etc" in a file called "host". Just add this to that file:

<pre>
	127.0.0.1		digiozphpportal
</pre>

4. Your launch.json should look like this:

<pre>
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for XDebug",
            "type": "php",
            "request": "launch",
            "port": 9000,
            "log": true,
            "localSourceRoot": "http://digiozphpportal/"
        },
        {
            "name": "Launch currently open script",
            "type": "php",
            "request": "launch",
            "program": "${file}",
            "cwd": "${fileDirname}",
            "port": 9000
        }
    ]
}
</pre>

The URL you will use will now be this:

[http://digiozphpportal](http://digiozphpportal)