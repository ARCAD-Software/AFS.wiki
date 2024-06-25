The **administrative console**, is a service offered by the AFS bundle `com.arcadsoftware.server.restful.console`. It publish three set of web-services related to the [OSGi Configuration Admin service](https://docs.osgi.org/specification/osgi.cmpn/7.0.0/service.cm.html) (but not only):

* /config/ allowing to access to "public" properties from the server configuration.
* /admin/config/ offer a direct interface to the complete configuration (for authorized user).
* /remote/console/ offer a structured interface to the configuration.

# Public configuration parameters

Each Configuration Dictionary from the OSGi configuration admin service may include a property named "public.system.parameters" this property will list the names of other properties form this same dictionary, separated by a white space, which will be published by the /config/ services. These service are only accessible through a GET method. No authentication is required to access to them.

* `/config/` list the Permanent ID (PID) of all configuration dictionary currently containing the "public.system.parameters" property.
* `/config/{pid}` list the public properties of the given configuration dictionary. Note that properties not explicitly stored in the configuration are not listed here.
* `/config/{pid}/{property}` return the current value of the given property in the given configuration dictionary.

All of these services may return XML, XSD or JSON responses.

# Configuration administration

User owning the following access rights can respectively remotely read or modify the OSGi Configuration:

* Server configuration parameters consultation (Access Right number **6**)
* Server configuration parameters modification (Access Right number **7**)

Theses access right give an access to the following web-services:

* `/admin/config/` list all PID of the currently declared OSGi configuration dictionaries.
* `/admin/config/{pid}` List, or allow to set the given OSGi configuration dictionary. This service may be acceded through POST, PUT or DELETE methods the payload for POST and PUT method may use WWW-URL Encoded Form, XML or JSON.

All of these services may return XML, XSD or JSON responses.

# Remote Administrative Console

This latest set of configuration related services is more versatile than the previous ones. They allow to present the server configuration as sets of configuration forms, called "sections". Each section may be declared in a XML file or associated to an OSGi service implemented on the server. This may allow to access to the OSGi configuration dictionary in a more convenient way but also to propose more extended services related to the configuration, and based on a Form a-like presentation.

These services are accessible to any authenticated user with the "Administrative Console access" right (Access Right number **2**).

* `/remote/console/` list all sections of the administrative console, grouped by categories. This list is ordered by the server code.
* `/remote/console/{sid}` return the content of a section of the administrative console, according to its Section IDentifier.
* `/remote/console/{sid}/{aid}` perform the execution of an action defined by the given section. Each section define at least one default action named "save". Each action execution is performed through a POST method with an WWW-URL Encoded Form, including the whole content of the section.


