# OverTheWire Natas: Level 8

**Date:** 2026-12-05 | **Target:** natas8.natas.labs.overthewire.org | **Tools:** browser, xxd, rev, base64

## 1. Objective
Find the password for natas9 by working out the secret that the page expects.

## 2. Attack / Execution Steps

Open the level and log in with the natas8 credentials:
```
xdg-open http://natas8:<password>@natas8.natas.labs.overthewire.org
```

Click **View sourcecode**. The relevant PHP is:
```php
<?
$encodedSecret = "3d3d516343746d4d6d6c315669563362";

function encodeSecret($secret) {
    return bin2hex(strrev(base64_encode($secret)));
}

if(array_key_exists("submit", $_POST)) {
    if(encodeSecret($_POST['secret']) == $encodedSecret) {
        print "Access granted. The password for natas9 is <censored>";
    } else {
        print "Wrong secret";
    }
}
?>
```

The input I submit goes through `encodeSecret()` and is compared with `$encodedSecret`. If they match, the page prints the password.

`encodeSecret()` does three things in order: base64-encode, reverse the string, then convert to hex. So to recover the original secret, I reverse those steps: hex to binary, reverse, then base64-decode.

```
$ echo 3d3d516343746d4d6d6c315669563362 | xxd -r -p | rev | base64 -d
<secret>
```

Submitting `<secret>` in the form returns the natas9 password.

## 3. Evidence
![Source code of natas8](images/natas8-source.png)
![Access granted](images/natas8-granted.png)

## 4. Detection & Fix
- **How to detect:** Nothing unusual shows in server logs, since this is normal form usage. The weakness is in the design: anyone who can read the source can reverse the encoding.
- **How to patch:** Encoding (base64, hex, reversing) is not encryption or hashing. Don't store a comparison value that can be reversed. Store a salted hash (e.g. PHP's `password_hash()` and `password_verify()`), and keep secrets out of source that clients can read.
