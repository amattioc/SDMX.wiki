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

### HTTPS and certificates

If a provider uses the **HTTPS** protocol, the Java Virtual Machine has to be instructed for using a keystore where the provider certificates have been loaded. In this case you can use the following configuration property:

`javax.net.ssl.trustStore = full/path/to/your/KeyStore`

If you want to temporarily disable certificate check (this is useful for testing purposes, but **not advisable** in general), you can do it using the following property:

`ssl.disable.cert.check = false`

### Timeouts

By default all network timeouts (read and connect) are set to 0 (that means no timeout). If you want to override the timeouts for all connectors you can use the **read.timeout** and **connect.timeout** properties. E.g.:

`# set 60 seconds` <br>
`connect.timeout = 60000` <br>
`read.timeout = 60000`

You can also override the timeouts for one provider only using the **PROVIDER_ID_read.timeout** and **PROVIDER_ID_connect.timeout** properties. E.g.:

`# set 60 seconds` <br>
`ECB.connect.timeout = 60000` <br>
`ECB.read.timeout = 60000`

## Provider settings

Sdmx Connectors is able, out of the box, to retrieve data from various data providers. Appropriate and well tested defaults are used for these builtin providers. However, should you ever need to overwrite these defaults, you can do so via properties. These properties are:

- `providers.PROVIDER_ID.name`, i.e. the name identifying the provider
- `providers.PROVIDER_ID.endpoint`, i.e. the URL that acts as entry point for the web service to be contacted
- `providers.PROVIDER_ID.needsCredentials`, i.e. whether authentication is needed
- `providers.PROVIDER_ID.needsURLEncoding`, i.e. whether it is necessary to percent-encode the URL
- `providers.PROVIDER_ID.supportsCompression`, i.e. whether the provider can compress the data to be returned, using gzip
- `providers.PROVIDER_ID.read.timeout`, i.e. set the read timeout for this provider
- `providers.PROVIDER_ID.connect.timeout`, i.e. set the connecttimeout for this provider
- `providers.PROVIDER_ID.trustStore`, i.e. set custom  truststore specifically for this provider
- `providers.PROVIDER_ID.description`, i.e. a human-friendly description of the provider, such as a full name instead of an acronym

Please be sure to replace PROVIDER_ID with the id of the provider you wish to change (e.g. ECB, ISTAT, OECD, etc.). For example, in order to turn compression off for the ECB web service:

`providers.ECB.supportsCompression = false`

> NOTE: this feature can be useful for adding new providers (only full SDMX 2.1) by configuration. For achieving this, the configuration key **external.providers** can be used. It has to contain a comma separated list of elements that correspond to the ids of the providers that you want to add. The remaining characteristics of the providers can be set using the previous configuration keys (note that **providers.PROVIDER_ID.endpoint** is mandatory) . E.g.: <br><br>
`external.providers = TEST` <br>
`providers.TEST.endpoint= http://example.provider`

## Other settings

### Language

The default language of the connectors is English. This means that, if names and descriptions for the SDMX elements are found in multiple languages, they will be returned in english (if present). To change the preferred language you can use the **sdmx.lang** property to a valid locale. E.g.:

`sdmx.lang = it,fr,en`  **sets the preferred langages priority to italian, french and english**

### Eurostat delayed response

The Eurostat provider could, in case of large responses, return the results after a delay and in a specific URL location. The connector is able to handle this mechanism and, by default, it will poll the correct URL every **6 seconds** for **10 times**. If you want to change the maximum number of polling attempts, you can use the **late.response.retries** property. E.g.

`late.response.retries = 20`

### UIS API KEY

The UIS provider requires an API key to be set in the query. This key will be interactively asked by the connector the first time the provider is queries but, in case you want to avoid this interactive exchange, yuo can set the following property in the configuration file.

`uis.api.key = <your key>`

### Save XML files locally

This property, that has to be configured to point to an existing local directory, will enable saving the XML files that are received from the providers

`xml.dump.prefix=/full/path/to/local/directory`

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

