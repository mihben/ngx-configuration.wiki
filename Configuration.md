# Providers
## provideConfiguration()
Registers dependent services and `APP_INITIALIZER` for reading and applying the registered configurations.</br>

 **Parameters**:
| Parameter | Type                                                                          | Description                                               |
| --------- | ----------------------------------------------------------------------------- | --------------------------------------------------------- |
| build     | ([ConfigurationSourceStoreService](#configurationsourcestoreservice)) => void | Lambda function. Used for register configruation sources. |

**Result**: Provider[]

## defaultConfiguration()
Makes easier to registrate JSON configuration sources according to environment. Automatically registered the `appsettings.json` and `appsettings.${environment}.json` sources.

**Parameters**:
| Parameter   | Type                                                                | Description                          |
| ----------- | ------------------------------------------------------------------- | ------------------------------------ |
| builders    | [ConfigurationSourceStoreService](#configurationsourcestoreservice) | Instance of the configuration store. |
| environment | string                                                              | Current environment.                 |

# Services
## ConfigurationSourceStoreService
Stores the registered configuration sources.

### Methods
#### register()
Registers a configuration source.

**Parameters**:
| Parameter | Type                                          | Description                                            |
| --------- | --------------------------------------------- | ------------------------------------------------------ |
| source    | [IConfigurationSource](#iconfigurationsource) | Instance of the configuration source to be registered. |

**Result**: [ConfigurationSourceStoreService](#configurationsourcestoreservice)

#### registerJson()
Registers a JSON configuration source.

**Parameters**:
| Parameter | Type    | Description                                                                       |
| --------- | ------- | --------------------------------------------------------------------------------- |
| path      | string  | Path of the JSON configuration.                                                   |
| optional  | boolean | If true, the configuration store can be skipped, otherwise not. Default is false. |

**Result**: [ConfigurationSourceStoreService](#configurationsourcestoreservice)

#### clear()
Remove all of the registered configuration sources.

## IConfigurationSource
Interface needs to be implemented by every configuration sources.

### Methdos
#### loadAsync()
Loading the configuration to a [ConfigurationStore](#configurationstore).

**Result**: Promise<[ConfigurationStore](#configurationstore) | null>;

## JsonConfigurationSourceService
Reading json configuration. Implements [IConfigurationSource](#iconfigurationsource) interface.

### Methods
#### loadAsync()
Download the configured json configuration file and build a [ConfigurationStore](#configurationstore) according to the content of the file. If the configured file was not found return with null. The later registered source is overwrite the earlier registered sources. The key is compound according to the json structure. Object leves is separated by `.`.</br>
**Example**:
```json
{
    "Backend": {
        "baseAddress": "https://backend.service/",
        "path": "api/"
    }
}
```
Generated keys:
- `Backend.baseAddress`
- `Backend.path`

**Result**: Promise<[ConfigurationStore](#configurationstore) | null>

## Configuration
Responsible for storing the different configurations from different sources and also providing the configuration values.

### Methods
#### add()
Add new configuration store.

**Parameters**:
| Parameter | Type                                      | Description                      |
| --------- | ----------------------------------------- | -------------------------------- |
| store     | [ConfigurationStore](#configurationstore) | Configuration store to be added. |

#### get()
Gets a configuration value from configuration source. The value is provided from the first configuration where it is find. If not find in any registered configuration the result will be `undefined`.

**Parameters**:
| Parameter | Type   | Description               |
| --------- | ------ | ------------------------- |
| key       | string | Key of the configuration. |

**Result**: string | undefined

# Types
## ConfigurationStore
Key-value pair. Stores the readed configuration from different configuration sources. Each configuration store has configuration store.