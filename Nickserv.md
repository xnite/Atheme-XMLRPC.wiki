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
    $reply = $Atheme->nsIdentify("Nickname", "Password")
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
        $Atheme->nsLogout();
        session_destroy();
    } else {
        session_destroy();
        //Handle bad logout
    }
?>
```
## nsCert
### Method

```php
$Atheme->nsCertList();
```

### CertList Example
```PHP
<?php
    session_start();
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    if(isset($_SESSION['authToken']))
    {
        $Atheme->authToken = $_SESSION['authToken'];
        $Atheme->nsCertList();
        $Atheme->nsLogout();
        session_destroy();
    } else {
        session_destroy();
        //Handle bad logout
    }
?>
```

### nsCertList Output

```
Fingerprint list for XXXX:
- XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
- XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
End of XXXX fingerprint list.
```