PHPPre task supports few attributes. Each attribute has default value. All default values are located in table below.

Parameter     |Required | Type   | Value                      | Default value
:-------------|:-------:| :-----:| -------------------------- |-------------:
lineSeparator | No      | String |  `CR` `LF` `CRLF`          |`LF`
outputMode    | No      | String | `REMOVE` `CLEAR` `COMMENT` |`REMOVE`

## lineSeparator
Enforces specified line separator in the output files.

* **CR** - MACOS
* **LF** - Linux/Unix
* **CRLF** - Windows

## outputMode

### Remove
When outputMode attribute is set to _remove_, PHPPre will remove every line with preprocessor directive. It will also do the same with line within conditional directive's branch, which condition was false. Line numbers don't correspond to source code lines before preprocessing.

**Examples**

Before preprocessing:
```php
<?php
#IF project.mode == DEV	
	require_once "core/debug.php";
#ELSE
	require_once "core/release.php";
#ENDIF
	initCore();
```
After preprocessing lines have been removed from source:

```php
<?php
	require_once "core/debug.php";
	initCore();
```

> **Note:** This method is recommended for production source code.


### Clear

When outputMode attribute is set to _clear_, PHPPre will clear every line with preprocessor directive. It will also do the same with line within conditional directive's branch, which condition was false. Line numbers correspond to source code lines before preprocessing.

**Examples**

Before preprocessing:
```php
<?php
#IF project.mode == DEV	
	require_once "core/debug.php";
#ELSE
	require_once "core/release.php";
#ENDIF
	initCore();
```

After preprocessing lines have been cleared from source code:
```php
<?php

	require_once "core/debug.php";



	initCore();
```
> **Note:** This method is recommended for testing and development.

### Comment

When outputMode attribute is set to _comment_, PHPPre will comment every line with preprocessor directive. It will also do the same with line within conditional directive's branch, which condition was false. Line numbers correspond to source code lines before preprocessing. In addition preprocessor directives are visible.

**Examples**

Before preprocessing:
```php
<?php
#IF project.mode == DEV	
	require_once "core/debug.php";
#ELSE
	require_once "core/release.php";
#ENDIF
	initCore();
```

After preprocessing:
```php
<?php
// #IF project.mode == DEV	
	require_once "core/debug.php";
// #ELSE
//	require_once "core/relase.php";
//#ENDIF
	initCore();
```
> **Note:** This method is recommended for testing, development and debugging.