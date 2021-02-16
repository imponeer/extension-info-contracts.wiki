##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Elements\CommentPlaceInterface

Defines a place for comment

## Implements:
Imponeer\Contracts\ExtensionInfo\Features\SupportsHooksInterface



## Methods

| Name | Description |
|------|-------------|
|[getHooks](#commentplaceinterfacegethooks)|Returns collection of supported hooks|
|[getLink](#commentplaceinterfacegetlink)|Link info when detecting a place|
|[getName](#commentplaceinterfacegetname)|Get name of place|




### CommentPlaceInterface::getHooks

**Description**

```php
public getHooks (void)
```

Returns collection of supported hooks



**Parameters**

`This function has no parameters.`

**Return Values**

`iterable|\HookInterface[]`




<hr />


### CommentPlaceInterface::getLink

**Description**

```php
public getLink (void)
```

Link info when detecting a place



**Parameters**

`This function has no parameters.`

**Return Values**

`\InlineLinkInterface`




<hr />


### CommentPlaceInterface::getName

**Description**

```php
public getName (void)
```

Get name of place



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />

