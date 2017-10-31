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
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->hostserv->Request("KEY", "VALUE")
    if(!is_array($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Request Output

**Returns**: string  
**Contents**: Response