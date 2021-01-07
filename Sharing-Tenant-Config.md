Once your tenant settings are saved in Sportal, a `tenantData.tdf` file is generated along side your `sportal.exe` executable. This file is a specific configuration for whatever tenant you have configured Sportal for.  

This means that if you have configured Sportal for a team tenant for example, you can simply send this `tenantData.tdf` file to anyone who would ALSO like to use Sportal with the same tenant, they place it beside their executable overwriting any other file that may exist, and upon launching the Sportal executable, they should be able to login to the same tenant with no additional configuration needed.

**IMPORTANT: The `tenantData.tdf` file does contain sensitive information (certificate public and private keys), so they should be stored/treated carefully!**