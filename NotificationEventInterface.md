##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Elements\NotificationEventInterface

Describes event that triggers notification





## Methods

| Name | Description |
|------|-------------|
|[getCategory](#notificationeventinterfacegetcategory)|Gets notification category name for what this event only applies|
|[getData](#notificationeventinterfacegetdata)|Gets extra data for this event|
|[getName](#notificationeventinterfacegetname)|Gets notifications event internal name|
|[getSelectionTitle](#notificationeventinterfacegetselectiontitle)|Gets title to be shown for user notification selection|
|[getSendDescription](#notificationeventinterfacegetsenddescription)|Gets description when notification is send|
|[getSendTitle](#notificationeventinterfacegetsendtitle)|gets title when notification send|




### NotificationEventInterface::getCategory

**Description**

```php
public getCategory (void)
```

Gets notification category name for what this event only applies



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### NotificationEventInterface::getData

**Description**

```php
public getData (void)
```

Gets extra data for this event



**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />


### NotificationEventInterface::getName

**Description**

```php
public getName (void)
```

Gets notifications event internal name



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### NotificationEventInterface::getSelectionTitle

**Description**

```php
public getSelectionTitle (void)
```

Gets title to be shown for user notification selection



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### NotificationEventInterface::getSendDescription

**Description**

```php
public getSendDescription (void)
```

Gets description when notification is send



**Parameters**

`This function has no parameters.`

**Return Values**

`string|callable`




<hr />


### NotificationEventInterface::getSendTitle

**Description**

```php
public getSendTitle (void)
```

gets title when notification send



**Parameters**

`This function has no parameters.`

**Return Values**

`string|callable`




<hr />

