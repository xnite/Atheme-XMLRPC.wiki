# Authentication
## Login example
```PHP
<?php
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
## Logout Example
```PHP
<?php
    require_once("Atheme-XMLRPC.php");
    $Atheme = new Atheme("127.0.0.1");
    if(isset($_SESSION['authToken']))
    {
        $Atheme->authToken = $_SESSION['authToken'];
        $Atheme->nsLogout();
    } else {
        //Handle bad logout
    }
?>
```