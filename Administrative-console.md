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

There is two kind sections, the declarative ones and the Java implemented ones, which are declared as OSGi services. From a client perspective both section are identical. A section is identifier by a unique name, called here as the Section IDentifier, or SID. The content of a section, served as an XML of a JSON document, may content the following elements:

* **text**: Represent a simple text message to be printed on screen for the user information.
* **property**: Represent a value presentation which may be edited by the user, and must be returned in the result for the execution of any action.
* **set**: Represent the beginning of a new group of coherent properties.
* **action**: Represent an action which may be executed from this section. 

Each of these element possess a particular set of properties, including a "label" to present to the end user and for the "property" object the value to be edited. This presentation is really similar to simple HTML Form presentations.

The web-services may also serve an XSD document describing this content.

## Declarative section

Two different kind of declarative section may be included in any bundle the declaration is done in an XML file called **consoles.xml**, in the META-INF folder. this files may contain a set of "configuration" or "section" object. The first one is a section attached to a OSGi Configuration admin dictionary. It may arrange the presentation of the properties contained in the configuration. The second "section" type is associated to a groovy screen which will be executed when the corresponding action is selected. It allow a more elaborated management without the need to create an OSGi service section.


## OSGi service's Section

The OSGi service to be implemented to represent a section is based on the interface: `com.arcadsoftware.rest.console.IRestConsoleSection`

This service may also implement the interface `com.arcadsoftware.rest.console.IActivableConsoleNode` if this section may be programatically disabled.

This service will generate the section Form, according to the client language, and will be called each time an action is executed.


## Section extension

Any section, declared in an consoles.xml file or with a java OSGi service, may be extended by new action, by implementing an OSGi service with the interface: `com.arcadsoftware.rest.console.IConsoleActionService` (use the abstract class AbstractConsoleActionService from the same package, this class offer a set of utility method to generate the action response). This service must be associated to a service property "com.arcadsoftware.console.sections" (use the constant IConsoleActionService.PROP_SECTIONIDS). The value of this property must be a list of section identifier (SID) separated by space characters.

An action registered this way will be automatically added to the corresponding sections.
