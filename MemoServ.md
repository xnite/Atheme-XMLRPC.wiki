## Send
### Method

```php
$Atheme->memoserv->send(to, message_string);
```

### Send Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->memoserv->send("somenick", "You're a lamer");
    if(!is_array($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Send Output

**Returns**: string  
**Contents**: Response

***
## List
### Method

```php
$Atheme->memoserv->list();
```

### Request Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->memoserv->list();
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

***
