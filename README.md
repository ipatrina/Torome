# Torome

Torome is an editable URL shortener that supports shortening of URLs and short text messages.

<br>

![Torome preview](https://i.ibb.co/LD8pzyGF/Torome-preview.png) <!-- https://i.imgur.com/FPf7SfG.png -->


# Software features

- Supports URL and text message shortening.

- Supports modify or delete shortened URLs.

- Supports admin login.


# Operate environment

- PHP 8 and above.

- MariaDB 10 or MySQL 5 and above.


# Configurations

- When using for the first time, you need to edit "config.php" to connect the database, and create a table using the SQL commands.

- Depending on different web servers, you may want to create URL rewrite rules. Examples below.

**Apache (.htaccess)**

```
RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^([^/]+)/?$ /?LinkID=$1
```

**Nginx**

```
if (!-f $request_filename) {
	set $_loc_1 f;
}
if (!-d $request_filename) {
	set $_loc_1 $_loc_1+d;
}
if ($_loc_1 = "f+d") {
	rewrite ^/(?<_loc_2>[^/]+)/?$ /fwlink/?LinkID=$_loc_2 last;
}
rewrite / /fwlink/index.php;
```


# Upgrade

To upgrade your V3 data table to V4, you need to first migrate the V3 data table, for example:

```
CREATE TABLE fwlinkv3 (LinkID varchar(100), Type int, Secret varchar(100), Data varchar(10000), PRIMARY KEY(LinkID));
INSERT INTO fwlinkv3 SELECT * FROM fwlink;
DROP TABLE fwlink;
```

Then, you need to create V4 table and configure the V4 config.php file ready.

Finally, you can use the following PHP code to complete the upgrade:

```
<?php
include 'config.php';

function getUUID() {
    return sprintf('%04x%04x-%04x-%04x-%04x-%012x', mt_rand(0, 0xffff), mt_rand(0, 0xffff), mt_rand(0, 0xffff), mt_rand(0, 0x0fff) | 0x4000, mt_rand(0, 0x3fff) | 0x8000, time());
}

$result = mysqli_query($sql_connection, "SELECT LinkID, Type, Secret, Data FROM fwlinkv3");
while ($row = mysqli_fetch_assoc($result)) {
    $id = getUUID();
    $object = $row['LinkID'];
    $token = $row['Secret'];
    $life = 0;
    $tag = "";
    if ($row['Type'] == 1) {
        $method = "url";
        $content = $row['Data'];
    } elseif ($row['Type'] == 100) {
        $method = "text";
        $content = base64_decode($row['Data']);
        if ($content === false) {
            $content = "";
        }
    } else {
        $method = "";
        $content = "";
    }
    $stmt = mysqli_prepare($sql_connection, "INSERT INTO `$table` (id, object, token, life, tag, method, content) VALUES (?, ?, ?, ?, ?, ?, ?)");
    mysqli_stmt_bind_param($stmt, "sssssss", $id, $object, $token, $life, $tag, $method, $content);
    mysqli_stmt_execute($stmt);
    mysqli_stmt_close($stmt);
}
mysqli_free_result($result);
print "OK";
?>
```


# Changelog

**4.0.2 (2026-11-18)**

1. Enabled privacy protect opition by default.

2. Changed the privacy protect expiration time to 60 minutes.

---

**4.0.1 (2025-11-09)**

1. Added support for dots (`.`) in short URLs.

2. Fixed a typo in the localization strings.

---

**4.0.0 (2025-07-07)**

1. Added a privacy protection feature to support creating self-destructing temporary short URLs.

2. Allowed admins to configure a default redirect page and login endpoint (e.g., `http://toro.me/?login`) when admin-only mode is enabled.

3. Improved the random short URL generation algorithm.

4. Upgraded the database schema.

5. Optimized database queries.

---

**3.0.4 (2025-04-17)**

1. Fixed an issue where long URLs containing hash symbols (`#`) failed to redirect properly.

---

**3.0.3 (2024-10-07)**

1. Fixed an issue where long URLs containing percent signs (`%`) failed to redirect properly.

---

**3.0.2 (2023-12-20)**

1. Refactored code that could potentially trigger a PHP warning.

---

**3.0.1 (2023-04-21)**

1. Refactored code segments that could potentially trigger PHP warnings.

2. Added the `@` error control operator to database configuration lines to prevent credentials from being exposed on connection failure.

3. Refactored function names across the codebase to use `camelCase` based on user feedback from 1.5 years ago.

---

**3.0.0 (2021-09-25)**

1. Unified the input fields for URLs and short messages.

2. Improved the display UI for resolved URLs and short messages.

3. Redesigned the database schema from scratch.

4. Enhanced SQL injection protection.

5. Added a standalone configuration file.

6. Added an option to restrict URL creation to admins only.
