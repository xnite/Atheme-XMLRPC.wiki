## Request
### Method

```php
$Atheme->hostserv->Request(hostname);
```

### Request Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $authToken = $Atheme->nickserv->identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->hostserv->request("vhost.here")
    if(is_object($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Request Output

**Returns**: object  
**Contents**: ReplyObject

***
## Take
### Method

```php
$Atheme->hostserv->Request(hostname);
```

### Take Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $authToken = $Atheme->nickserv->identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->hostserv->take("offered.vhost.here")
    if(is_object($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Take Output

**Returns**: object  
**Contents**: ReplyObject

***
### Offer List
### Method

```php
$Atheme->hostserv->Request(hostname);
```

### Offer List Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $authToken = $Atheme->nickserv->identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->hostserv->offerlist("vhost.here")
    if(is_object($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Request Output

**Returns**: object  
**Contents**: ReplyObject
