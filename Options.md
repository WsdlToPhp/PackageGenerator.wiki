__Available options__

When a command line option name is indicated such as `composer-name`, you should be aware that it has to be prefixed with `--`:
```bash
$ wsdltophp --composer-name="my/sdk"
```

- Required options
    - [WSDL URL or path](#wsdl-url-or-path)
    - [Destination](#destination)
    - [Composer name](#composer-name)
    - [Force](#force)
- Class naming
    - [Prefix](#prefix)
    - [Suffix](#suffix)
- Basic authentication
    - [Login](#login)
    - [Password](#password)
- Proxy settings
    - [Proxy host](#proxy-host)
    - [Proxy port](#proxy-port)
    - [Proxy login](#proxy-login)
    - [Proxy password](#proxy-password)

## Required options

### WSDL URL or path

This is the absolute url or the absolute/relative path from which the WSDL has to be loaded.

- Command line option name: `urlorpath`
- Methods names:
    - $options->`setOrigin`(string $origin)
    - $generator->`setOptionOrigin`(string $origin)

### Destination

This is the absolute/relative path where the package has to be generated into.

- Command line option name: `destination`
- Methods names:
    - $options->`setDestination`(string $destination)
    - $generator->`setOptionDestination`(string $destination)

### Composer name

This option is required in order to generate the composer.json file with a valid composer name. If you do not want to provide a composer name then you MUST set the option [standalone](#standalone) to `false`.

- Command line option name: `composer-name`
- Methods names:
    - $options->`setComposerName`(string $composerName)
    - $generator->`setOptionComposerName`(string $composerName)

### Force

__/!\\ Command line only /!\\__

Without this option, the generator will display all the options that are going to be used to generate your package.

Command line option name: `force`

The output without this option is such as below:
```
 Start at 2016-11-30 01:15:12
  Generation not launched, use "--force" option to force generation
  Generator's option file used: /path/to/your/configuration/file.yml
  Used generator's options:
    category: "cat"
    gather_methods: "start"
    generic_constants_names: false
    generate_tutorial_file: true
    add_comments: {"date":"2015-04-22","author":"Me","release":"1.1.0","team":"Dream"}
    namespace_prefix: "My\\Project"
    standalone: true
    validation: true
    struct_class: "\\Std\\Opt\\StructClass"
    struct_array_class: "\\Std\\Opt\\StructArrayClass"
    soap_client_class: "\\Std\\Opt\\SoapClientClass"
    origin: "http:\/\/developer.ebay.com\/webservices\/latest\/ebaySvc.wsdl"
    destination: "\/var\/www\/Api\/"
    src_dirname: "SoapClient"
    prefix: "Api"
    suffix: "Project"
    basic_login: "*******"
    basic_password: "*******"
    proxy_host: "****************************"
    proxy_port: "*******"
    proxy_login: "*******"
    proxy_password: "*******"
    soap_options: []
    composer_name: "wsdltophp\/package"
    composer_settings: {"config":{"disable-tls":true},"require":{"wsdltophp\/wssecurity":"dev-master"}}
    structs_folder: "Structs"
    arrays_folder: "Arrays"
    enums_folder: "Enums"
    services_folder: "Services"
 End at 2016-11-30 01:15:12, duration: 00:00:00
```

## Class naming

### Prefix

If you wish to prefix all the generated classes, you can pass the string you want and it will be used to prefix every generated class as it is.

- Command line option name: `prefix`
- Methods names:
    - $options->`setPrefix`(string $prefix)
    - $generator->`setOptionPrefix`(string $prefix)

### Suffix

If you wish to suffix all the generated classes, you can pass the string you want and it will be used to suffix every generated class as it is.

- Command line option name: `suffix`
- Methods names:
    - $options->`setSuffix`(string $suffix)
    - $generator->`setOptionSuffix`(string $suffix)

## Basic authentication

These two options are useful only when the WSDL is protected by a Basic HTTP Authentication.

### Login

The login that has been provided to you.

- Command line option name: `login`
- Methods names:
    - $options->`setBasicLogin`(string $login)
    - $generator->`setOptionBasicLogin`(string $login)

### Password

The password that has been provided to you.

- Command line option name: `password`
- Methods names:
    - $options->`setBasicPassword`(string $password)
    - $generator->`setOptionBasicPassword`(string $password)

## Proxy settings

These options are useful only when you're behind a proxy.

### Proxy host

Your proxy host.

- Command line option name: `proxy-host`
- Methods names:
    - $options->`setProxyHost`(string $host)
    - $generator->`setOptionProxyHost`(string $host)

### Proxy port

Your proxy port (often `3128`).

- Command line option name: `proxy-port`
- Methods names:
    - $options->`setProxyPort`(string $port)
    - $generator->`setOptionProxyPort`(string $port)

### Proxy login

Your proxy login if any.

- Command line option name: `proxy-login`
- Methods names:
    - $options->`setProxyLogin`(string $login)
    - $generator->`setOptionProxyLogin`(string $login)

### Proxy password

Your proxy password if any.

- Command line option name: `proxy-password`
- Methods names:
    - $options->`setProxyPassword`(string $password)
    - $generator->`setOptionProxyPassword`(string $password)


- _**Optional**_ directories structure:
    - **\-\-src-dirname** _(default: `src`)_: by default,  classes directories are generated under the `destination`/src directory. If you wish your classes directories to be generated at the root folder, then you **MUST** pass:
        - `'/'` as option value to the command line
        - `''` to the `Generator::setOptionSrcDirname` method
        - `''` to the `GeneratorOptions::setSrcDirname` method
    - **\-\-category**:
        - **cat** _(default)_, each class is put in a directory that matches its type such as:
            - **ArrayType**: any array type class
            - **EnumType**: any class that only contains constants _(enumerations)_
            - **ServiceType**: classes that contains the methods matching the _operations_
            - **StructType**: any class that is a _simpleType_ or _complexType_ or an _abstract_ element
        - **none**: all the classes are generated directly in the root directory defined by the destination
    - **\-\-structs-folder**: each struct is created in a sub directory of the root **src** folder. By default, the directory is named _StructType_
    - **\-\-arrays-folder**: each array is created in a sub directory of the root **src** folder. By default, the directory is named _ArrayType_
    - **\-\-enums-folder**: each enumeration is created in a sub directory of the root **src** folder. By default, the directory is named _EnumType_
    - **\-\-services-folder**: each service class is created in a sub directory of the root **src** folder. By default, the directory is named _ServiceType_
- _**Optional**_ operation gathering method, if you have **getList**, **getUsers**, **getData** and **setUser** as operations:
    - **\-\-gathermethods**:
        - **start** _(default)_: you'll have one **Get** class that contains the **getList**, **getUsers** and **getData** methods and another class **Set** that contains only the **setUser** method
        - **none**: you'll have only one class that contains all the methods **getList**, **getUsers**, **getData** and **setUser** methods
        - **end**, you'll have 4 classes:
            - **List** that contains the **getList** method,
            - **User** that contains the **setUser** method,
            - **Users** that contains the **getUsers** method,
            - **Data** that contains the **getData** method
- _**Optional**_ generated classes namespace and inheritance:
    - **\-\-namespace**: prefix classes' main namespace with your namespace
    - **\-\-standalone** _(default: ```true```)_: enables/disables the installation of the [PackageBase](https://packagist.org/packages/wsdltophp/packagebase) package that contains the base class from which StructType, ArrayType and ServiceType classes inherit. If enabled, you MUST provide the ```composer-name``` option
    - **\-\-struct** _(default: \WsdlToPhp\PackageBase\AbstractStructBase)_: sets the class from which StructType classes inherit, see [StructInterface](https://github.com/WsdlToPhp/PackageBase#structinterface)
    - **\-\-structarray** _(default: \WsdlToPhp\PackageBase\AbstractStructArrayBase)_: sets the class from which StructArrayType classes inherit, see [StructArrayInterface](https://github.com/WsdlToPhp/PackageBase#structarrayinterface)
    - **\-\-soapclient** _(default: \WsdlToPhp\PackageBase\AbstractSoapClientBase)_: sets the class from which ServiceType classes inherit, see [SoapClientInterface](https://github.com/WsdlToPhp/PackageBase#soapclientinterface)
- _**Optional**_ various other options:
    - **\-\-gentutorial** _(default: ```true```)_: enables/disables the tutorial file generation
    - **\-\-validation** _(default: ```true```)_: enables/disables the generation of validation rules in every setter
    - **\-\-genericconstants** _(default: ```false```)_: enables/disables the naming of the constants (_enumerations_) with the constant value or as a generic name:
        - **true**: ```const VALUE_DEFAULT = 'Default'```
        - **false**: ```const ENUM_VALUE_0 = 'Default'```
    - **\-\-addcomments**: allow to add PHP comments to classes' PHP DocBlock _(mulitple values allowed)_
    - **\-\-composer-settings**: allow to add settings to the generated composer.json file _(mulitple values allowed)_
- _**Optional**_ configuration file to use. It loads it first, then take into account the option you pass in the command line. By default, it uses:
    - **\-\-config**: the path to any configuration file you want anywhere you want
    - the **wsdltophp.yml.dist** (provided with the source code) file located under the root folder OTHERWISE
    - the **wsdltophp.yml** file (your own file) located under the root folder OTHERWISE
    - the default configuration file located at **[src/resources/config/generator_options.yml](src/resources/config/generator_options.yml)**