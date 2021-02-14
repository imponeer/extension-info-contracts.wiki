##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Factory\FromPathFactoryInterface

Interface for factory that supports creating extension info from path data





## Methods

| Name | Description |
|------|-------------|
|[createFromPath](#frompathfactoryinterfacecreatefrompath)|Creates from path|
|[supportsPath](#frompathfactoryinterfacesupportspath)|Checks if info factory supports such path|




### FromPathFactoryInterface::createFromPath

**Description**

```php
public createFromPath (string $path)
```

Creates from path



**Parameters**

* `(string) $path`

**Return Values**

`\ExtensionInfoInterface`




**Throws Exceptions**


`\UnsupportedExtensionException`


<hr />


### FromPathFactoryInterface::supportsPath

**Description**

```php
public supportsPath (string $path)
```

Checks if info factory supports such path



**Parameters**

* `(string) $path`
: Path to check if this info reader supports such path

**Return Values**

`bool`




<hr />

