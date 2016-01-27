1. _[Configuration file behaviour](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour)_ <br>
2. _[Configuration file location](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-location)_ <br>
3. _[Configuring logs](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuring-logs)_ <br>
4. _[Network settings](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings)_ <br>
5. _[Provider settings](https://github.com/amattioc/SDMX/wiki/System-Configuration#provider-settings)_ <br>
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

**HTTPS and certificates**

If a provider uses the **HTTPS** protocol, the Java Virtual Machine has to be instructed for using a keystore where the provider certificates have been loaded. In this case you can use the following configuration property:

`javax.net.ssl.trustStore = full/path/to/your/KeyStore`

If you want to temporarily disable certificate check (this is useful for testing purposes, but **not advisable** in general), you can do it using the following property:

`ssl.disable.cert.check = false`

## Provider settings

Sdmx Connectors is able, out of the box, to retrieve data from various data providers. Appropriate and well tested defaults are used for these builtin providers. However, should you ever need to overwrite these defaults, you can do so via properties. These properties are:

- `providers.PROVIDER_ID.name`, i.e. the name identifying the provider
- `providers.PROVIDER_ID.endpoint`, i.e. the URL that acts as entry point for the web service to be contacted
- `providers.PROVIDER_ID.needsCredentials`, i.e. whether authentication is needed
- `providers.PROVIDER_ID.needsURLEncoding`, i.e. whether it is necessary to percent-encode the URL
- `providers.PROVIDER_ID.supportsCompression`, i.e. whether the provider can compress the data to be returned, using gzip
- `providers.PROVIDER_ID.description`, i.e. a human-friendly description of the provider, such as a full name instead of an acronym

Please be sure to replace PROVIDER_ID with the id of the provider you wish to change (e.g. ECB, ISTAT, OECD, etc.). For example, in order to turn compression off for the ECB web service:

`providers.ECB.supportsCompression = false`

> NOTE: this feature can be useful for adding new providers (only full SDMX 2.1) by configuration. For achieving this, the configuration key **external.providers** can be used. It has to contain a comma separated list of elements that correspond to the ids of the providers that you want to add. The remaining characteristics of the providers can be set using the previous configuration keys (note that **providers.PROVIDER_ID.endpoint** is mandatory) . E.g.: <br><br>
`external.providers = TEST` <br>
`providers.TEST.endpoint= http://example.provider`

## Other settings

### Language

The default language of the connectors is English. This means that, if names and descriptions for the SDMX elements are found in multiple languages, they will be returned in english (if present). To change the preferred language you can use the **sdmx.lang** property to a valid locale. E.g.:

`sdmx.lang = it`

### Excel specific properties

The default order for the observations is by increasing time. If you want to change it you can use the **reverse.dump** key:

`reverse.dump = true`

The results can be obtained as a table by setting the **table.dump** key:

`table.dump = true`
