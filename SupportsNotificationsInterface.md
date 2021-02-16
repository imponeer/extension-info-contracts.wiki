##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Features\SupportsNotificationsInterface

If extension supports/provides some notifications, this interface will help to describe such functionality





## Methods

| Name | Description |
|------|-------------|
|[getNotificationsCategories](#supportsnotificationsinterfacegetnotificationscategories)|Gets notifications categories|
|[getNotificationsEvents](#supportsnotificationsinterfacegetnotificationsevents)|Gets info about events that triggers notifications|




### SupportsNotificationsInterface::getNotificationsCategories

**Description**

```php
public getNotificationsCategories (void)
```

Gets notifications categories



**Parameters**

`This function has no parameters.`

**Return Values**

`iterable|\NotificationCategoryInterface[]`




<hr />


### SupportsNotificationsInterface::getNotificationsEvents

**Description**

```php
public getNotificationsEvents (void)
```

Gets info about events that triggers notifications



**Parameters**

`This function has no parameters.`

**Return Values**

`iterable|\NotificationEventInterface[]`




<hr />

