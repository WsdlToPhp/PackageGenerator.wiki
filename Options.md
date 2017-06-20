|                                                | Required |  Command line | GeneratorOptions method       | Generator method                    |
|------------------------------------------------|:--------:|:-------------:|-------------------------------|-------------------------------------|
| WSDL path or url                               |     X    |   urlorpath   | setOrigin(string $origin)     | setOptionOrigin(string $origin)     |
| Destination                                    |     X    |  destination  | setDestination(string $dest)  | setOptionDestination(string $dest)  |
| Composer name Required only if standalone=true |     X    | composer-name | setComposerName(string $name) | setOptionComposerName(string $name) |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |
|                                                |          |               |                               |                                     |

## urlorpath
- **\-\-urlorpath**: path or url to get the WSDL
- **\-\-destination**: absolute path where the classes must be generated
- **\-\-composer-name**: must be present to define the composer name in the generated package's composer.json file (**only on standalone mode**, see **standalone** option)
- **\-\-force**: must be present to generate the package, otherwise you'll get the debug informations

# Class naming
- _**Optional**_ generated class naming:
    - **\-\-prefix**: the classes name prefix, used as the main namespace
    - **\-\-suffix**: the classes name suffix, used as the main namespace if no prefix is defined
- _**Optional**_ basic Authentication credentials, if the WSDL is protected by a Basic Authentication, then specify:
    - **\-\-login**: the basic authentication login
    - **\-\-password**: the basic authentication login
- _**Optional**_ proxy configuration, if you're behind a proxy:
    - **\-\-proxy-host**: the proxy host
    - **\-\-proxy-port**: the proxy port
    - **\-\-proxy-login**: your proxy login
    - **\-\-proxy-password**: your proxy password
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