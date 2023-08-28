# ARCAD Foundation Services Documentation

## Developer Articles

### Admin Configuration implementation

This article describe the configuration management of the **AFS Server**.  

The AFS Server use, when run into an OSGi platform, the OSGi Configuration Admin Service to manage its configuration. AFS propose an implementation of this service, and Web-Services that allow to access to some parts of the configuration, allowing a dynamic configuration of the server itself through remote access.

*TODO: needs some rewrite:*

- *The product chose the storage file format... Default format CFG.*

#### OSGi Configuration Admin

The [Configuration Admin](https://docs.osgi.org/specification/osgi.cmpn/7.0.0/service.cm.html) service use a whiteboard pattern based on the OSGi service: **org.osgi.service.cm.ManagedService**. Each service is associated to a configuration block, identified by an unique and persistent identifier (PID).  

For convenience the AFS class: **AbstractConfiguredActivator** which implement this service and internally manage it, by convention the PID is then equal to the Bundle symbolic name (note that you can change this convention by overriding the method **getConfigurationID()** method). By using this class you just have to override the following method and get the configuration parameters:

```java
public void updatedConfiguration(Dictionary<String, Object> properties)
```

The abstract Activator class also offer facilities to retreive other configuration PID and update this configuration from the java code of any bundle.  

Note that the methods **parseBooleanParameter**, **parseStringParameter** and **parseIntegerParameter** can help you to manage the configuration parameters.

#### Configuration Admin implementation

As the usage of the configuration Admin is compatible with legacy implementations (Equinox or Felix ones), AFS propose its own implementation. To use it you just have to put the bundle **com.arcadsoftware.cm.simple** in your platform (and be sure to remove any other implementation). For a easier staring process ensure that <u>this bundle have a start level lower than the default level</u>, and should be lower than the Log too (as the logger use the configuration Admin too !).

This implementation manage 3 different kind of storage, depending on how the configuration files are organized.

1. If there is a JSON file that have the same name than a PID configuration the file will be used to store the configuration of this PID.
2. If there is a CFG file (a java Properties file format) that have the same name than a PID configuration the file will be used to store the configuration of this PID.
3. All other PID will be stored into a unique INI file.

This order define a priority order, that means that the INI file is loaded first and then any CFG file override the configurations PID and than the JSON files do the same. And when the configuration it written back to the disk, if a JSON file exist it is used, if not and a CFG file exists this is the file that is used, and at last the IN file is used to store all other PID. So, as it is not recommended to use JSON and CFG and the INI files at the same time, this is a viable solution.

These files location is defined relatively to the location of the ini file. The default location of this file is equal to the **osgi.configuration.area property**, its name is "osgi.cm.ini", so in a standard Equinox platform this is equivalent to: `./configuration/osgi.cm.ini`

If osgi.configuration.area is not set and the ./configuration folder does not exist the configuration will be stored into the user home directory.

This can be changed with the framework property **osgi.cm.storefile** (to put in the config.ini file), this property can point to a .ini file (the .ini extension is mandatory !) or to a directory name (anything which does not ends with .ini). In that case the Configuration Admin Service will **not** use a .ini file as a default storage and all configuration will be stored into .json or, by default, .cfg files.

These files are loaded as soon as the Configuration Admin Service is started. By default any modification of a configuration PID is immediately written back into its corresponding configuration file. Then these file should not be modified while the OSGi platform is running, because:

1. The configuration will not be immediately be updated, a restart will be necessary.
2. The file modification may be overwritten if the configuration is modified into the OSGi platform.

The storage mechanism can me modified by using the framework property cm.state:

- **cm.state=ro** or **readonly** will disable the record of the configuration modification into the file.
- **cm.state=delay** or **delayed** will postpone the record of the configuration modification at the moment when the com.arcadsoftware.cm.simple bundle is stopped (when the platform is shutting down). Note that if the platform crash then the configuration modification can be lost !

#### JSON files format

Each JSON file (extension **.json**) must have the same name than a PID, case sensitive. This file must contain an simple JSON object following the [standard JSON Object format](https://www.json.org/json-en.html). Object key must be equal to the configuration parameters name and the value must be simples (integer, boolean or string values).

A "_comment" key is used to store human readable information about the configuration.

#### CFG files format

Just like the JSON files, the CFG files name must be equal to a configuration PID, plus the extension **.cfg**. These file must follow the [Java properties file format](https://en.wikipedia.org/wiki/.properties).

#### INI file format

The final ini file format (extension .ini) if a kind of extension ou the .cfg file indroducing a "section" markup. In this file each PID is stored in this own section, the section name is equal to the PID surrounded by brackets, with the following exceptions:

- The "org.ops4j.pax.logging" PID is store in a **[ Log ]** section.
- The "osgi.console.ssh" and the "osgi.console.telnet" are store in sections, respectivelly **[ Console SSH ]** and **[ Console TELNET ]**.
- All PID starting with "com.arcadsoftware.server.restful" is replaced by a section name starting with "REST " and where each name part (separated by a dot) is replaced by the equivalent word with a capital.
- All PID starting with "com.arcadsoftware" (except the above) is replace with a section name in which each name part (separated by a dot) is replaced by the equivalent word with a capital.

All sections are stored by alphabetic order, and all parameters into the section too.

Multi-lines values are supported, by escaping the return carriage (with \ ). Simple values are automatically converted to java corresponding objects, like, Integer, Boolean or Date (formatted with ISO format dd-MM-yyyyThh:mm:ss,xxxxZ" in GMT).

#### Documentation of configuration

The configuration section can be documented, by adding automatically a predefined comment. In the INI format each properties can be completed by such a comment.

To add this comments "documentations" files must be added to the com.arcadsoftware.cm.simple bundle, via fragments. Each PID configuration section can be documented with a .properties file stored into a **docs/** sub folder, the file name must be the PID itself. These files can contain the following properties :

- **section** : Define the section name associated to the PID. It will be used into the INI file only. Ensure that this name is unique on your platform.
- **comment** : is a comment line that will be put into the begining of the section in the INI file, or on top of CFG or JSON file (in the "_comment" key).
- x.**comment** : is a comment that will be put right before the property x definition in the INI file.
- x.**default** : define a default value for the property x in case the PID is not present into the configuration. **(not yet implemented)**
- x.**storage** : define the location of another file where to store the value of given property. **(not yet implemented)**

#### Administrative Console Introduction

The Administrative console is a set of Web-Service that allow to serve Form that can be acceded by the client to manage the application configuration remotely while the server is running. These web-services are:

- **/remote/console** : return the list (GET) of all sections declared into the administrative console (basically the "sections" are OSGi services).
- **/remote/console/{section}** : return (GET) the form associated with the given section idsentifier (find if the above sections list).
- **/remote/console/{section}/{action}** : This resource execute an action (POST or PUT) from the given section. the actions are defined into the section forms. All section normally provide at least one action, used to record the value of the form fields.

These services can return XML, JSON or XSD (to get the format of the XML representation).

The first usage of this console is to give access to the Configuration Admin services. To do so the easiest way is to put a **consoles.xml** file in the META-INF folder of the corresponding bundle, the one the configuration belong to. This file define the forms as it will be presented to the user through the web-services. A basic consoles.xml file looks like the following:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sections xmlns="http://xml.arcadsoftware.com/1.0.0/console.xsd"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://xml.arcadsoftware.com/1.0.0/console.xsd http://xml.arcadsoftware.com/1.0.0/console.xsd">
    <configuration
        order="9999080"
        messages="/consolemessages" 
        icon="29">
        
        <property id="property.key" default="default value" />
        ...
    </configuration>
</sections>
```

The important part of this file are:

- The **property** tag define a property field, the id is the property name (as defined into the Configuration Admin) and the default attribute contain a default value.
- The **messages** attribute define a java resource properties file which will be used to get the human readable information and eventually translate it into different languages.

The **messages.properties** file must contain (for the given consoles.xml sample !) the following properties:

- **console.category** which is the label in which the section will be presented.
- **console.label** the human readable name of this section.
- **property.key** which is the human readable label associated with the "property.key" configuration property.
- and optionally, **property.key.help** which an help message, a tip, associated woth the corresponding configuration property.

### AFS Server configuration properties

This article list some useful configuration properties that way be set for an AFS server.

#### Config.ini properties

Most of the properties must be set into the **config.ini** file.

##### org.ops4j.pax.logging.DefaultServiceLog.level

This property set the default level of the Pax-Logging facade before the real configuration is loaded, setting a level like WARN allow to get rid of the debugging information that Pax-Logging log itself during its start up.

##### restlog.file

This property allow to set the destination file of the "restlog" file, this file contain the port number of the started HTTP and HTTPS server. setting an empty to this property disable the generation of this file.

##### osgi.cm.storefile

This property define the folder, or the .ini file, used to store the OSGi configuration, see Server Configuration Guide<!--- INTERNAL LINK SERVER CONF --> for details. with the following properties:

- **cm.state** this property can be set to the value "ro" or "readonly" to set the configuration is a read-only mode. or to "delay" or "delayed" to delay the recording of all the configuration modification at the end of the execution of the server.

##### com.arcadsoftware.trace.sql.requests

This property define a log file name in which all SQL requests generated by the Metadata SQL Mapper will by stored.

this debugging property may be useful to detect required optimization, like indexes, in the SQL requesting.

##### java.util.logging.config.file

This property allow to configure the java native Logger (JUL). This logger is managed by pax-logging. There is nothing to do expect to configure the Pax-Logging APi, see Log Configuration<!--- INTERNAL LINK SERVER CONF -->, but due to a bug in the Restlet framework you have to set it to an empty value, or all libraries using the JUL API will not be logged correctly (including the Restlet framework itself).

##### osgi.console.*

These properties are related to the configuration SSH Console<!--- INTERNAL LINK SERVER CONF --> and the TELNET Console<!--- INTERNAL LINK SERVER CONF --> of Equinox.

along with the properties:

- **org.eclipse.equinox.console.jaas.file**
- **java.security.auth.login.config**

##### com.arcadsoftware.masterkey

This property set the Master Key used to encrypt all password with the secured encryption algorithm defined in the Crypto API.

This property, or one of its variant should be define in production environments.

This property work with the following:

- **com.arcadsoftware.salt.\***
- **com.arcadsoftware.iv.\***
- **com.arcadsoftware.hash.\***
- **com.arcadsoftware.cypher.\***

For more details see Security and cryptography.<!--- INTERNAL LINK SERVER CONF -->

##### com.arcadsoftware.trace

This boolean property enable a very low level debug messages, which are not assumed to be used in production environments. Moreover, it requires a log level equal to DEBUG to be activated.

> :warning: Note that the trace log level may expose sensitive information in the log files. This is considered as a security flaw.

##### com.arcadsoftware.trace.timing

This boolean property may activate some debug message with time measurement. It requires a log level equal to DEBUG to be activated.

##### com.arcadsoftware.acme.force.production

If set to true this boolean property will force the generation of a "production" certificate through the Let's Encrypt API.

##### com.arcadsoftware.security.headers.disabled

If set to **true** this option disable all the security related HTTP headers, including the CSP one (see bellow), the CORP and

> :warning: Using this option will disable the security of remote javascript served by the application. This is considered as a security flaw.

##### com.arcadsoftware.csp.*.sources

The following properties allow to specify the value of the Content-Security-Policy (CSP) HTTP header added to all response returned from the application server. By default this header limit the origins of referenced resources to the same server. With this options an application can allow other origins.

> :warning: Using these options may allow cross site script attacks from remote javascript program served by the application. This is considered as a security flaw.

- **com.arcadsoftware.csp.image.sources**: Define the accepted origins for images references.
- **com.arcadsoftware.csp.media.sources**: Define the accepted origins of media objects.
- **com.arcadsoftware.csp.font.sources**: Define the accepted origins for fonts.
- **com.arcadsoftware.csp.style.sources**: Define the accepted origins for CSS files.
- **com.arcadsoftware.csp.script.sources**: Define the accepted origins for JavaScript files.

More details at:  <https://developer.mozilla.org/en/docs/Web/HTTP/Headers/Content-Security-Policy>

##### com.arcadsoftware.corsservice.disabled

If used this option disable the security management of the Cross Origin resouce Sharing (CORS).

Two other properties allow to define some properties of this service:

- **com.arcadsoftware.corsservice.skip.options**: If equals to true, the OPTIONS method of the server resource will not be accessible for CORS requests and the HTTP header Access-Control-Allow-Methods will be set with the default methods (which may not be the actual ones).
- **com.arcadsoftware.corsservice.maxage**: Define the Access-Control-Max-Age HTTP header value to the given one, in seconds, the default is that the header is not set.

##### Java Arguments

Some other properties must be set through the JVM argument line: `-Dosgi.signedcontent.support=authority`

This property enable the verification of the bundle signature.

### Cryptography

#### Cryptography tool lib

The **com.arcadsoftware.crypt** bundle offer a library with simple cryptographic tools such as the following:

- Some classes to manipulate TLS Certificates:
  - **CertificateInformation** allow to get user friendly information about a X509 Certificate.
  - **InstallCertificates** allow to test a TLS socket connection against the certificates contained into a given TrustStore, retrieve the connection certificate and eventually add it to the TrustStore.
  - **TrustAnyCertificateManager** implement a TrustManager that accept any certificate (use with caution !).
  - **KeyStoreManager** is an utility class to facilitate the manipulation of KeyStore content.
- Some generic utility classes:
  - **SMAZ** and **DictionnaryCompression** two classes allowing to compress String, based on dictionaries, the first one is dedicated to English text,  the second use a given dictionary.
  - **RandonGenerator** an utility class that may help to generate pseudo random numbers and String.
  - ***SignXMLUtils*** allow to sign XML files. This class is now published by another bundle, ***com.arcadsoftware.crypt.xml***.
- And an utility class, **Crypto**, that allow to encrypt, hash and test complexity of String (dedicated to the storage of password and critical data).

All of these classes have a Javadoc.

#### Crypto

The **com.arcadsoftware.crypt.Crypto** class allow to encrypt and hash sensitive String with up-to-date cryptographic algorithms. This class is a final static class. The most important methods are the ones related to hashing and encrypting, but there is also some method that provide other cryptographic algorithms, like the methods fog and unfog, or some tools allowing to test password complexity.

#### Hashing

The **hash** method use an algorithm with a ratio of security/performance which can be adjusted by configuration (see below). With the default configuration the hash generation take approximately 50ms and resulting String s a Base64 encoded string of 208 characters long.

As the hash contain a salt (a random part) if the same data is hashed twice the two hash will be different. So to be able to compare a data with a hash you must call the **matches** method, do not hash the data to compare both hashes ! This imply that if you store hashes in a database you can not use an SQL selection to extract the corresponding row. Calling the matches method take approximately the same time as calling the hash method. If you require an hash implementation for CRC computation, or just to compare two hashes, use one of the methods: **md5**, **sha1** or **whirlpool**.

To test if an hash have been generated with the current secured hash method, you can call the **isHashSecure** method. If the result is false then the hash may have been generated with the old "crypt" method, which is equivalent to the **whirlpool** one. Notes that the matches method can detect this and if the given hash looks like a whirlpool hash then it use it to make the comparison.

#### Encryption

The **encrypt** and **decrypt** methods use a symmetric key and a assumed secure algorithm. Just like the hash algorithm it may be adjusted by parameters, and it may use a default "master key" to encrypt the data, see the configuration paragraph. With the default parameters the encrypt method generate a Base64 encoded string of at least 62 character (which may go up to 500 chars) in approximately 15ms.

Again the current implementation use a salt (to generate a specific key from the master key) and an initialization vector (iv) so if a same string is encrypted twice it will generate different encode string. So you can not compare two encrypted string, you have to decrypt them first.

The method **isCryptSecure** allow to detect if the given encrypted string has been generated by the current implementation. The decrypt method also try to identify the original algorithm, for ascendant compatibility, between the previous "encode" or "encodeXE256" methods (it is not possible to differentiate the results of "encodeX64" from the result of "encodeXE256").

The methods **encryptA** and **decryptA** use an asymmetric algorithm which require two different keys,; one for encryption and one for decryption only. This algorithm is slower than the symmetric encryption algorithm and is dedicated to small data, like password or other keys...

If you want to use a simple, and fast, encryption algorithm and which, always, generate the same encrypted string for a given data use the **fog** and **unfog** methods, but these methods are not secured.

#### Configuration

The current implementation of the hashing and encryption algorithm rely on **system properties**. These property may configured by the user, they will adjust the performances and security level of the application (higher are the parameters values, higher is the security level, and lower are the performances). For more details on these properties take a look the the configuration documentation: Security and cryptography. <!--- INTERNAL LINK SERVER CONF -->

The default values of these properties are the following, they ensure an average level of security with good performances :

```text
com.arcadsoftware.salt.min.size = 8
com.arcadsoftware.salt.size.variation = 16
com.arcadsoftware.iv.min.size = 10
com.arcadsoftware.iv.size.variation = 6
com.arcadsoftware.hash.min.iterations = 8675
com.arcadsoftware.hash.iterations.variation = 1892
com.arcadsoftware.cypher.min.iterations = 8000
com.arcadsoftware.cypher.iterations.variation = 1607
com.arcadsoftware.masterkey = complexScrambledString!
```

The munical values are defined by a minimal value and variation, each time the corresponding parameter is used a speific value is ramdonly generated from theses values. The values of salt properties must be between 4 and 128 bytes, the values of the IV must between 4 and 16 and the values of hash and cipher iterations must be between 1 and 10000000. Any other values are ignored.

Note that salt and iv value change the size of the generated hashed and encrypted strings and the iterations values change the duration of the corresponding operations. As the iv, slat and iteration count are included in the hash or encrypted string any modification of these value <u>do not compromise</u> any data generated with previous values. <u>But</u> any modification of the **masterkey** property <u>does compromise any data which have been previously encrypted</u> with the default **encrypt(String)** method.

The **masterkey** property is only used by the **encrypt(String)** and it should set to a value during the product installation, once for all. It must not be changed during the whole lifecycle of the installed program. The default value of the masterkey is built from the current values of the following system properties:

- the **os.name** system property.
- If available the **hostname** of the loop-back ethernet interface or, if not, the **user.name** system property.
- and **java.home** system property.

The concatenation of these properties is scramble to give a quite complex string, like this kind of string: `jkxrdvimet1u/=081_.n/l/l7icĂhjbLƇ%1s/uh©jµuu./sr`

But as these properties may change at any moment the program may be unable the decrypt any string that was previously encrypted by the default method.

So you must either:

- only use the **encrypt(string, key)** method with your own master key. Never call the the encrypt(string) method.
- Set during the installation a unique, and really complex, value to the **com.arcadsoftware.masterkey** value.

There is three properties allowing to define the master key:

- **com.arcadsoftware.masterkey** : define the master key in clear. Note that this master key is not the "real" one as the real key is scrambled from this one.
- **com.arcadsoftware.masterkey.fog** : present the master key as returned by the fog encrypt method.
- **com.arcadsoftware.masterkey.path** : define the path of a file containing an UTF-8 encoded text used as the master key.

Only one of the three definition is used, in priority the file of the "path" property is checked if the file does not exists, or if the property is not set, the "fog" one used, and this property is not defined either then the "clear master key" is used. only is non of theses properties is defined, the default master key is generated. In that last case, the program will try to write the default generated key into the config.ini file so that at the next server startup the same value is used.

> :warning: Note that AFS currently use the default encrypt(string) method... so for this release setting a value to com.arcadsoftware.masterkey is required anyway ! Next releases of AFS will propose a way to configure each module with an independent master key.

#### Usage of EncryptA and DecryptA

The two methods **EncryptA** and **DecryptA**, respectively, require an RSA private and public keys. These key should be separated and stored into a secure container. The class KeyStoreManager can help to manage this storage.

To generate the key pair and store the keys into a keystore:

```java
try (KeyStoreManager km = new KeyStoreManager("./ks.p12", "kspass".toCharArray())) {
    km.generateNewKeyPair("alias", "kpass".toCharArray());
}
```

To export the public key from this KeyStore and provide another keystore to store it:

```java
try (KeyStoreManager km = new KeyStoreManager("./ks.p12", "kspass".toCharArray())) {
    km.exportPublicKey("alias", "./ts.p12", "tspass".toCharArray());
}
```

and then, to retrieve the private key (used to encrypt data):

```java
try (KeyStoreManager km = new KeyStoreManager("./ks.p12", "kspass".toCharArray())) {
    byte[] key = km.getPrivateKey("alias", "kpass".toCharArray());
}
```

to retrieve the public key (used to decrypt data):

```java
try (KeyStoreManager km = new KeyStoreManager("./ts.p12", "tspass".toCharArray())) {
    byte[] key = km.getPublicKey("alias");
}
```

#### Current used algorithm

The current algorithm used by the secured **hash** and **encrypt** methods are:

- **Hash**: use multiples iteration (from a randomly chosen value between 8675 and 10566 by default) of **PBKDF2 With Hmac SHA256** algorithm to generate a 1024 bits long hash, including a **random salt** (of 8 to 24 bytes by default) generated by a **SHA1PRNG** random number generator.
- **Encrypt**: use a counter based cypher using AES-256 (i.e. **AES/CTR/NOPADDING**) with a random (**SHA1PRNG**) IV (10 to 16 byte long by default). This cipher use a key of 256 bit long generated from the "masterkey" plus a random salt (from 8 to 24 bytes), using the **PBKDF2 With Hmac SHA1** algorithm (with same default as Hash). Note that the usage of AES-256 is conditioned to the legally acceptable AES algorithm usable locally.
- **EncryptA** : use the RSA algorithm with OAER padding (i.e. RSA/ECB/OAEPWithSHA256AndMGF1Padding).

All implementation of these algorithm are those of the Bouncy Castle library, and so, are independent from the used JVM.

### Metadata Entities

Metadata Entities define the structure and relationships between data Resources provided by the Metadata project management services. They contain attributes and associations (links). These three elements can have specific properties that modify the behavior of the management resources.

#### Entity definition

##### Entity type

An entity is defined by its "type" which is a unique keyword in the application, it identifies one and only one entity in the application.

The type of an entity cannot be empty and a certain number of keywords are prohibited (see the list of [atomic types](#elementary-types) below). As the type identifies the entity it must represent the meaning of this one, it is advised that it be explicit and rather short, because it is a value which is often used.

In addition to the elementary attribute types (see [Elementary types](#elementary-types)) the following keywords cannot be used as a type:

- "id", "type", "link" and "entity"
- "bean", "list" and "val"
- "none" and "null"
- Any numeric representation (e.g. "-234").

It is also forbidden to use spaces and other punctuation characters. The only exception are types starting with the string "list/", these types get special treatment (like a global download service) and are reserved for enumeration definition, i.e. fixed lists that do not vary over time.

The underscore "_" character can be used but only inside the string, and it is not recommended because the underscores are duplicated in the XML streams returned by the REST services and this may cause decoding errors.

##### Entity Domains

The entity is used to represent data that will be served and managed by associated REST services. To identify the source of data relating to an entity, these services use the domain of the entity. Each domain is associated with a mapper (OSGi service) which will be able to use the information declared in the entity to load, create and modify the data it represents.

For example, there is a domain (and mapper) associated with each JDBC DataSource declared in the system. If a "Customer" datasource is declared then a "JDBC:Customer" domain is immediately associated with it. Any entity claiming to belong to the "JDBC:Customer" domain will then be linked to a Table in the underlying database.

Generally a single domain is sufficient to manage an application (this is also recommended). But it is quite possible to see several domains cohabiting in the same application.

##### Other properties

In addition to its type, an entity is characterized by a version number which makes it possible to identify the current revision of the entity and a date indicating the date of the last modification of the entity. Each modification of the entity is not necessarily linked to an increment of its version number.

Each entity can have access criteria, making it possible to condition the creation, modification, deletion, reading and selection of data. These criteria are expressed in the form of conditions that are applied to the data before each operation. generally these conditions are based on the possession of a specific access right by the current user.

Three final properties are:

- **readonly** defines whether the data is accessible in read-only mode (in this case the access criteria relating to creation, modification or deletion are useless.
- **lockable** indicates that the data can be locked by a user. Locked data can only be modified by the user who locked it until he unlocks it or, depending on the implementation, until a certain period of time has elapsed.
- **groupType** indicates the entity represents "group type" data, which may contain a set of other data. in this case this property designates the entity type of the contained elements.

Added to this is a set of miscellaneous and mostly optional properties. Called metadata, they make it possible to add functionalities, or to modify the behavior of certain services. Here is some entity-related metadata:

- **autolink**: (boolean) indicates that the entity automatically generates associations to any entity that defines an association to the first (allowing to generate reciprocal associations automatically).
- **reverseLink**: (boolean) indicates that the entity automatically generates a "reverse reference" type association to all entities that have an attribute referencing the first entity.
- **updatable**: (boolean) indicates that the entity is timestamped, the date of the last modification of a data is saved with it.
- **binary**: (string) indicates that a document (managed by binary file download service) can be associated with any data. The metadata value indicates the category (i.e. folder on disk) where these documents are stored.

For the needs of JDBC mapping, other meta are added:

- **table**: designates the table to associate with the entity.
- **idcol**: designates the primary key of this table (auto-incremented integer type).
- **deleteCol**: optionally designates the column used to record a logical deletion.
- **updateCol**: designates the name of the column recording the date (timeStamp) of the last modification of the data.
- **colPrefix**: not implemented...
- **lockCol**: not implemented...
- **lockDateCol**: not implemented...
- **groupTable**: not implemented...
- **groupMinCol**: not implemented...
- **groupMaxCol**: not implemented...

##### Declaration of an entity

Entity definitions are stored in an XML file located in a bundle or on disk in the files/entities/ folder located in the application installation folder. Each file can define one or more entities.

#### Entity Attributes

Attributes define various properties of the underlying data. Each attribute is identified by a unique (alphanumeric) code within the same entity. The attribute also specifies the "type" of the property value. This type can be an atomic type, see the list below, or a reference to another entity. in this case it is equal to the type of the entity.

NB: The code values follow the same limitations as the "type" (the same keywords are prohibited, see #Type of an entity, punctuation characters are all prohibited, even the underscore and the slash). Only names elementary types can be used as an attribute code even if it is not recommended, but it is quite possible to use an entity type name as an attribute code.

The type of the attribute is parameterized by two properties length and precision which define the characteristics of the data according to the type. an attribute also has the following properties:

- **readonly** (boolean) indicates that the value cannot be changed by users.
- **test** contains Groovy code executed when a value is accessed or modified.
- **name** represents the label of the tetl attribute that can be presented to the user, this property, if it is absent from the declaration, is generated as translatable data.

The label (**name**) of an attribute can be loaded from the Translatable Properties service. In the "entities.properties" file, it is obtained by the key: `<entity type>.<attribute code>`

Meta data is added to these properties:

- **logs**: indicates that any value modification of this attribute must be logged by the "log" entity.
- **colrank**: gives a placement order for the attribute in the tabular representations.
- **colsize**: gives an indicative size (in "pixel") for tabular representations.
- **visible**: indicates whether the attribute should be presented in a tabular representation by default.
- **reverseLink**: automatically generates a "reverse reference" type association on the entity that is referenced by this attribute.
- **col**: as part of the JDBC mapper this meta indicates the name of the column that stores this attribute in the table associated with the entity.
- **crypt**: (string, the current implementation only support "mapper".) Indicates that the data should be encrypted in the store. Data encryption/decryption is the responsibility of the mapper associated with the entity's domain. The use of this metadata has an impact on the use of the data in the selection criteria, being encrypted the tests of equality or more generally of comparison with another data (not encrypted) no longer has any meaning.

##### Elementary types

Are called elementary type, or atomic, any type which is not the type of an entity. here is the list of basic types and how they are handled:

- **boolean**: 0/1 binary format.
- **integer**: integer format, Length = maximum value (0 if unlimited)
- **range**: integer format, Length = Max value, Precision = Min value. If Max < Min then no upper limit.
- **float**: real number format, Length = max value, Precision = max precision.
- **date**: date format, Precision < 0 for dates representing days (hour = 0) and > 0 for dates representing only Hours.
- **string**: character string format, Length = maximum size. If Length is less than or equal to 0 then the string size is unlimited.
- **translate**: this type does not match any actual data. The value of this attribute is determined according to the language of the current user and a code built from the data type. See Translatable data.
- **icon**: integer format, Length = series number. Uses a dedicated web service to load an image that graphically represents an enumerated value.
- **url**: character string with a particular format (not implemented).

Beyond these elementary types any type which is not a reference to an entity is considered as an integer if **precision** > 0. In this case the value of the attribute is guaranteed to be greater than or equal to **precision**. If **length** > **precision** then the value is guaranteed to be less than or equal to **length**. Otherwise the value is considered as a string and if **length** > 0 then this string is truncated at the designated **length**.

#### The Associations (Links) of an entity

Associations define relationships between two entities. The associations are oriented, ie to represent a relation which would link 2 entities in both directions, each of these entities must declare the association.

An association is identified by a code that is unique within the entity. The code of an association cannot be the same as the code of an attribute of the same entity, otherwise the association will not be accessible either by REST services or in reference chains.

The association also has a type which is the type of the target entity. As well as access criteria on creation or selection operations.

As for attributes each association has a label (name) which can be automatically generated from the translatable properties service. In the "entities.properties" file, it is obtained by the key: `<entity type>.link.<attribute code>`

In addition the following metadata can be assigned to an association:

- **reverseLink**: means an association is actually a reverse reference. The value of this metadata designates the attribute of the target entity that serves as a reference.
- **table**, **sourceCol** and **destCol** designate, within the framework of an entity linked to a JDBC domain, the joining table as well as the columns used to identify the source and target entities of the association.

##### Declaration of an association

- **code**: Relationship name
- **type**: Type of the entity returned by the relationship
- **sourceCol**: name of the column of the association table which will be linked with the primary key of the table in which the link is declared
- **destCol**: name of the chaining column between the association and the table defined by the type of entity
- **table**: association table name

##### Declaration of a simple relation

Initial scheme:

- Consider a table TABLE A whose declared entity is entityA, having a Primary key is set to COLA_ID.
- Consider a table TABLE B whose declared entity is entityB, having a Primary key set to COLB_ID and referencing TABLE A by column COLB_COLA_ID whose declared attribute is attribute_entityA.

Declaration of the link:

The link is declared in the entity entityA and allows, from a record in table A, to reread all the linked records in table B.

It will have the following form:

```xml
<link type="entityB" 
    code="MyBEntities" 
    readonly="false">
    <metadata>
        <reverseLink>attribute_entityA</reverseLink>
    </metadata>
</link>
```

Where:

- **type** is the name of the "referencing" entity (in our case entityB),
- **code** is the name you want to give to the relation,
- **reverseLink** is the attribute name of the "referencing" entity that defines the referencing (in our case: attribute_entityA)

#### Entity manipulation API

The following class implements the notion of entity: `com.arcadsoftware.metadata.MetaDataEntity`

To obtain an entity defined on the system, the static method "getEntity(String type)" is used. For example, to obtain the "incident" entity, we use the following code:

```java
MetaDataEntity incidentEntity = MetaDataEntity.getentity("incident");   //$NON-NLS-1$
```

If the "incidentEntity" variable is null then the corresponding entity is not declared on the system. From this variable you can access the information declared by the entity (list of attributes, associations, etc.) but you can also manipulate the data linked to it using the methods starting with "data".

Thus the following code is used to retrieve all the "incidents" accessible to the system:

```java
BeanMapList indidentsList = incidentEntity.dataSelection();
```

A bundle wishing to manipulate an entity only has the "com.arcadsoftware.metadata" package to import. Obtaining the entity requires a call to an entity registry (implemented in the "com.arcadsoftware.metadata.registry.xml" bundle) which keeps in memory all the entities declared on the system.

##### Notion of "reference line"

A reference is an attribute whose type is the type of another entity. Its value is therefore a reference (usually an ID) of a data of this entity. The system allows to bind the attributes to load, and manipulate the values of the attributes of the referenced entity. To do this, use the list of codes allowing access to the desired value, connected by dots ".".

So `user.civility.label` designates the "label" attribute of the referenced entity via the "user" then "civility" attribute.

The "getReferenceLine" method of the MetaDataEntity class makes it possible to decode such a path. The result of this method provides access to the terminal attribute. Thus all services that use attribute codes (such as selection services) allow the use of reference lines to load linked data in 1 call.

##### Java client access API

The Client REST can load entities and access data using the class: `com.arcadsoftware.metadata.client.DataAccess`

This class is used to list, read, create, modify or delete data. It also allows you to load an entity, properties files for translation or binary files. For this the client program only needs the "com.arcadsoftware.beanmap" and "com.arcadsoftware.metadata" bundles.

On the client side, the MetaDataEntity class is accessible, the code below illustrates the loading of the "incident" entity:

```java
MetaDataEntity incidentEntity = new DataAccess(activator,"http://localhost:5252/","admin@quadra","quadra").getentity("incident");
```

You can also use the data* methods they relly on the DataAccess object which generated the entity object. Note that for most data manipulations the entity itself is not required, only knowledge of its "type" and the codes of these attributes is sufficient. The results take the form of BeanMaps.

#### Example of a simple entity

The example below describes the "right" entity as declared by the "com.arcadsoftware.metadata.rights" bundle:

```xml
<entity type="right" domain="mem:rights" readonly="true" version="1">
    <attribute code="code" type="string" listable="true" />
    <attribute code="name" type="translate" listable="true" />
    <attribute code="category" type="rightcategory" listable="true" />
</entity>
```

The domain that manages this entity is called "mem:rights" it is a mapper using a table in memory and loading the rights defined in XML files. This is a special map exclusively reserved for storing access rights.

Access rights are data that cannot be modified by the user (hence the readonly="true" property).

This entity defines 3 attributes:

- a "code" attribute whose values are character strings.
- a "name" attribute of type "translate". the translate type is special. The values of this attribute will be stored in a properties file and it will be injected into the data on demand depending on the language of the user.
- a "category" attribute which is a reference to another entity whose type is "rightcatergory".
- The "listable" option indicates that all these attributes are by default returned in the result lists when a selection is made.

#### Entities right management

Each entities may define the user access Rights required to perform any operation on them. Basically there is 5 kind of access management by the entities: The **List** access, the **Read** access, the **Creation** access, The **Update** access and the **Delete** access, each one corresponding to a specific web-service call:

- **List** correspond to a GET on /data/{type}
- **Read** correspond to a GET on /data/{type}/{id}

Move over each Attributes may define a specific **Read** and **Update** access right, and the Links may define **Create** and **List** access Rights.

##### Declaration

To declare the access rights, the Entity declaration file (entities.xml) must contain an `<rights>` tag. This tag must be placed under the `<entity>`, the `<attribute>` or the corresponding `<link>` tag. This tag may contain the following sub-tags: `<create>`, `<delete>`, `<list>`, `<read>` and `<delete>` tag. Each one of these tag will contain an XML representation of ISearchCriteria. This expression represent the contition that the currently connected user and the acceded data must fulfill in order to perform the corresponding operation.

Most of the time this search criterion will be limited to the verification of a specific Right number, this test imply the usage of the ISearchCriteria "hasright", in xml:

```xml
<create>
    <hasright attribute="." right="666" />
</create>
```

Where, "." stand for "the currently connected user, and 666 is the specific access Right declared in one of the rights.xml files somewhere on the platform. This declaration imply that only the users associated to the right number 666 will be allowed to create data from the corresponding entity.

Much more complicated test may be performed, for instance some operation may required multiple access Rights in that case the list of "hasright" criteria will wrapped by a `<and>` criterion. On the other hand, an `<or>` criterion may be used if only one Right of the list is required to perform the operation:

```xml
<delete>
    <and>
        <hasright attribute="." right="666" />
        <hasright attribute="." right="667" />
    </and>
</delete>
```

This example, allow the deletion of this entity only to the user associated to the 666 right and the 667 right. This means that the right 666 is enough to create new data, but require the right 667 to delete a data, the right 667 does not offer any privilege by itself.

```xml
<update>
    <or>
        <hasright attribute="." right="666" />
        <hasright attribute="." right="667" />
    </or>
</update>
```

Here a user with only the right 667, or either the right 666, can modify a data.

Any other ISearchCriteria may be used into the access right test, the attributes and links used in this test will be those currently stored into the database when the operation is performed.

For instance:

```xml
<list>
    <or>
        <hasright attribute="." right="668" />
        <istrue attribute="public" />
    </or>
</list>
```

If the current user is associated to the Right number 668, he/she can list any data stored into the database, a user without this right will only be able to see the ones with the attribute "public" set on true.

##### Usage

The access right are used only in the web-services /data, the Java API do not check these rights. So specific implementations which may be subordinate to the entities Rights must manually include this access rights into the Mapper requests.

Some MetaDataEntity API methods may be used to work with access rights:

- The method **MetaDataEntity.hasRights()** returns true if this entity define any access rights.
- The methods **MetaDataEntity.canCreate(...)**, **canList(...)**, **canRead(...)**, **canDelete(...)** and **canUpdate(...)** may be used to check if a IConnectionUserBean is allowed to perform the corresponding operation on this entity. Note that depending on the rights declaration this may require to perform a call to the database, if this call may be avoided it is.
- The methods **MetaDataEntity.getRightCreate()**, **getRightDelete()**, **getRightList()**, **getRightRead()** and **getRightUpdate()** return the corresponding access right in as an ISearchCriteria which may be combined to another condition to perform a more complex operation. To be able to combine these condition you will have to use one of the mapper method which accept a IConnectedUserBean object to be able to set the actual current user.

##### Fallback rules

You do not have to declare all kind of Access right. First of all all modification related right are superseded by the value of the property "readonly" of the Entity or the Attribute.

- If the **Create** access right is not defined then the Update Access Right is used, if this right is not defined then the Read Access right is used.
- If the **Delete** access right is not defined then the Update Access Right is used, if this right is not defined then the Create Right is used and if this right is not defined then the Read Access right is used.
- If the **List** access right is not defined then the Read Access Right is used (AFS version 2023.7.0+, no fallback if older versions).
- If the **Read** access right does not have any fallback.
- If the **Update** access right is not defined then the Create Access Right is used, if this right is not defined then the Read Access right is used.

If the is no fallback defined the the operation is authorized.

### REST Web-Services

#### HTTP Query Length Limit

This article address the **query size limit** into Restlet Web-services. Depending on the Client and Server component used to access to REST Web-service there could be come limitation on the HTTP Header request, more precisely on the URL length.

Such limitation does not exist in the HTTP protocol itself (see [RFC7230](https://tools.ietf.org/html/rfc7230#section-3.1.1)). But this is a limitation that may be imposed by the HTTP Client, Server or even a Proxy or an Antivirus that parse the HTTP requests. The HTTP specification recommend that at least a size of 8000 bytes should be accepted. For instance the Jetty default configuration is 8kB.

Note that in our current configuration (03/2019) we have a limit of the Header size set to **16kB**, with the Jetty implementation. But this limitation can change, according to the server charge or any other proxy.

Some test has proven that there is no hardware limitation under 256kB... By the way, a limit set to high may allow DDOS attack or charge the server when it is allocating the buffer to process to a request, this is not recommended to increment it. As this limitation may arise from third product (like a proxy !, or a new version of Jetty), we have added another option, on the client part, to automatically put the query part of the URL into the body of the request, where the size limit is, in theory, higher. Then the actual request method will be changed to POST transferred like this to the Restlet server where it will be changed into the original GEt request (If and only if the requested web service implement the AFS helper classes).

This mechanism is not standard, as a GET request should not have a body, and a POST method does not have the same semantic. Moreover the automatic transformation of a GEt into a POST only for encapsulation is a specific function of AFS.

##### Server Request Size Limit

To change the defaut HTTP request header size limit, set the following system property into the config.ini file of the server:

```text
com.arcadsoftware.httprequestheaderlimit = 16384
```

Note that it is not recommended to go over 128kB.

##### Client Request Query proxying

To set the threshold that transform a GET+Query request into a POST+Body one, you can set the following system property to the desired limit:

```text
com.arcadsoftware.httpquerylimit = 15000
```

where "15000" is the limit in byte of the **encoded query part** of the URL. A value of zero force the usage of the request body for all query, and a negative value disable this limitation, which is obviously not recommended, as forcing the usage a POST method is not correct.

This limit represent the size limit of the query part of the URL, there may be a limitation on the whole URL or even on the header total size. Remember that the "query" is not the only part of the header, so this limit must lower than the server request header size limit.

Note that to can override this limitation by setting the corresponding property of the **WebServiceAccess** object (with the method **setQueryLimit**).

#### HTTPS Activation

This article describe how to configure the Security layer over HTTP (i.e. HTTPS) two access to the AFS Web-Services through a encrypted, secured, connection.

To be able to activate HTTPS you need to install a private certificate. To generate this certificate you have 3 options:

1. Generate a certificate with a Certificate authority (CA).
2. Use the automatic [Let's Encrypt](https://letsencrypt.org/) certificate generation.
3. Generate a home made certificate, so called self-signed certificate.

The first one is recommended for production installation, these certificates require a process that can take a few days and require to the client to authenticate himself to the Certificate Authority. These certificates are not provided by ARCAD Software. Let's Encrypt certificate can be automatically generated and are free of charge, but they have a short validity, and require that your server is reachable from internet. At last, self-signed certificate are less secured and need to be manually "accepted" by the client RCP, and this may be a seen as a vulnerability.

The AFS platform propose some tools to generate automatically with Let's Encrypt and Self-Signed Certificates.

For general information about security into AFS Application consult RD:AFS Securité. <!--- INTERNAL LINK OLD WIKI -->

##### Server Side Configuration

###### *HTTP/S Server configuration*

First of all for any solution chosen you have to complete the configuration of the "HTTP Server", from the administrative console :

- Define the public "domain name" as it will be typed by the users from the RCP. If you plan to use a self-signed certificate it may be a local domain name (e.g. the server hostname as set by default), otherwise you have to set a internet DNS routed to the current server.
- Set the TCP port that will be used for HTTPS protocol. This port number must be different from the HTTP Port, the standard HTTPS port number is 443, you can use it if your server allow it.

When the HTTPS server will be configured you will be able to shut down the HTTP server by setting zero (0) as *HTTP port*. But **do not do it now** or you will be unable to configure and test the HTTPS connection.

###### *Install CA Generated Certificates*

Once the certificate generated by the [Certificate authority](http://en.wikipedia.org/wiki/Certificate_authority) (CA), you have to store it into a Key Store. To do so you can use several open source or free software (like [KS Explorer](http://keystore-explorer.org/)).

The KeyStore need to be accessible from the Server file system. You can install it by following this process:

1. From the Administration console of the AFS server go to the "HTTP Server" form (into the "Administration" group).
2. There, you can activate the secured layer, see previous chapter...
3. Set the file path to your Key Store, the password required to open it, its type (JKS is the default type).
4. Type the alias of your private key and its associated password.
5. Then save the configuration.

The server immediately restart in HTTPS mode. You should be able to reconnect to with a *https://* URL.

###### *Using Let's Encrypt Generated Certificates*

Let's Encrypt is a Certificate Authority, created by the non-profit Internet Security Research Group (ISRG), that allow to create free Certificates automatically. These certificate have a short time life, fixed to 90 days[[1]](https://letsencrypt.org/2015/11/09/why-90-days.html). For more details about Let's Encrypt Certificate, also known as ACME Certificates, see <https://letsencrypt.org/how-it-works/>

To generate a Let's Encrypt certificate for your web-service you need to proceed as follow:

1. First of all your server need to have and access to internet to be able to access to the Let's Encrypt web-services.
2. Then you need to own a internet domain name for your web-services.
3. This public domain name need to be routed to your web-services before the Certificate generation. The HTTP port (port 80) need to be routed to the HTTP Server port of your web-services. It can be done through NAT or a reverse-proxy.
4. From within the Administrative console go to the **HTTPS Certificate Generation** configuration section (from the "Administration" group). In the form:  
    1. Type the desired information about your organization...  
    2. You should type a valid email address, that will be used by Let's Encrypt to send a reminder 20 days before the expiration of your certificate. This is optional but can be helpful due to the short time life of the Let's Encrypt certificates.
5. Select the "Let's Encrypt Certificate" action.
6. Wait a little (1 minute more or less) and connect to the web-service with HTTPS.

Once generated by Let's encrypts the certificate is applied and the HTTP server is automatically restarted with HTTPS mode. You will need to reconnect with a *https://* URL and the new port number. The Certificate generation may take some seconds, this is done in a batch process, and need some calls and callback from Let's Encrypt web-services.

If the server do not restart in HTTPS mode then something gone wrong. As the Certificate generation process is a batch, consult the server logs to see what is wrong.

###### *Using Self generated Certificates*

Self-generated Certificates are locally generated certificate, **not** validated by public Certificate Authority. Then when the users will connect to your web-services a warning popup will claim that the certificate is not secured, unless you manually install the generated certificate into the client application *trust store*.

To generate a self-signed certificate follow this process:

1. Within the Administrative console go the **HTTPS Certificate Generation** configuration section (from the "Administration" group). In the form:
    1. Type any information about your organization you want to be included into the certificate.
    2. You may change the default "expiration limit", that is 1 year. This is not recommended to set too long limit for security reasons.
2. Select the "Generate Self-Signed Certificate" action.
3. Wait a little. The generation will create a file "server_public.crt" into the server installation folder. You can take it a distribute it, with a secured channel, to your user to install it onto client application.

Once generated the certificate is applied and the HTTP server is started the HTTPS mode. You will be able to reconnect with a *https://* URL and the HTTPS port. The Certificate generation may take a few seconds (less than 15 seconds).

To install the public certificate onto client applications peek up the "jssecacerts.jks" generated file from the server installation folder and paste it into the client application folder, overwriting the existing file.

##### Auto-regenerate Certificate

The server can automatically regenerate the self-signed certificate or query a renew of the Let's Encrypt certificate. There is no standard protocol that allow to automatically regenerate a CA generated certificate, this have to be done manually.

To activate the automatic renew of the certificate you have to set the "period" of this process. With the Administrative Console go to the **HTTPS Certificate Generation** configuration section (from the "Administration" group) and set the **Automatically renew Certificates** duration (in days).

This duration should not be too short, because it cause an HTTPS restart and invalidate the previous certificate. That may cause a disconnection or the currently connected users.

This duration shout not be too long, and must be a little shorter than the certificate validity, to let you some time to react if the regeneration fail.

When done just "save" the configuration. And the latest certificate, self-signed or Let's Encrypt, will be renewed automatically.

##### Client Side Configuration

From Client side (RCP) there is not required operation if you use a CA or Let's Encrypt generated certificates. These certificates are automatically recognized by Java as valid certificate. Self signed certificate are not, you will have to manually authorize these kind of certificate on **each** client hosts.

If you use a self generated certificate you need to install it into the Client **trust store**. You can accept the certificate at the first connection. Take care are about accepting un-trusted certificate into a non-secure environment (like internet or any where a risk of network hack is possible, like [DNS cache poisonning](https://en.wikipedia.org/wiki/DNS_spoofing) for instance).

The first time RCP application tries to connect server on secured-connection, user is proposed to install certificate:

- either by accepting the certificate is currently offering with the underlying hacking risks.
- either by loading a certificate from file. This file have to be brought to you by the administrator that generated the server certificate (e.g.: the "server_public.crt" generated by the server.)

This step will be repeated if certificate becomes obsolete.

#### Long duration operation web-services

This page address the management of long operation. It offer some implementation hints from the Web-service perspective. The current implementations offer a Pull mechanisms which require that the HTTP client explicitly call the web-services to obtain an accurate information about the state of the long term operation.

##### Long term operations management

When dealing with a REST web-service the time available to generate the response is limited, due to the HTTP protocol. To manage any operation which the computation of the result may exceed 2 seconds, you have to offers an alternative to the requester. Just like the whole REST API logic, you have to respect the HTTP protocol. The primal implementation of this pattern is the provide to the user a "ticket" offering him access to another service which will indicate that the operation is still in progress. By the way generating the ticket will be a POST request and requesting information about the corresponding progress will be a GET.

The following implementation propose to create services with this model: a parent resource will accept POST method to generate a new operation each time it is called, in return the result will include an identifier that will be used to call a child resource (i.e. parent/{identifier} ) to manage the running operation. This approach requite that the HTTP client call the child resource repeatedly to get an accurate progression information, this may lead to a overload of the HTTP server if there is too many operations running at the same time. Some benchmark test may be required here...

From the operation implementation perspective AFS use the **IProgressMonitor** class from Eclipse Equinox. This class allow to follow the progression of the operation, with a kind of percentage of completion and sub-task labels and allow a user cancellation which respect the execution of the operation (i.e. basically this cancellation may allow to the operation implementation to cancel the current work quietly).

##### IProgressMonitor usages

AFS offer multiples implementation of the Equinox interface. Even is they are not directly related to this topic, they may help to test and use the exact same operation implementation that the one used in the following web-services.

You will find more information about the usage of the **IProgressMonitor** [here](https://www.eclipse.org/articles/Article-Progress-Monitors/article.html) and [here](https://www.vogella.com/tutorials/EclipseJobs/article.html#reporting-progress).

###### *com.arcadsoftware.osgi*

The c.a.osgi bundle offer the following classes in the **com.arcadsoftware.osgi** package:

- **ConsoleProgressMonitor**: Allow to redirect the progression information into the Equinox OSGi Console.
- **LoggedProgressMonitor**: Is an implementation which use aggregated log to store the progression message, note that this monitor may be wrapped around any other monitor.
- **SysOutProgressMonitor**: use a terminal shell to print the progression of the operation, with a progress bar, usable by CLI programs.
- **TimerProgressMonitor**: may be used with another monitor, this implementation add a time information about the current operation, with a start date and an estimation of the end date.

##### Map operation progression to Metadata entity

The bundle c.a.metadata offer a IProgressMonitor implementation which allow to store the progression information into a Metadata Entity (two in fact). This approach allow to permently store the progression and the task labels of the execution, which  may cause storages problem if there is too many operation like this !

The class EntityProgressMonitor use 2 Entities to store the progression log, the whole configuration of this implementation is done through these entities:

1. A "Header" Entity: which will be used to store the current state of the operation, this include the following attributes:
    1. **state**: which may be an Integer (may be a reference to a list of states: 0 = waiting, 1 = running, 2 = terminated, 3 = cancelled), or a String, and in that case its value is the localized state code.
    2. **startdate**: a Date the moment of the actual starting of the process.
    3. **duration**: a Date, used to store the estimated ending date during execution, or the actual ending date when the process is done, or an Integer, storing the duration in millisecond of the process (estimation during execution, actual duration when done).
    4. **progress**: a Integer, with a value between 0 and length (100 by default), indicating the actual progression. If the length value of this attribute is negative or null, the value is a percentage.
    5. **stage**: a String storing the latest task (or sub task) name.
2. A "Details" entity: is used to log the progression of the operation, it use the <u>same attributes</u> as the Headed does, plus:
    1. **header**: an integer which is a reference to the Header data.
    2. **substage**: a boolean which indicate that the "stage" text is a sub-task message, or a String which will be used to store the sub-task message itself. In that case, the "stage" attribute always contains the global task message.

All of these attributes are optional. if none are present, or if the entity is not set, then the corresponding information will be dropped. If your entities use different attributes name, each of them must use the metadata "replace" with the name of the replaced attribute. For instance if in your entity the attribute "endDate" is used to store the estimated data of the end of the process, define a metadata tag "replace" with the value "duration". These strings are case sensitive.

The Header data must be created before to use this class. Only one data will be used during the operation, it will be updated each time the progression change. The details data are created (and linked to the header data) during the process. A process may produce zero to many details data, so a way to clear these data must be provided to the end-users.

To use this class you just have to create a new instance with one of the creation methods, according to your usage, with or without a header, a detail entity... and then use it as a normal IProgressMonitor. For instance, this implementation may be used directly into a OSGi event thrown during the creation of the header entity object, you just have to use an asynchrone event, get the header identifier from the vent properties, create the monitor and execute the operation. The monitoring is then done through the Metadata Entities web-services.

##### Use a dedicated Restlet implementation

The c.a.rest bundle offer another implementation of this pattern with a Restlet class: **ProgressMonitoredRestlet**. This class is used to be extended and mapped to a dedicated end-point. It take in charge the record of the progression during a certain lap of time, without using any storage facility. This implementation may surcharge the application memory if there is too many operation run in a short among of time. It does not use any other AFS facilities, this is a pure independent web-service. It is completly agnostic, and only manage the information related ot the progression of the operation, there is no result transmitted through this web-service, no semantic associated to the operation type.

The class will accept POST and GET call on this end-point, a POST will generate the execution of a new operation, and the GET will allow to get information about running operations. It also accept call on the child path /id, and accept the concatenation of multiples identifier, like /id+id+id+..., where id is the identifier of a previously launched operation. The method GET and DELETE are accepted, the DELETE method is used to cancel the operation. The GET methods retrieve the current state of the operation progression the information can be transmitted if XML or in JSON. The XML Schema can be obtained directly from the web-service. The JSON format is the following:

- A GET call on the parent path, or with a concatenation of identifier will return a JSON array.
- A GET with a single identifier will return a JSON object with the following keys :
  - **id**: is the numerical identifier of the corresponding operation.
  - **percent**: is an integer value form 0 to 100, representing the current progression of the operation.
  - **cancelled**: is a boolean value indicating that this operation has been previously cancelled.
  - **startdate**: is an ISO, GMT based, date representation of the actual start date of the operation, if may be not included if the operation is not started yet.
  - **enddate**: provided only is the operation is started, if the operation is running this date is an estimation of the end date, if the operation is ended this is the actuel end date.
  - **ended**: if a boolean, provided only if the operation has been started, equal to true if the operation is terminated. Note that a cancelled operation may still be in progress depending on the implementation of the programs.
  - **tasks**: is a JSON array of objects with the following keys, note that depending of the configuration of the web-service only the lasted sub task label may be included into this array:
    - **name**: the label if the task.
    - **percent**: the percentage of the progression of the global operation when this task was started.
    - **startdate**: the start date of the task, note that a task end when the next task start.

To use this class you just have to set it in a REST branch just like other resource, You will just have to implement the **startOperation** abstract method. This method pass the paramters sent to the web-service, through an URL Encoded Form, the current user and the newly created monitor. in the this method you will have to :

1. Launch the actual operation execution, using the given monitor, in another thread. To do so you can use the **delayedRun** method, it ensure that the operation is started after a small delay.
2. return the unique identifier associate to this operation. This numerical identifier, must be a positive integer, it can be associated to the result of the operation or any semantic you what, you will have to provide the Metadata Entity or the web-service corresponding to it somewhere else. Or you can use the **getNewId()** method. This method generate a new unique number each time it is called. if the method return a null or negative identifier then the operation is removed and an HTTP error code 503 is returned.

This is the minimal implementation required to execute these operation. But you can also override the following methods:

- **onDelete** to check if the current user is able to cancel the operation. By default only the user which have launched the operation can cancel it.
- **onRead** to check if the current user can see the state on the given operation. By default a user can only see the operation he launched himself.
- **getCacheduration** to change the duration (in milli-seconds) of the cache used to store the ended ProgressMonitor. A null or negative value will disable the purge.
- **isKeepTaskTrace** to indicate if all the tast or only the current/last task label must be recorded and communicated. The default value is true, all the task are recorded.
- **isSortTasksAscending** to define the order to present the task into the returned documents, the default value is false, the task are presented in the chronological order, the newer first.
- **getOperationXMLTag** to change the default "operation" tag name in XML documents.
- **getOperationListXMLTag** to change the default "list" tag name in XML documents.

Note that the **ProgressMonitoredRestlet** class implement the **Closeable**, the method **close()** should be called when the Restlet is detached from the branch to avoid resources leak.

#### The "Web" Bundle

##### or How to integrate a static web-site into the web-service HTTP Server

The AFS bundle **com.arcadsoftware.server.web** implement a mechanism that allow any fragment to serve a static web site under the Web-Service HTTP Server.

To do so the fragment just nee to be a fragment of this bundles, with the following line in its MANIFEST.MF:

```text
Fragment-Host: com.arcadsoftware.server.web;bundle-version="1.0.2"
```

And include in its class path a **/web** folder.

Any sub-folder will be accessible through the HTTP server. So any file like: `/web/tests/test.html` will be accessible through an URL like: `http://localhost:5252/tests/test.html`

###### *Default web-root folder:*

If multiple fragment are attached to the **com.arcadsoftware.server.web bundle**, or if the /web folder containt multiples suc-folders. You can define one of these sub-folder as the default "webroot', to do so add the corresponding property to the OSGi configuration, see Web Pages bundle configuration.<!--- INTERNAL LINK SERVER CONF --> If you don't, the first loaded sub-folder will duplicated as the / URL. To avoid this set an empty value to the configuration property.

###### *Remarks:*

- The static resources are by default attached to the "not secured" part of the web-service, i.e. an authentication is not required to access to theses resources. But you can switch to the secure branch by setting the configuration property (see Web Pages bundle configuration<!--- INTERNAL LINK SERVER CONF -->).
- As the sub-folder name is used as a part of the path of the URL, it may conflict with other web services so this folder name must be unique.
- If you define a "webroot" folder (see Web Pages bundle configuration<!--- INTERNAL LINK SERVER CONF -->) the conflict name will concern all the static resources of this folder.
- The REACT script must be compiled with the option "INLINE_RUNTIME_CHUNK=false".

###### *Errors management:*

If any HTTP error is thrown during the serving of the static pages, any request addressed to a sub-folder related to the static pages, a error page can be served instead of the default HTTP response. To do so add an *.html* or an *.xhtml* file in the sub folder of the /web folder in the bundle fragment, with the corresponding error code ad name.

In reality, only the error 404 may be routed like this, so you can only add a page *404.html* or *404.xhtml*. (The current implementation can only throw an 500 error if the OSGi platform does not have access to the file system, or an 401 error,but this one is thrown by other bunldes, before the route if resolved by the com.arcadsoftware.server.web bundle.)

These files must use the UTF-8 charset and only HTML or XHTML mediatype are currently supported.

For instance if the bundle fragment contain the files:

```text
/web/test/index.html
/web/test/404.html
```

A call to the url: `http://localhost:5252/test/test.html` will serve the content of the 404.html file.

### User Actions Log

The User Actions Log is a special log usable to record the users' actions into a dedicated file or in a the database. This service is implemented into the bundle **com.arcadsoftware.server.action.log**. It is based on the OSGi Event service and listen the event topic: com/arcadsoftware/user/action.

According to the configuration of this bundle the event are recorded into a CSV file or into the database in the table **USERACTIONS**. This table must be created into the database, according to the following SQL DDL. Note that versions of AFS starting from 2022.4.22 automatically generate this table.

*USERACTIONS table declaration*

```sql
-- User Action record log.
-- (This table is ussed only if the User Action log is stored into tha database)

create table USERACTIONS (
    UAC_ID integer generated by default as identity primary key,
    UAC_USER integer,
    UAC_LOGIN varchar(50),
    UAC_CODE varchar(50),
    UAC_MESSAGE varchar(255),
    UAC_OCCURENCE integer default 1,
    UAC_DATE timestamp default current_timestamp);

create index UAC_CODE_INDEX on USERACTIONS (UAC_CODE);
create index USR_USERCODE_INDEX on USERACTIONS (UAC_CODE, UAC_USER);

alter table USERACTIONS add constraint UAC_USER_FK foreign key (UAC_USER) references USERS (USR_ID) on delete set null;

--
-- End of User Action record log.
```

If the log is recorded into the database, and <u>only in that case</u>, a corresponding MetaData entity is declared with the type "useraction". This entity may be used to browse the event log.

If the log is recorded into CSV files a size limit and a rolling of files may be configured to limit the size of the log. In the database recording there is **no automatic deletion** of the old recorded events.

Both records are done asynchronously, according to the delay given in the configuration.

#### Declare User Action event

AFS generate some events, as described bellow, but any bundle can add any kind of new events into the log.

##### User Action API

The **ActionBroadcast** class from the package **com.arcadsoftware.server.action.log** allow to declare the user action event with a simple call of the method **broadcast** (see javadoc for details).

But even without this API sending an User Action event is quite simple, you have to post an **OSGi Event**, with the topic "com/arcadsoftware/user/action" and the following properties:

- **uid** (Integer): for the User internal ID corresponding to the user which cause this event.
- **login** (String): the login of this user, may be null, this information is useful if the user ID is unknown or not applicable.
- **code** (String): the event code (should be used to identify a category of messages), you should take care to use a non already used code.
- **message** (String): the event message itself.
- **date** (Date): the original date, this parameter is optional as the date of the treatment of this event will be used as a date by default.

##### Administrative Console

The AFS administrative console automatically record all actions run from it. The event message present the localized (with the server Locale) name of the Console Section and the Action ID. The event code is "console".

The consultation of the section is not logged.

##### MetaData Entities

In the MetaData entities declaration files you can use the following metadata to declare the corresponding User Action Events:

- **logCreate**:  This Entity metadata will generate a User Action Event each time a data will be created through the AFS web-services.
- **logUpdate**: This Entity metadata will generate a User Action Event each time a data will be updated through the AFS web-services.
- **logDelete**: This Entity metadata will generate a User Action Event each time a data will be deleted (hard or soft deletion) through the AFS web-services.
- **logLink**: This Link metadata will generate a User Action Event each time an instance of this link is created.
- **logUnlink**:  This Link metadata will generate a User Action Event each time an instance of this link is created.

The value of these metadata is the event message to generate. The code of the event will be equal to the Entity type. These messages may use tag which will be replaced by the attributes values of the corresponding data. The MetaDataFormater class is used to replace the attributes reference by their values. This class use format string as described in the javadoc:

```text
The MetaDataFormater can be used to format a String according to values of a BeanMap.

Format are string with %attribute% keys, if the "attribute" is not found in the associated MetaDataEntity then the text "attribute" will stay in the final text.

If you want to use the % character place %% in the format string.

Parameters can be used with "|" (pipe) character. Some parameters can be repeated into the same key :

    - %att1|att2% if the attribute "att1" is not defined then the attribute "att2" will be used.
    - %att|100% represent the maximal string length of the attribute representation. If it is longer it will be truncated.
    - %att|-100% will add white spaces at the end of the attribute if its string representation is lower than 100 characters.
    - %att|a text% will use "a text" as place holder if the given attribute does not exist. Note: "a text" must not be a potential attribute text.
    - %|% will be replaced by the pipe character.

For instance theses strings are valid formats :

    - "[%code%] %name%"
    - "[%code%] %name|text|80%"
    - "[%code%] %name|text|80|Default String%"
    - "%this is not an% attribute% but there% is invisible %% everywhere."
```

The Link events are thrown only if the link is exploited in the corresponding direction, e.g if two entities A and B are linked together it may be 2 links definitions, one in the entity A and another into the entity B, to properly generate the log relative to this association you have to declare it in the 2 links definitions. These events use a formater called **MetaDataLinkFormater**, derived from the one above, which allow to use the attributes of the both entities into the format string, to avoid name conflict you can prefix the attributes codes with "source." or the type of the current entity, or with "target." or the type of the referenced entitiy.

Notes:

- These events are thrown by the Web-service, so server side modification will be not recorded... If a server operation must generate a User Action Event please use the **ActionBroadcast** class.

AFS bundles declares such events for the Creation, Update and Deletion of the following entities:

- user (in the AFS version 2022.4.22 and above).
- profile (in the AFS version 2022.4.22 and above).
- localauch
- ldapauth
- ibmauth
- winauth

##### HTTP Authentication

The Rest authentification bundle will automatically generate an User Action event each time a web-service call pass through it, in other words, for all resources connected to the /secure branch. this event is thrown with the code "http_auth" if the authentication is successful, if the login or password is wrong or if the user is locked, each time with a different message.

Note that is case of an unsuccessful authentication event message then the User Id is not defined, obviously.

Moreover the web-service /currentuser broadcat a "chg_pwd" event  when a user change its own password.

#### Recap AFS defined user action codes

AFS wil generate the following User Actions events, according the the used version and the currently installed bundles. These event code must be considered as reserver codes:

- **http_auth**: thrown when an HTTP authentication is requested.
- **chg_pwd**: thrown when a user change its own password through /currentuser service.
- **console**: thrown when an action is performed into the Administrative console.
- **user**: thrown when a user record is modified.
- **profile**: thrown when a user profile record is modified.
- **localauth**: thrown when a user local identification record is modified.
- **ldapauth**: thrown when a user LDAP identification is modified.
- **ibmauth**: thrown when an IBM i user identification is modified.
- **winauth**: thrown when a MS Windows user identification is modified.

#### Configuration {#database-configuration}

Configuration located in the file *com.arcadsoftware.server.action.log.cfg* or in the section *[ Server Action Log ]* of the file *osgi.cm.ini*.

This section manages the user action logging facility, which can be used to store critical user actions into the application database or into a log file (in CSV format).

**cache.delay**

| Parameter      | Type        | Default value |
| -------------- | ----------- | ------------- |
| cache.delay    | Integer     | 30            |

This parameter define the delay, in seconds, used to cache the log message before to store them.

**storage**

| Parameter      | Type        | Default value |
| -------------- | ----------- | ------------- |
| storage        | String      |               |

Define kind of storage used for the log, there is two options:

- **database**: The log will be stored into the application Database into the table USERACTIONS.
- **file**: The log will be stored into a CSV file on the server file system. The file name and other parameters relative to the file storage are defined by the following parameters.

En Empty value disable the log.

**storage.file.size**

| Parameter         | Type        | Default value |
| ----------------- | ----------- | ------------- |
| storage.file.size | Integer     | 1000          |

Define the maximal of row in a file, once the file is full a new one is created. A value of zero disable this limit, only one file will be used to store the log.

**storage.file.roll**

| Parameter         | Type        | Default value |
| ----------------- | ----------- | ------------- |
| storage.file.roll | Integer     | 0             |

If different from zero and higher than one, this parameter define the number of different files will be keep. This parameter is usable only if a **storage.file.size** is defined,; once a corresponding number of file is created, the file counter restart from zero, overwriting the oldest file.

**storage.file.name**

| Parameter         | Type        | Default value         |
| ----------------- | ----------- | --------------------- |
| storage.file.name | String      | ./log/useractions.csv |

Define log file name. if the parameters **storage.file.size** and **storage.file.roll** are defined this file name may include a placeholder "%d" which will be replaced by the current number of the file. Ifd not present the placeholder will be automatically added at the end of the file name (e.g. "./log/useractions%d.csv")

Different placeholder may be use. For instance "%o" and "%x" will respectively present the file number in base eight or in base sixteen. "%3d" will pad the number with spaces to at least 3 characters, while "%03d" will do the same but with "0" (zeros).

**ignore**

| Parameter   | Type    | Default value |
| ----------- | ------- | ------------- |
| ignore      | String  |               |

This parameter allow to ignore some messages codes. The value of this parameter is a space separated list of codes. Any user action message with the corresponding code will not be stored.

### Work with Database

This article details how to works with a Database in an AFS Server. It present how the database definition script must be made, the tools which may help the developer and how the CI integrate the generation of the required deliverable.

#### Database definition

Starting from the AFS version 2022.04, the database management is done using a "source code" paradigm. The developer is responsible from the database definition, and he/she manage it just like other source code of this project. The database definition is stored into the OSGi bundle of the product, developed to be hosted into an **AFS Server**. This definition are made using SQL language and the files storing it (.sql files) are versioned to ensure the management of the database update. These files location and names follow a very strict nomenclature to allow the automatic build process and other tools to generate the deliverable databases and update scripts.

##### Database definition nomenclature

The database definition files must me stored into a **database** sub-folder of the **META-INF** folder of any bundle witch is part of the product. You can create an unique SQL file for the whole database management or multiple file, for instance near the corresponding entities.xml files related to, this is up to you, but you should not mix up the files, i.e. if you create a Table in some bundle manage the evolution of this table in the same bundle.

The file name must be build like the following pattern: **V*xxx*\[\_*yyy*\]\[\_*dbtype*\].sql**

Where:

- *xxx* is the database version number. the versionnumber, starting for zero, allow to manage the evolution of the database, and generate the upgrade scripts. The zero version correspond to the initial creation of your product database form the original release of it... or the fist release that use this new process.
- *yyy* is a order number, this optional number allow to order the file execution into the same version level. For instance, if you have decided to use multiple definition files, some file may required to be executed after some other, this number allow to ensure that it will be done as you defined it.
- *dbtype* is a keyword, equal to **h2** or **pg** and indicate that this file will be used only in the creation of the specified database type, i.e. H2 database or PostgreSQL. Please note all file witch did not specify a database type will be executed in both generation, os if one of your view does not have the same representation in H2 and PG you will have to put its declaration into one \_h2.sql file **and** in one \_pg.sql not in one unspecified file !

So, for instance, a database definition file applied to the third version of the database, that should be executed in a second phase, and specific to the PostgreSQL **must** be named: **/META-INF/database/V3_1_pg.sql**

##### Database Versioning

To manage the Database update, the versioning information of the database structure must be included into the database itself. The AFS database management add a dedicated table, named **ARCADDBV** to the the database definitions:

```sql
create table ARCADDBV (
    DBV_ID integer generated by default as identity primary key,
    DBV_CODE varchar(50),
    DBV_VERSION integer,
    DBV_LABEL varchar(255),
    DBV_UPDATE timestamp default current_timestamp);
```

This table is filled during the Database installation and update, with lines which define the installed versions of the database.

The developer does not have to worry about this table because the integration program of the V*.sql file generate automatically the version number according to the file number.

##### Definition order of AFS

Use usage of the order number is up to you, they will order the execution of the file for the database generation, and the construction of the update scripts. It is up to you to use it or not, if you chose to use a unique file to store the whole declaration of your database you will not need it. But as your product is dependenfrom AFS and as AFS use the same process wou may have to use it to connect your database part to the one declared by AFS bundles.

The AFS bundle manage the piece of database related to the Metadata entities they declare. These table will be installed and updated before the tables related to the product database, so you can refer or alter these definition in your SQL scripts:

- The table **ARCADDBV**, used to the database versioning, is declared with the default order (zero).
- The tables **USERS**, USER_TITLES , **PROFILES**, PROFILES_RIGHTS and the view USER_RIGHTS, related to the user management, are declared with the default order (zero).
- The table **IBMIAUTH**, **LOCALAUTH**, **LDAPAUTH** and **WINAUTH**, related to the corresponding authentication schema, are declared with the level 2 (two).

According to the AFS usage you made in your product you may not have access to all these tables into your database.

The usage of these order number in AFS means that if some of your tables are related to the USERS table, in a foreign key, then this table, or at least the foreign key must be declared with an order higher or equal to 1 (one).

##### Generic SQL dialect

This chapter describe the convention and the generic SQL instruction which can be used to define a SQL code usage on all supported databases. As H2 Database use a flexible SQL syntax, generating a "generic SQL code" which run into H2 is not enough, other database may have a more strict parsing of SQL code.

###### *Naming*

Due to an historical convention all the names must be written in upper case, with the following concerns:

- The Tables and Views name are **plural names**.
- Each column name has a **prefix of three letters** followed by an underscore and the actual name of the column.
- The primary key column is name **_ID**.
- The column used for soft deletion is **_DELETED**.
- The column storing the last modification date is **_UPDATE**.
- Do **not double quote** names.

###### *Comments*

Add comments in your SQL code, just like in any other kind of code.

To do so use the line prefix **--** (double minus) to start a line a comment, this is the most generic kind of comment.

As the SQL files are assembled into a single file per version, you should add a comment header and ans a comment footer to your files to identify them into the global generated file.

###### *SQL Types*

To be able to map AFS Metadata entities to the correct SQL type it is recommended to use the following types, associated with the corresponding with default values:

| Java type    | SQL type         | Default values sample          |
| ------------ | ---------------- | ------------------------------ |
| Integer      | **integer**      |                                |
| BigInteger   | **biginteger**   |                                |
| String       | **varchar**(xxx) | ''                             |
| Float        | **float**        |                                |
| Boolean      | **integer**      | **0** (false) and **1** (true) |
| Date         | **timestamp**    | **current_timestamp**          |

###### *Table declarations*

All tables must declare a auto incremented primary key, with an integer type and using the name _ID. to do so use the following column declaration:

```sql
XXX_ID integer generated by default as identity primary key,
```

if the table use the soft deletion of AFS, and the recording of the last modification date, add the following columns replace the XXX prefix with the table prefix:

```sql
XXX_DELETED integer default 0,
XXX_UPDATE timestamp default current_timestamp,
```

###### *Indexes and constraints*

Add some indexes to your table according to the most used selection conditions, the indexes may drastically improve the performance of the data access on large tables.

Define the referential constraint (i.e. foreign key) <u>only</u> on the primary key of the targeted table.

For "link" tables, i.e. the table which implement an AFS Matadata Link, declare the foreign keys with the sentence "**on delete cascade**" to ensure that the "link" will be removed as soon as one of the link data is removed.

###### *View declarations*

The views are the most difficult object to declare in a generic SQL code.  Here are some advises to produce Views declaration the most compatible between supported databases.

- Identify the selected columns and use aliases to avoid names collisions.
- PostgreSQL does not support the ROWNUM()  function of H2, you have to use ROW_NUMBER() OVER(ORDER BY *COL_ID*) instead and create 2 sql script (one for h2 and another one for postgreSQL).
- Inline tables must be declared using the VALUES SQL structure:  
    ```sql
    select ID, VAL from ( values (0, 'NO'), (1, 'YES') ) as X ( ID, VAL)
    ```
    Instead of the TABLE instruction, which is H2 specific:
    ```sql
    select ID, VAL from table ( "ID" int = row (0, 1), "VAL" varchar = row ('NO', 'YES') )
    ```

###### *Data declarations*

When you insert data in the database code, do it without the primary key value, which will be auto generated, if you have to insert a data with its primary key number, you will have to manually update the sequence to a higher value.

#### Database Generation Wizard

*TODO: This wizard is not available for this release.*

#### Database CI generation

ware To integrate the database management into your Project consult the software factory documentation.

##### Generation of Database creation and update scripts

The CI integration script will create a set of upgrade file, located into the ./database/upgrade/ folder. these file identify the database incremental version update script with the following names:

- **AFS_Vxxx\[\_h2/\_pg\].sql** for the AFS part of the database.
- **\[ProductCode\]\_Vxxx\[\_h2/\_pg\].sql** for the product part of the database.

where xx is the version number of the database after execution of the script.

\_h2 or \_pg suffix are used for script specific to this databases, the file without suffix is a generic script applicable to all other supported databases.

##### Generation of database data migration scripts

| Script                      | Purpose                                       |
| --------------------------- | --------------------------------------------- |
| drop_fk_constraints.sql     | Drop of referential integrity constraints     |
| create_fk_constraints.sql   | Creation of referential integrity constraints |
| export_H2_csv.sql           | H2 commands to export table data to csv       |
| import_postgresql_csv.sql   | Postgresql command to import csv to table     |
| set_sequences.sql           | Set sequences number                          |

###### *Create the sql file for the creation of tables: create_tables.sql*

The SQL file **create_tables.sql** includes DDL statements ***CREATE TABLE*** and ***CREATE INDEX***.

Warning: The script must not have any declaration of integrity referential constraints in the table.

The script is maintained by the developers.

To automatically generate this script, a development is needed in AF4DB or the use of external tool.

###### *Create the sql file to drop referential integrity constraints: drop_fk_constraints*

The SQL file **drop_fk_constraints.sql** includes DDL statements ***`ALTER TABLE schema.table_name DROP CONSTRAINT IF EXISTS constraint_name CASCADE;`***

The script is created by AF4DB on the PostgreSQL database model to deliver.

Execute the following code to generate the SQL file.

```java
// Get PostGreSQL AF4DB Session factory
IAf4dbSessionFactory sessionFactory = SessionHelper.getSessionFactory("Postgresql");
 
// Set AF4DB Session factory properties HashMap<String, Object> props = new HashMap<>();
props.put(IPostgresqlSessionParameters.PARAM_URL,"jdbc:postgresql://server:port/database_name?user=user&password=password");
 
// Get PostGreSQL AF4DB Session
IAf4dbSession session_postgres = (IAf4dbSessionJDBC) sessionFactory.getSession(props);
 
// Set the schema to get the data model
DataFolder schema = new DataFolder(AbstractModelExplorerJDBC.OBJECTTYPE_SCHEMA, "schema");
 
// Get AF4DB Explorer product
IModelExplorer explorer = session_postgres.getProduct(IModelExplorer.class);
 
// Get the data model of schema
SqlDataModel dataModel = (SqlDataModel) explorer.getModel(schema, monitor);
 
// Set the SQL file name
File sqlFile = new File("drop_fk_constraints.sql");
 
// Create the SQL file
dataModel.writeDdlAlterTableDropFk(sqlFile);
```

###### *Create the sql file to add referential integrity constraints to table: create_fk_constraints*

The SQL file **create_fk_constraints.sql** includes DDL statements ***`ALTER TABLE table_name ADD CONSTRAINT constraint_name FOREIGN KEY (colum[,column]) REFERENCES table-ref_name (column[,column]) ON DELETE delete_reference_rule ON UPDATE update_reference_rule;`***

The script is created by AF4DB on the PostgreSQL database model to deliver.

Execute the following code to generate the SQL file.

```java
// Get PostGreSQL AF4DB Session factory
IAf4dbSessionFactory sessionFactory = SessionHelper.getSessionFactory("Postgresql");

// Set AF4DB Session factory properties HashMap<String, Object> props = new HashMap<>();
props.put(IPostgresqlSessionParameters.PARAM_URL,"jdbc:postgresql://server:port/database_name?user=user&password=password");

// Get PostGreSQL AF4DB Session
IAf4dbSession session_postgres = (IAf4dbSessionJDBC) sessionFactory.getSession(props);

// Set the schema to get the data model
DataFolder schema = new DataFolder(AbstractModelExplorerJDBC.OBJECTTYPE_SCHEMA, "schema");

// Get AF4DB Explorer product
IModelExplorer explorer = session_postgres.getProduct(IModelExplorer.class);

// Get the data model of schema
SqlDataModel dataModel = (SqlDataModel) explorer.getModel(schema, monitor);

// Set the SQL file name
File sqlFile = new File("create_fk_constraints.sql");

// Create the SQL file with the DDL sql statements
dataModel.writeDdlAlterTableAddFk(sqlFile);
```

###### *Create the sql file for the creation of views: create_views.sql*

The SQL file **create_views.sql** includes DDL statements ***CREATE VIEW***.

The script is maintained by the developers.

###### *Create the sql file for the creation of H2 commands to export H2 data to csv files: export_H2_csv.sql*

Th script **export_H2_csv.sql** include H2 commands to export table data to csv file. One export of table corresponds to a csv file with the name of the table, then there are as many csv files as tables. The csv files are created in the user home directory.

The list of tables to export is the list of tables of the delivered version, found also in the script **create_tables.sql**.

***`CALL CSVWRITE('[directory][table].csv', 'SELECT [columns] FROM [table]','charset=UTF-8');`***

The script is provided by AF4DB.

Execute the following code to generate the SQL file.

```sql
// Get PostGreSQL AF4DB Session factory
IAf4dbSessionFactory sessionFactory = SessionHelper.getSessionFactory("Postgresql");

// Set AF4DB Session factory properties HashMap<String, Object> props = new HashMap<>();
props.put(IPostgresqlSessionParameters.PARAM_URL,"jdbc:postgresql://server:port/database_name?user=user&password=password");

// Get PostGreSQL AF4DB Session
IAf4dbSession session_postgres = (IAf4dbSessionJDBC) sessionFactory.getSession(props);

// Set the schema to get the data model
DataFolder schema = new DataFolder(AbstractModelExplorerJDBC.OBJECTTYPE_SCHEMA, "schema");

// Get AF4DB Explorer product
IModelExplorer explorer = session_postgres.getProduct(IModelExplorer.class);

// Get the data model of schema
SqlDataModel dataModel = (SqlDataModel) explorer.getModel(schema, monitor);

// Set the SQL file name
File sqlFile = new File("export_H2_csv.sql");

// Create the SQL file with the DDL sql statements
dataModel.writeH2csvWriteTable(sqlFile);
```

###### *Create the sql file for the creation of PostgreSQL commands to import csv data to tables: import_postgresql_csv.sql*

The script **import_postgresql_csv.sql** loads csv data to PostgreSQL tables. Before loading the data, a ***TRUNCATE*** command is done in order to execute the script again without duplicates.

***`\echo [table]`***

***`TRUNCATE [table];`***

***`\copy [table] FROM '[table].csv' WITH CSV HEADER ENCODING 'UTF8'`***

The script is provided by AF4DB.

Execute the following code to generate the SQL file.

```java
// Get PostGreSQL AF4DB Session factory
IAf4dbSessionFactory sessionFactory = SessionHelper.getSessionFactory("Postgresql");

// Set AF4DB Session factory properties HashMap<String, Object> props = new HashMap<>();
props.put(IPostgresqlSessionParameters.PARAM_URL,"jdbc:postgresql://server:port/database_name?user=user&password=password");

// Get PostGreSQL AF4DB Session
IAf4dbSession session_postgres = (IAf4dbSessionJDBC) sessionFactory.getSession(props);

// Set the schema to get the data model
DataFolder schema = new DataFolder(AbstractModelExplorerJDBC.OBJECTTYPE_SCHEMA, "schema");

// Get AF4DB Explorer product
IModelExplorer explorer = session_postgres.getProduct(IModelExplorer.class);

// Get the data model of schema
SqlDataModel dataModel = (SqlDataModel) explorer.getModel(schema, monitor);

// Set the SQL file name
File sqlFile = new File("import_postgresql_csv.sql");

// Create the SQL file with the DDL sql statements
((PostgresqlModelExplorer) explorer).writeImportFromCsvToTables(sqlFile, dataModel);
```

###### *Creation the sql file for the creation of commands to set PostgreSQL sequences: set_sequences.sql*

The script **set_sequences.sql** set sequences number of IDENTITY column for the tables of the version.

***`SELECT setval(pg_get_serial_sequence([table], [colonne identity]), coalesce(max([colonne identity]), 0)+1, false) FROM [table];`***

The script is provided by AF4DB.

Execute the following code to generate the SQL file.

```java
// Get PostGreSQL AF4DB Session factory
IAf4dbSessionFactory sessionFactory = SessionHelper.getSessionFactory("Postgresql");

// Set AF4DB Session factory properties HashMap<String, Object> props = new HashMap<>();
props.put(IPostgresqlSessionParameters.PARAM_URL,"jdbc:postgresql://server:port/database_name?user=user&password=password");

// Get PostGreSQL AF4DB Session
IAf4dbSession session_postgres = (IAf4dbSessionJDBC) sessionFactory.getSession(props);

// Set the schema to get the data model
DataFolder schema = new DataFolder(AbstractModelExplorerJDBC.OBJECTTYPE_SCHEMA, "schema");

// Get AF4DB Explorer product
IModelExplorer explorer = session_postgres.getProduct(IModelExplorer.class);

// Get the data model of schema
SqlDataModel dataModel = (SqlDataModel) explorer.getModel(schema, monitor);

// Set the SQL file name
File sqlFile = new File("set_sequences.sql");

// Create the SQL file with the DDL sql statements
((PostgresqlModelExplorer) explorer).writeSetSequencesIdentityMaxPlusOne(sqlFile, dataModel);
```
