
# Tutorials
Content of the refered files can be seen in [References](##References) section.

## Configurations
### Basic Usage
Add `appsettings.json` as configuration source.

`app.config.ts`:
```ts
providers: [
    ...
    provideConfiguration(builder => builder.registerJson('appsettings.json'))
    ...
]
```

### Multiple Environments (Static)
Add `appsettings.json` as mandatory configuration and add `appsettings.development.json` as optional configuration source.

`app.config.ts`:
```ts
providers: [
    ...
    provideConfiguration(builder => { 
        builder.registerJson('appsettings.json');
        builder.registerJson('appsettings.development.json', true);
    })
    ...
]
```


### Multiple Environments (Dynamic)
Add `appsettings.json` as mandatory configuration and add `appsettings.development.json` as optional configuration source. The environment is defined in the `environment.ts`.

`app.config.ts`:
```ts
providers: [
    ...
    provideConfiguration(builder => defaultConfiguation(builder, environment.environment))
    ...
]
```

### Usage
Get configuration value.
```ts
...
private readonly baseAddress: string;
private readonly path: string;

constructor(private readonly configuration: Configuration) {
    this.baseAddress = configuration.get('Backend.BaseAddress');
    this.path = configuration.get('Backend.Path');
}
```

## Options
### Basic Registration
Register `BackendOptions` options and fill the values from configuration.

`app.config.ts`:
```ts
{
    providers: [
        ...
        provideConfiguration(builder => defaultConfiguation(builder, environment.environment)),
        provideOptions<BackendOptions>(builder => builder.configure((options, configuration) => {
            options.baseAddress = configuration.get('Backend.BaseAddress');
            options.path = configuration.get('Backend.Path');
        }))
    ]
}
```


### Bind to Configuration Section
Bind `BackendOptions` options to `Backend` configuration section.

`app.config.ts`:
```ts
{
    providers: [
        ...
        provideConfiguration(builder => defaultConfiguation(builder, environment.environment)),
        provideOptions<BackendOptions>(builder => builder.bind('Backend'))
    ]
}
```

### Validate
Validate the configuration.
`app.config.ts`:
```ts
{
    providers: [
        ...
        provideConfiguration(builder => defaultConfiguation(builder, environment.environment)),
        provideOptions<BackendOptions>(builder => builder.bind('Backend').Validate(options => {
            if (!options.baseAddress) return ValidationResult.invalid('Base Address is mandatory!')

            return ValidationResult.valid();
        }))
    ]
}
```

### Use Validation Decorators
`app.config.ts`:
```ts
{
    providers: [
        ...
        provideConfiguration(builder => defaultConfiguation(builder, environment.environment)),
        provideOptions<BackendOptions>(builder => builder.bind('Backend').validateDecorators())
    ]
}
```

### Usage
Use an earlier registered options.

```ts
...
constructor(private readonly options: BackendOptions, private readonly http: HttpClient) { }

get() {
    this.http.get<void>(`${options.BaseAddress}${options.path}/get`)
        .subscribe();
}
...
```

## References
`environment.ts`:
```ts
const environment = {
    environment: ''
}
```

`environment.development.ts`:
```ts
const environment = {
    environment: 'development'
}
```

`appsettings.json`:
```json
{
    "Backend": {
        "BaseAddress": "https://backend.server/",
        "Path": "api/"
    }
}
```

`appsettings.development.json`:
```json
{
    "Backend": {
        "BaseAddress": "http://localhost:5000/'
    }
}
```

`BackendOptions`:
```ts
export class BackendOptions {
    @required()
    @baseAddress()
    baseAddress: string;
    @required()
    path: string;
}
```
