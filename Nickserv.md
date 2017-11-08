# Authentication
## Identify
### Method
```PHP
$Atheme->nickserv->identify(nickname, password)
```
Returns a string containing the auth token. On failed request returns an array containing error code and message.
### Login example
```PHP
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $reply = $Atheme->nickserv->identify("Nickname", "Password")
    if(is_object($reply))
    {
        $_SESSION['authtoken'] = $reply;
    } else {
        // handle bad login
    }
?>
```
## Logout
### Method
```PHP
$Atheme->nickserv->Logout();
```

### Logout Example
```PHP
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    if(isset($_SESSION['authToken']))
    {
        $Atheme->authToken = $_SESSION['authToken'];
        $Atheme->nickserv->Logout();
        session_destroy();
    } else {
        session_destroy();
        //Handle bad logout
    }
?>
```

### Logout Output

**Returns**: string  
**Contents**: Response

# Functions
## Set
### Method

```php
$Atheme->nickserv->Set(key, value);
```

### Set Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $reply = $Atheme->nickserv->set("KEY", "VALUE")
    if(is_object($reply))
    {
        $_SESSION['authtoken'] = $reply;
    } else {
        // handle bad login
    }
?>
```

### Set Output

**Returns**: string  
**Contents**: Response

## Set Meta
### Method

```php
$Atheme->nickserv->setMeta(key, value)
```

### setMeta Example
```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $reply = $Atheme->nickserv->setMeta("KEY", "VALUE")
    if(is_object($reply))
    {
        // do stuff
    }
?>
```

### setMeta Output

**Returns**: string  
**Contents**: Response

## Info
### Method

```php
$Atheme->nickserv->info(account);
```

### Info Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $reply = $Atheme->nickserv->info("ACCOUNT");
    if(is_object($reply))
    {
        // do stuff
    }
?>
```

### Info Output

**Returns**: object  
**Contents**: Response
