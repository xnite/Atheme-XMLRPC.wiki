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
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $authToken = $Atheme->nickserv->identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->memoserv->send("somenick", "You're a lamer");
    if(is_object($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Send Output

**Returns**: object  
**Contents**: ReplyObject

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
    $Atheme = new Atheme("http://127.0.0.1/xmlrpc");
    $authToken = $Atheme->nickserv->identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->memoserv->list();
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
