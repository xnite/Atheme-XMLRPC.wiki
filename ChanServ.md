## Register
### Method

```php
$Atheme->chanserv->register(channel);
```

### Register Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->chanserv->register("#channel");
    if(!is_array($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Register Output

**Returns**: string  
**Contents**: Response

***
## akickAdd
### Method

```php
$Atheme->chanserv->akickAdd(channel, mask, duration, reason);
```

### akickAdd Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->chanserv->akickAdd("#spamchan", "lamenick!lameuser@lame.host.mask", "7d", "User is lame");
    // $reply = $Atheme->chanserv->akickAdd("#spamchan", "lameaccount", "7d", "Lame account is lame");
    if(!is_array($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### akickAdd Output

**Returns**: string  
**Contents**: Response

***
## akickDel
### Method

```php
$Atheme->chanserv->akickDel(channel, usermask);
```

### akickDel Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->chanserv->request("#goodchan", "some!mistunderstood@host.mask");
    // $reply = $Atheme->chanserv->akickDel("#goodchan", "misunderstood_account");
    if(!is_array($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### akickDel Output

**Returns**: string  
**Contents**: Response

***
## Info
### Method

```php
$Atheme->chanserv->info(channel);
```

### Info Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->chanserv->info("#somechan");
    if(!is_array($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### Info Output

**Returns**: object  
**Contents**: Response

***
## akickList
### Method

```php
$Atheme->chanserv->akickList(channel);
```

### akickList Example

```php
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    $authToken = $Atheme->nickserv->Identify("NICKNAME", "PASSWORD");
    $reply = $Atheme->chanserv->akickList("#somechannel")
    if(!is_array($reply))
    {
        // do stuff
    }
    $Atheme->nickserv->Logout();
?>
```

### akickList Output

**Returns**: object  
**Contents**: Response