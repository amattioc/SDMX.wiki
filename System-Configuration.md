1. _[Configuration file behaviour](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour)_ <br>
2. _[Configuration file location](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-location)_ <br>
3. _[Configuring logs](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuring-logs)_ <br>
4. _[Network settings](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings)_ <br>
5. _[Provider settings](https://github.com/amattioc/SDMX/wiki/System-Configuration#additional-providers)_ <br>
6. _[Other settings](https://github.com/amattioc/SDMX/wiki/System-Configuration#other-settings)_ <br>

## Configuration file behaviour
The configuration of the java library has impacts on the behaviour of all the connectors and can be modified by means of the [configuration.properties](https://github.com/amattioc/SDMX/blob/master/JAVA/configuration.properties) file.

The connector reads the configuration just once, when the java library is first loaded by the JVM.

## Configuration file location
The connector looks for the configuration file in the current directory first and, if the file is not found, it tries to read the **SDMX_CONF** environment variable. If this variable is not set or the file is not found again, a default configuration is applied (default configuration should fit most environments, anyway). 

## Configuring logs
The tracing level is set, by default, to **INFO** and writes to stdout. To modify it you can change some of the following parameters:

`SDMX.level = FINER` <br>
`### Logging configuration` <br>
`#handlers= java.util.logging.FileHandler` <br>
`handlers= java.util.logging.ConsoleHandler` <br>
`java.util.logging.ConsoleHandler.level = FINER` <br>
`java.util.logging.ConsoleHandler.formatter = java.util.logging.SimpleFormatter` <br>

You can modify the trace level, format and destination. Refer to the Java Util Logging documentation for details.
## Network settings
If you have to use the connectors through a proxy, you can instruct the conncectors about it. If you have just a proxy in your environment, the **http.proxy.default** key should fit all your needs. However, if needed, you can also specify different provider URLs for different proxies, adding **http.proxy.name0**, **http.proxy.name0.urls**, **http.proxy.name1**, **http.proxy.name1.urls**, etc.
<br><br>
`#### Network configuration` <br>
`http.proxy.default = yourProxyHostDefault:yourProxyPortDefault` <br>
`http.proxy.name0 = yourProxyHostname0:yourProxyPort0` <br>
`http.proxy.name0.urls = sdw-wsrest.ecb.europa.eu,stats.oecd.org, ... ` <br>

If your proxy needs **authentication** (we only support kerberos and basic type), you can specify it by the following entries:

**KERBEROS**

`http.auth.preference = Kerberos  ` <br>
`java.security.krb5.conf = yourKRB5ConfigurationFile` <br>
`java.security.auth.login.config = yourJAASLoginConfigurationFile` <br>

**BASIC**

`http.auth.preference = basic ` <br>
`http.auth.user = yourDomain\\yourUser (OPTIONAL)` <br>
`http.auth.pw = yourPassword (OPTIONAL)` <br>

> NOTE about basic authentication:  <br>
> It is not advisable to leave the password in a plain text file. For this reason, if basic auth is configured, but user and password fields are not filled, the connector will interactively ask for proxy credentials at startup.

### HTTPS and certificates

If a provider uses the **HTTPS** protocol and the certificate is not accepted by default by JAVA, the Java Virtual Machine can be instructed 
for using a keystore where the provider certificates have been loaded. In this case you can use the following configuration property:

`javax.net.ssl.trustStore = full/path/to/your/KeyStore`

You can also specify the type of trust store that you use:

`javax.net.ssl.trustStoreType = PREFERRED_TYPE`

If you want to temporarily disable certificate check (this is useful for testing purposes, but **not advisable** in general), you can do it using the following property:

`ssl.disable.cert.check = false`

### Timeouts

By default all network timeouts (read and connect) are set to 0 (that means no timeout). If you want to override the timeouts for all connectors you can use the **read.timeout** and **connect.timeout** properties. E.g.:

`# set 60 seconds` <br>
`connect.timeout = 60000` <br>
`read.timeout = 60000`

## Additional Providers

Additional providers can be configured by creating a [providers.properties](https://github.com/amattioc/SDMX/blob/master/JAVA/src/main/resources/it/bancaditalia/oss/sdmx/util/providers.properties)
file. The following locations will be scanned in sequence for the file:
* Any folder included in the Java classpath
* The location defined by the Java system property "sdmx.providers.properties", if defined
* The current working directory

Note that the Java classpath and the working directory are as defined in the [Java Tutorial](https://docs.oracle.com/javase/tutorial/essential/environment/sysprop.html).

This is how the file should be structured:

```
#name   creds  compr  version  description (no commas!)  endpoint                                 avail
ECB   = false, true,  V2,      European Central Bank,    https://data-api.ecb.europa.eu/service,  false

```

where the fields are:
* **id**: The id to assign to the provider, to be used in the API.
* **creds**: a boolean indicating if the provider requires authentication
* **compr**: a boolean indicating if the provider supports HTTP compression (generally true)
* **version**: The SDMX REST API version supported by the provider: must be V2 for SDMX 2.1 and V3 for SDMX 3.0
* **description**: A description of the provider, that will appear in the SDMX Helper menu. **No commas**!
* **endpoint**: The endpoint for the provider, with invalid characters correctly URL escaped.
* **avail**: a boolean indicating if the provider supports availability queries

> NOTE: we still support the possibility of adding new providers in the connectors configuration file, but this modality is deprecated and it will be removed in the future.

## Other settings

### Language

The default language of the connectors is English. This means that, if names and descriptions for the SDMX elements are found in multiple languages, they will be returned in english (if present). To change the preferred language you can use the **sdmx.lang** property to a valid locale. E.g.:

`sdmx.lang = it,fr,en`  **sets the preferred langages priority to italian, french and english**

### Metadata descriptions

By default the SDMX connectors show only the ids of the dimension and attribute codes. If needed, they can be configured to how the code descriptions too

- **default: only the code is displayed** <br>
`handle.sdmx.codes = code` 
- **only the description is displayed** <br>
`handle.sdmx.codes = description` 
- **codes and descriptions: code(description)** <br> 
`handle.sdmx.codes = both` 

### Excel specific properties

The default order for the observations is by increasing time. If you want to change it you can use the **reverse.dump** key:

`reverse.dump = true`

The results can be obtained as a table by setting the **table.dump** key:

`table.dump = true`

