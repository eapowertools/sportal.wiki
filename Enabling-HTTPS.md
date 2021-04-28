If you would like to run sportal over a secure connection, it is possible to pass in a certificate that'll be used to serve sportal over a HTTPS connection.

Use the `--certificate` flag or `-c` followed by the path to the certificate, then the password.

Example: `>sportal.exe --certificate myCertificate.pfx certPassword` or `>sportal.exe -c myCertificate.pfx certPassword`

The certificate path is relative to the location of the sportal executable, or can be an absolute path. The certificate **MUST** be a .pfx file that is password protected and the password must follow the path in the command line arguments.

Also note that any special characters may need to be escaped depending on your operating system, for example `!` may have to be written as `\!`.

_NOTE:_ The default port when running over HTTPS is `8443` __**NOT**__ `8080`. You can override this with the `--port` command line argument.  
