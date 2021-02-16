##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Features\SupportsSQLFilesInterface

If extension uses SQL files, this interface will define them





## Methods

| Name | Description |
|------|-------------|
|[getInstallSQLFile](#supportssqlfilesinterfacegetinstallsqlfile)|If there is installation SQL file returns reference|
|[getUninstallSQLFile](#supportssqlfilesinterfacegetuninstallsqlfile)|If there is for uninstall SQL file returns reference|
|[getUpdateSQLFile](#supportssqlfilesinterfacegetupdatesqlfile)|If there is for updating SQL file returns reference|




### SupportsSQLFilesInterface::getInstallSQLFile

**Description**

```php
public getInstallSQLFile (void)
```

If there is installation SQL file returns reference



**Parameters**

`This function has no parameters.`

**Return Values**

`\FileAttributes|null`




<hr />


### SupportsSQLFilesInterface::getUninstallSQLFile

**Description**

```php
public getUninstallSQLFile (void)
```

If there is for uninstall SQL file returns reference



**Parameters**

`This function has no parameters.`

**Return Values**

`\FileAttributes|null`




<hr />


### SupportsSQLFilesInterface::getUpdateSQLFile

**Description**

```php
public getUpdateSQLFile (void)
```

If there is for updating SQL file returns reference



**Parameters**

`This function has no parameters.`

**Return Values**

`\FileAttributes|null`




<hr />

