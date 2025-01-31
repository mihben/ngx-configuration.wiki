
# Tutorials
## Basic Usage
Add [`appsettings.json`](https://github.com/mihben/ngx-configuration/blob/develop/src/projects/ngx-configuration-sample/public/appsettings.json) as mandatory configuration and add [`appsettings.development.json`](https://github.com/mihben/ngx-configuration/blob/develop/src/projects/ngx-configuration-sample/public/appsettings.development.json) as optional configuration source.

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

## Bind to Configuration Section
Bind [`BackendOptions`](https://github.com/mihben/ngx-configuration/blob/develop/src/projects/ngx-configuration-sample/src/app/sample-options.ts) options to [`Backend`](https://github.com/mihben/ngx-configuration/blob/develop/src/projects/ngx-configuration-sample/public/appsettings.json) configuration section.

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

## Usage
Use a registered options.

```ts
...
constructor(private readonly options: BackendOptions, private readonly http: HttpClient) { }

get() {
    this.http.get<void>(`${options.BaseAddress}${options.path}/get`)
        .subscribe();
}
...
```