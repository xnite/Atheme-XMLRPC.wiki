# Authentication
## Login
### Method
```PHP
$Atheme->nsIdentify(nickname, password)
```
Returns a string containing the auth token. On failed request returns an array containing error code and message.
### Login example
```PHP
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $reply = $Atheme->nickserv->Identify("Nickname", "Password")
    if(!is_array($reply))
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
$Atheme->nsLogout();
```

### Logout Example
```PHP
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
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

## nsSet
### Method

```php
$Atheme->nsSet(key, value);
```

### nsSet Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $reply = $Atheme->nickserv->Set("KEY", "VALUE")
    if(!is_array($reply))
    {
        $_SESSION['authtoken'] = $reply;
    } else {
        // handle bad login
    }
?>
```

### nsSet Output

**Returns**: 'string'  
**Contents**: Response

## nsCert
### Method

```php
$Atheme->nsCertList();
```

### nsCertList Example
```PHP
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    if(isset($_SESSION['authToken']))
    {
        $Atheme->authToken = $_SESSION['authToken'];
        $Atheme->nickserv->CertList();
        $Atheme->nickserv->Logout();
        session_destroy();
    } else {
        session_destroy();
        //Handle bad logout
    }
?>
```

### nsCertList Output

**Returns**: array()  
**Contents**: fingerprints