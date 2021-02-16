##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Elements\MenuItemInterface

Defines menu item





## Methods

| Name | Description |
|------|-------------|
|[getAreaType](#menuiteminterfacegetareatype)|Gets area type|
|[getClass](#menuiteminterfacegetclass)|Returns menu classes for this item|
|[getLink](#menuiteminterfacegetlink)|Gets link for menu item|
|[getTitle](#menuiteminterfacegettitle)|Gets menu item title|
|[needsRoles](#menuiteminterfaceneedsroles)|If any, menu item will require user to have specific roles to be able to shown|




### MenuItemInterface::getAreaType

**Description**

```php
public getAreaType (void)
```

Gets area type



**Parameters**

`This function has no parameters.`

**Return Values**

`\AreaType`




<hr />


### MenuItemInterface::getClass

**Description**

```php
public getClass (void)
```

Returns menu classes for this item



**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />


### MenuItemInterface::getLink

**Description**

```php
public getLink (void)
```

Gets link for menu item



**Parameters**

`This function has no parameters.`

**Return Values**

`\InlineLinkInterface`




<hr />


### MenuItemInterface::getTitle

**Description**

```php
public getTitle (void)
```

Gets menu item title



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### MenuItemInterface::needsRoles

**Description**

```php
public needsRoles (void)
```

If any, menu item will require user to have specific roles to be able to shown



**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />

