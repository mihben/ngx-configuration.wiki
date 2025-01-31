# Providers
## providerOptions<TOptions>(new () => TOptions, (IOptionsConfigurator<TOptions>) => IOptionsConfigurator<TOptions>)
Registrate the given type as options.

**Parameters**:

| Parameter | Type                                                               | Description                           |
| --------- | ------------------------------------------------------------------ | ------------------------------------- |
| TOptions  | extends object                                                     | Type of the options object.           |
| type      | TOptions                                                           | Provide a new instance of TOptions.   |
| build     | (IOptionsConfigurator<TOptions>) => IOptionsConfigurator<TOptions> | Options configurator lambda function. |

**Result**: Provider[]

# Services
## IOptionsConfigurator<TOptions>
Interface needs to be implemented by every options builder.

### Method
#### configure()
Configure the value of the TOptions instance.

**Parameters**:

| Parameter  | Type                              | Description                                        |
| ---------- | --------------------------------- | -------------------------------------------------- |
| configurer | (TOptions, Configuration) => void | Lambda function for configuring the given options. |

**Result**: IOptionsConfigurator<TOptions>

#### bind()
Bind the options to a specified configuration section.

**Parameters**:

| Parameter | Type   | Description                        |
| --------- | ------ | ---------------------------------- |
| section   | string | Name of the configuration section. |

**Result**: IOptionsConfigurator<TOptions>

### validate((TOptions) => ValidationResult)
Registers a validator for the options. If a configuration validation is failed `InvalidConfigurationError` is thrown.

**Parameters**:

| Parameter | Type                           | Description                                 |
| --------- | ------------------------------ | ------------------------------------------- |
| validator | (TOptions) => ValidationResult | Lambda function for validating the options. |

### validateDecorators()
Registers built-in validators.

**Result**: IOptionsConfigurator<TOptions>

## OptionsBuilder<TOptions>
Basic implementation of IOptionsConfigurator<TOptions> interface.

# Types
## ValidationResult
Defines the result of a options validation.

**Properties**:
| Properties | Type                | Description                                             |
| ---------- | ------------------- | ------------------------------------------------------- |
| success    | boolean             | True if the validation was successfull otherwise false. |
| message    | string \| undefined | Message of the validation result.                       |

### Methods
#### static valid()
Create a ValidationResult as valid result.

**Result**: ValidationResult

#### station invalid(string)
Create a ValidationResult as invalid result.

**Parameters**:
| Parameters | Type   | Description         |
| ---------- | ------ | ------------------- |
| message    | string | Validation message. |

# Validators
## FormatValidator
Validates if the value match for a specified regular expression or not.

### Decorators
- **format**: match for the specified regular expression.
- **baseAddress**: validate if the value is a valid base address or not. (Regular Expression: '^(ftp|http|https)://[^ "]+/$').

## RangeValidator
Validates if the value is in a range or not.

### Decorators
- **range**: Validates if the value is in a range or not.
 
## RequireValidator
Validates if a required value has value or not.

### Decorators
- **required**: validates if a required value has value or not.

## ValueOfValidator
Validates if a value is in a specified list.

### Decorators
- **valueOf**: Validates if a value is in a specified list.
- **valueOfEnum<TEnum>**: Validates if a value is the value of an enum.
