##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Factory\FromComposerPackageFactoryInterface

Interface for factory that supports creating extension info from Composer package





## Methods

| Name | Description |
|------|-------------|
|[createFromComposerPackage](#fromcomposerpackagefactoryinterfacecreatefromcomposerpackage)|Creates from composer package instance|
|[getSupportedPackageTypes](#fromcomposerpackagefactoryinterfacegetsupportedpackagetypes)|Gets supported composer package types|
|[supportsPackage](#fromcomposerpackagefactoryinterfacesupportspackage)|Checks if info factory supports such package|




### FromComposerPackageFactoryInterface::createFromComposerPackage

**Description**

```php
public createFromComposerPackage (\Package $package)
```

Creates from composer package instance



**Parameters**

* `(\Package) $package`
: Composer package instance

**Return Values**

`\ExtensionInfoInterface`




**Throws Exceptions**


`\UnsupportedExtensionException`


<hr />


### FromComposerPackageFactoryInterface::getSupportedPackageTypes

**Description**

```php
public getSupportedPackageTypes (void)
```

Gets supported composer package types



**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />


### FromComposerPackageFactoryInterface::supportsPackage

**Description**

```php
public supportsPackage (\Package $package)
```

Checks if info factory supports such package



**Parameters**

* `(\Package) $package`
: Composer package to be checked if is supported

**Return Values**

`bool`




<hr />

