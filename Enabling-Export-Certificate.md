If you would like the ability to export the certificate used to generate the JSON Web Token, you are able to do this at runtime using a runtime flag.

Use the `--enablecertificateexport` flag.

Example: `>sportal.exe --enablecertificateexport`

A `Export Certificate` button will appear beside the tenant in the tenants list in the settings dialog. Clicking this will download the certificate to your local machine.

_NOTE:_ This is hidden behind a runtime flag because this should **NOT** be enabled by default. Exposing this to other users does pose a security threat.
