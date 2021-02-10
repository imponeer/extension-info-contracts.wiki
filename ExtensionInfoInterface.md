##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\ExtensionInfoInterface

Provides information about extension





## Methods

| Name | Description |
|------|-------------|
|[getDescription](#extensioninfointerfacegetdescription)|Gets extension description|
|[getFiles](#extensioninfointerfacegetfiles)|Gets Filesystem to current instance of extension|
|[getLicense](#extensioninfointerfacegetlicense)|Get SPDX license name or "proprietary" for commercial|
|[getLinkedObject](#extensioninfointerfacegetlinkedobject)|Gets linked object|
|[getLinks](#extensioninfointerfacegetlinks)|Gets links to external resources|
|[getName](#extensioninfointerfacegetname)|Gets extension name|
|[getPath](#extensioninfointerfacegetpath)|Gets path where this extension is located|
|[getReleaseDate](#extensioninfointerfacegetreleasedate)|Gets release date|
|[getRequiredPackages](#extensioninfointerfacegetrequiredpackages)|Gets required packages|
|[getState](#extensioninfointerfacegetstate)|State of the extension|
|[getSuggestedPackages](#extensioninfointerfacegetsuggestedpackages)|Gets suggested packages|
|[getTeamMembers](#extensioninfointerfacegetteammembers)|Gets team members of this extension|
|[getType](#extensioninfointerfacegettype)|Gets extension type|
|[getVersion](#extensioninfointerfacegetversion)|Gets license version|
|[getWhatFor](#extensioninfointerfacegetwhatfor)|Gets name of CMS or anything other that this extension is made for|




### ExtensionInfoInterface::getDescription

**Description**

```php
public getDescription (void)
```

Gets extension description



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### ExtensionInfoInterface::getFiles

**Description**

```php
public getFiles (void)
```

Gets Filesystem to current instance of extension



**Parameters**

`This function has no parameters.`

**Return Values**

`\Filesystem|null`




<hr />


### ExtensionInfoInterface::getLicense

**Description**

```php
public getLicense (void)
```

Get SPDX license name or "proprietary" for commercial



**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />


### ExtensionInfoInterface::getLinkedObject

**Description**

```php
public getLinkedObject (void)
```

Gets linked object

Tip: when implementing this method also define return type in phpdoc

**Parameters**

`This function has no parameters.`

**Return Values**

`object|null`




<hr />


### ExtensionInfoInterface::getLinks

**Description**

```php
public getLinks (void)
```

Gets links to external resources



**Parameters**

`This function has no parameters.`

**Return Values**

`\LinkInterface[]`




<hr />


### ExtensionInfoInterface::getName

**Description**

```php
public getName (void)
```

Gets extension name



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### ExtensionInfoInterface::getPath

**Description**

```php
public getPath (void)
```

Gets path where this extension is located



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### ExtensionInfoInterface::getReleaseDate

**Description**

```php
public getReleaseDate (void)
```

Gets release date



**Parameters**

`This function has no parameters.`

**Return Values**

`\DateTime|null`




<hr />


### ExtensionInfoInterface::getRequiredPackages

**Description**

```php
public getRequiredPackages (void)
```

Gets required packages



**Parameters**

`This function has no parameters.`

**Return Values**

`iterable|\RelatedPackageInterface[]`




<hr />


### ExtensionInfoInterface::getState

**Description**

```php
public getState (void)
```

State of the extension



**Parameters**

`This function has no parameters.`

**Return Values**

`\ExtensionState`




<hr />


### ExtensionInfoInterface::getSuggestedPackages

**Description**

```php
public getSuggestedPackages (void)
```

Gets suggested packages



**Parameters**

`This function has no parameters.`

**Return Values**

`iterable|\RelatedPackageInterface[]`




<hr />


### ExtensionInfoInterface::getTeamMembers

**Description**

```php
public getTeamMembers (void)
```

Gets team members of this extension



**Parameters**

`This function has no parameters.`

**Return Values**

`\MemberInterface[]`




<hr />


### ExtensionInfoInterface::getType

**Description**

```php
public getType (void)
```

Gets extension type



**Parameters**

`This function has no parameters.`

**Return Values**

`\ExtensionType`




<hr />


### ExtensionInfoInterface::getVersion

**Description**

```php
public getVersion (void)
```

Gets license version



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### ExtensionInfoInterface::getWhatFor

**Description**

```php
public getWhatFor (void)
```

Gets name of CMS or anything other that this extension is made for



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />

