##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# Imponeer\Contracts\ExtensionInfo\Elements\CronJobInterface

Defines a cron job





## Methods

| Name | Description |
|------|-------------|
|[getAction](#cronjobinterfacegetaction)|Gets action to be executed for this cron|
|[getExpression](#cronjobinterfacegetexpression)|Gets cron expression when it will need to run another time|
|[getName](#cronjobinterfacegetname)|Gets name|
|[isEnabled](#cronjobinterfaceisenabled)|Is this cron job by default enabled?|




### CronJobInterface::getAction

**Description**

```php
public getAction (void)
```

Gets action to be executed for this cron



**Parameters**

`This function has no parameters.`

**Return Values**

`callable`




<hr />


### CronJobInterface::getExpression

**Description**

```php
public getExpression (void)
```

Gets cron expression when it will need to run another time



**Parameters**

`This function has no parameters.`

**Return Values**

`\CronExpression`




<hr />


### CronJobInterface::getName

**Description**

```php
public getName (void)
```

Gets name



**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### CronJobInterface::isEnabled

**Description**

```php
public isEnabled (void)
```

Is this cron job by default enabled?



**Parameters**

`This function has no parameters.`

**Return Values**

`bool`




<hr />

