##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Features\SupportsMigrationsInterface

Does extension supports migrations? Then this will describe such functionality!





## Methods

| Name | Description |
|------|-------------|
|[getMigrationsPaths](#supportsmigrationsinterfacegetmigrationspaths)|Gets paths where migration paths are available|
|[getMigrationsProvider](#supportsmigrationsinterfacegetmigrationsprovider)|Gets name of provider who deals with extensions migrations (f.e. phinx, phoenix, yii-migrations...)|




### SupportsMigrationsInterface::getMigrationsPaths

**Description**

```php
public getMigrationsPaths (void)
```

Gets paths where migration paths are available



**Parameters**

`This function has no parameters.`

**Return Values**

`iterable|string[]`




<hr />


### SupportsMigrationsInterface::getMigrationsProvider

**Description**

```php
public getMigrationsProvider (void)
```

Gets name of provider who deals with extensions migrations (f.e. phinx, phoenix, yii-migrations...)



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />

