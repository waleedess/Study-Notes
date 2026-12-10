# Basic Info
---
- PHP can be injected in the html file leading to changing its extension to `.php`

# Variables
---
- Variables do not have a type, values have: string, int, float, boolean, null, array, object, resource
- `isset(VAR)` method used to check if the variable is defined or not in an bool output 
	- `null` definied => false
	- `undefined`, `unset()` => null

##### Declaration

`$NAME = VALUE;`

##### Call

`$NAME`

- to get them with their type => 
  
# Constants
---
- Immutable cannot be changes 
- `defined(VAR)` method is used to check if a constant is defined or not in a bool output

###### Declaration

`define('NAME', VALUE)` => Without `$`

###### Call

`NAME` => Without `$`

# Arrays
---
`$NAME = [`
    `KEY1  => VALUE1,`
    `KEYn => VALUEn,`
`];`
**OR**
`$NAME = array(`
    `KEY1  => VALUE1,`
    `KEYn => VALUEn,`
`);`


- Keys can be int or string only, while value can be of any type
- The key is optional. if not specified will be indexed by incrementing form 0 as usual
	- It is possible to specify keys for some elements and leave others
	- If negative integer key was used will be incremented as usual also
- Additionally the following key casts will occur:
	- Strings containing valid decimal [int](https://www.php.net/manual/en/language.types.integer.php)s, unless the number is preceded by a `+` sign, will be cast to the int type. E.g. the key `"8"` will actually be stored under `8`. On the other hand `"08"` will not be cast, as it isn't a valid decimal integer.
	- Floats are also cast to [int](https://www.php.net/manual/en/language.types.integer.php)s, which means that the fractional part will be truncated. E.g. the key `8.7` will actually be stored under `8`.
	- Bools are cast to ints, too, i.e. the key `true` will actually be stored under `1` and the key `false` under `0`.
	- Null will be cast to the empty string, i.e. the key `null` will actually be stored under `""`.
	- Arrays and objects _can not_ be used as keys. Doing so will result in a warning: `Illegal offset type`.

# Storing Configs
---

### `require` & `include`

- Both bring another PHP file's code into the current file and run it.
	- It runs **immediately, when execution reaches that line**. The rest of the current file continues after it finishes.
	- Top-level code (such as `echo` or variable assignments) runs right away.
	- Functions and classes become available, but a function's body runs only when you **call** it.
	=> ```// helper.php
		echo "B ";
		function hi() { echo "D "; }
		
		// index.php
		echo "A ";
		require "helper.php";   // prints B
		echo "C ";
		hi();                   // prints D
- `require` stops the script with a **fatal error** if the file can't be loaded. Use it for essential files such as config, database or authentication.
- `include` shows a **warning** and continues. Use it for optional parts such as a sidebar or footer.
- `require_once` and `include_once` skip a file that has already been loaded.
- Letting user input control the path can cause **File Inclusion** vulnerabilities (LFI/RFI).

### `parse_ini_file(__DIR__ . "/XXX.ini",true);`

- Reads an INI file (plain-text `key = value` settings) and returns its contents as a PHP array.
    - You can store the array, use one value from it or pass it to a function.
- `filename` is the path to the file. Using `__DIR__` makes the path start from the current file's folder.
- `process_sections` is optional and `false` by default.
    - `true` groups settings by their `[sections]`, giving a nested array.
    - `false` ignores section names and merges the settings into one array, where a repeated key overwrites the earlier value.
- It runs when execution reaches that line.
- It treats the file as data and doesn't run it as PHP code, unlike `require` and `include`.
- `php.ini`
	- PHP's main settings file, also written in INI format.
	- PHP reads it automatically at startup, so you don't need `parse_ini_file` to apply it.
	- Its settings control how PHP behaves. For example, `variables_order` decides which superglobals are filled when a script starts, such as: `E` → `$_ENV`, `G` → `$_GET`, `P` → `$_POST`, `C` → `$_COOKIE`, `S` → `$_SERVER`
		- If a letter is missing, PHP doesn't fill that array.
	=> `; php.ini`
		`variables_order = "GPCS"`
		`display_errors = Off`
		-> Can handle `GET, POST, COOKIE, SERVER` only and not `ENV`
- On failure, it returns `false`. A missing file also causes a warning, but the script continues.
- JSON or YAML can be used as alternatives. Like INI, they are read as data and not run as PHP code

### `$_ENV`

- A PHP superglobal array holding **environment variables**, which are `key = value` settings provided to the script from outside its code.
    - Values are accessed by their key and are available everywhere in the script, including inside functions.
- Variables can be set in the OS, the web server or a `.env` file.
    - PHP doesn't load `.env` files automatically. A third-party package such as `vlucas/phpdotenv` is commonly used.
    - `.env` should be listed in `.gitignore` so secrets aren't committed.
- OS and web server variables are available when the script starts. `.env` values are available only after the package loads them.
- `$_ENV` may be empty if `variables_order` in `php.ini` doesn't include `E`. `getenv()` can still read OS variables.
- Values from the OS, web server or `.env` arrive as strings.
- Accessing a missing key causes a warning and gives `null`, but the script continues.
- A `.env` file inside the web root may be readable from a browser, so store it outside or block access.

# Dates
---

- `time()` => Gets a Unix timestamp
	- `microtime(true)` => Returns it in float with microseconds
	- `microtime()` => Returns it in string
	- `hrtimre(true)` => Extension that can bring resolution up to nanoseconds

- `date(FORMAT, time())` => Converts it intro human-readable
	- `gmdate(FORMAT, STAMP)` => Format a GMT/UTC date
	- `strftime` => Format a local time/date according to locale settings

- `sleep()` => Introduce delay => ==🔴Blind SQLi==
	- `usleep()` => In microseconds
	- `time_nanosleep(SECS, NSECS)`, `time_sleep_until(STAMP)`

- `strtotime()` => Parse about any English textual datetime description into a Unix timestamp
	- `date_parse()` => Returns **assc. array** given date/time

- `DateTime`, `DateTimeImmutable` (class) => Representation of date and time
	- `DateInterval` (class) => Stores fixed/relative time string in the format that `DateTime` and `DateTimeImmutable` construct
		- Used to get from one date/time to another. **Not always vice versa**

- **`mt_srand()` and `srand()` seeded with `time()`** make the output of `mt_rand()` and `rand()` predictable. Seeding a PRNG with the current time is a classic weakness, and the seed can be recovered by guessing the time window. Secure code uses `random_bytes()` or `random_int()` instead.
	- `mt_rand()` => returns a random integer using Mersenne Twister algorithm. **Not cryptographically secure**
		- `rand()` => is an alias for `mt_rand()`
	- `mt_srand()` => sets the seed for that algorithm. given the same seed, it always produces the same sequence of numbers
		- `srand()` => is an alias for `mt_srand()`
 
- `fileatime()` => Return the last access timestamps of the given file
	- `filemtime()` => The last timestamp the given file was being written to.
	- `filectime()` => The last timestamp file's inode was changed
	> Inode is the filesystem structure that stores a file's metadata

# Superglobals
> Basic syntax: `$_UPPERCASE`
---

#### `$_SERVER`

- **Client-controlled values:** Anything that starts with `HTTP_` comes from request headers the client sends, so the client can set it to anything. `HTTP_USER_AGENT`, `HTTP_REFERER`, and `HTTP_COOKIE` all fall into this group.
- **`HTTP_HOST` and `SERVER_NAME`:** These often come from the Host header. Apps that build absolute URLs from them, such as password reset links, can be exploited through host header injection.
- **`REMOTE_ADDR`:** This is the IP address of the TCP connection, so headers can't spoof it. It's the only trustworthy client address unless a reverse proxy is in front of the app.
- **`HTTP_X_FORWARDED_FOR` and similar headers:** Clients can forge these, so an IP allow-list, rate limit, or access check that trusts them can be bypassed. They should only be trusted when they come from a known proxy.
- **`PHP_SELF`, `SCRIPT_NAME`, and `REQUEST_URI`:** These reflect the requested path. If you echo them into HTML without escaping, they become reflected XSS vectors. `<form action="<?= $_SERVER['PHP_SELF'] ?>">` is a common example.
- **`QUERY_STRING` and `REQUEST_METHOD`:** These show how the request arrived and are useful when reviewing how input is handled, but they don't need to be trusted for any decision.
- **`DOCUMENT_ROOT`, `SCRIPT_FILENAME`, and `SERVER_SOFTWARE`:** These reveal the server's filesystem layout and software versions. That's useful information for attackers, so applications shouldn't display it to users.
- **`REQUEST_TIME` and `REQUEST_TIME_FLOAT`:** These record when the request started. They're handy for logging and timing, but like `time()`, they're predictable and shouldn't be used as secrets.
- **`HTTPS`:** This is set when the connection uses TLS. If it's missing behind a proxy, check for `HTTP_X_FORWARDED_PROTO` instead, but only trust it from known proxies.
- **Exposure through `phpinfo()`:** Calling `phpinfo()` on a live site dumps all of `$_SERVER` along with the full configuration, so it's a common information disclosure finding.


#### `$_GET`

- **Always attacker-controlled:** Anyone can edit the URL, so every value must be treated as untrusted input.
- **Values are strings or arrays:** `?id=5` gives the string `"5"`, not an integer. `?id[]=1&id[]=2` gives an array, which can break code that expects a string and cause type confusion or errors.
- **Name conversion:** PHP replaces dots and spaces in parameter names with underscores, so `?user.name=x` becomes `$_GET['user_name']`. This can cause collisions with other parameters.
- **Duplicate keys:** When a parameter appears more than once, the last value wins. This matters when a WAF or proxy inspects the first occurrence but the app uses the last.
- **SQL injection:** Concatenating `$_GET` values into queries is a classic source of SQL injection. Use prepared statements with bound parameters.
- **Reflected XSS:** Echoing values like `$_GET['name']` into HTML without escaping lets an attacker craft a link that runs script in the victim's browser. Use `htmlspecialchars()` with the right context.
- **Path traversal and file inclusion:** Passing `$_GET` values to `include`, `require`, `file_get_contents`, or `readfile` can allow `../` traversal or local/remote file inclusion. Use an allowlist of permitted files.
- **Open redirects:** Redirecting to `$_GET['next']` or `$_GET['url']` without validation lets attackers send victims to phishing sites. Compare against an allowlist of internal paths.
- **SSRF:** If a parameter supplies a URL the server fetches, attackers can point it at internal services or cloud metadata endpoints.
- **IDOR:** Parameters like `?invoice_id=1042` often map directly to database records. Without an authorization check, changing the number can expose other users' data.
- **State changes via GET:** Actions like `?action=delete&id=7` can be triggered by a simple link or image tag, which makes them vulnerable to CSRF. State-changing requests should use POST with a CSRF token.
- **Leakage:** Query strings get written to server and proxy logs, saved in browser history, and sent in the `Referer` header to third-party sites. Don't put session tokens, passwords, or reset codes in the URL.
- **Safer handling:** Use `filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT)` or cast with `(int)`, check that the value is an expected string and not an array, and reject anything outside the allowed format.
- **`$_REQUEST`:** This merges `$_GET`, `$_POST`, and `$_COOKIE`, depending on the `request_order` setting. Mixing sources this way makes it unclear where input came from, so prefer the specific superglobal.
  

#### `$_POST`

- **Always attacker-controlled:** The body can be crafted with any tool, so every value needs validation and escaping.
- **Body size and format:** Values arrive as strings, or as arrays for names like `items[]`. PHP only parses bodies with recognized content types (`application/x-www-form-urlencoded` and `multipart/form-data`). JSON bodies don't populate `$_POST`, so apps that read `php://input` directly bypass this parsing.
- **Limits:** `post_max_size` and `max_input_vars` in `php.ini` cap the request size and number of fields. Exceeding them can silently truncate the data, which can cause logic bugs in validation.
- **CSRF:** Form submissions can be forged from another site unless the app checks a CSRF token. SameSite cookie settings help but shouldn't be the only defense.
- **SQL injection, XSS, and command injection:** The same sinks that affect `$_GET` apply here, and attackers often find them in login forms, search boxes, and comment fields.
- **Mass assignment:** Passing all of `$_POST` into a database update or object constructor can let attackers set fields the form never exposed, such as `is_admin=1`. Whitelist the fields you accept.
- **Type juggling:** Comparing values with loose operators (`==`) can cause unexpected matches, for example when a password field is sent as an array and compared in a way that behaves unexpectedly. Use strict comparison (`===`) and check types first.
- **Logging and storage:** Passwords and tokens sent through `$_POST` shouldn't be written to logs or error messages.
- **Safer handling:** Use `filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL)`, check that each value is a string, and reject unexpected keys.
  
  
#### `$_SESSION` 

- It's populated only after `session_start()`.
- **How it links to the client:** The browser sends a session ID, usually in a `PHPSESSID` cookie, and PHP uses it to load that user's session data from the server.
- **The data is server-side:** Users can't edit `$_SESSION` directly, but they can try to take over the session ID, which is the same as taking over the session.
- **Session fixation:** If an attacker sets a known session ID in the victim's browser before login, the attacker can use that ID afterward. Call `session_regenerate_id(true)` on login and privilege changes.
- **Session hijacking:** Stolen IDs from XSS, network sniffing over HTTP, or leaked logs give full access to the account. Use HTTPS and set `session.cookie_secure`.
- **Cookie flags:** Set `session.cookie_httponly` so JavaScript can't read the cookie, and `session.cookie_samesite` to `Lax` or `Strict` to reduce CSRF. These are set in `php.ini` or with `session_set_cookie_params()`.
- **URL-based session IDs:** `session.use_only_cookies` should be enabled, and `session.use_trans_sid` should be off. Otherwise IDs end up in URLs, logs, and `Referer` headers.
- **Strict mode:** `session.use_strict_mode` rejects session IDs that the server didn't create, which blocks many fixation attempts.
- **CSRF:** Browsers attach the session cookie to cross-site form submissions, so state-changing requests still need a CSRF token stored in `$_SESSION`.
- **Logout:** Clear the data with `$_SESSION = []`, call `session_destroy()`, and expire the cookie. Otherwise a stolen ID may stay valid.
- **Timeouts:** `session.gc_maxlifetime` controls how long idle session data is kept. Store a login timestamp in `$_SESSION` to enforce absolute lifetimes too.
- **Storage location:** By default, session files go to `session.save_path`. On shared hosting, a world-readable path lets other sites on the same server read or write session files.
- **Trusting session values:** Authorization checks like `$_SESSION['role'] === 'admin'` are only as good as the code that sets them. If user input ever flows into `$_SESSION` unvalidated, attackers can set fields they shouldn't.
- **Serialization:** Session data is serialized to storage. Mismatched `session.serialize_handler` settings or unsafe `unserialize()` use can lead to object injection.
- **Locking:** PHP's default file-based sessions lock the file during a request, so concurrent requests from the same user run one at a time. This is a performance issue, but it can matter when testing race conditions.
- **Safer handling:** Regenerate IDs on login, enable strict mode and cookie flags, use HTTPS, expire sessions on logout and timeout, and never store secrets in `$_SESSION` that the client shouldn't see on the server.
  

#### `$_COOKIES`

- It's read-only in this sense: the server sets cookies with `setcookie()`, but the client can send anything it wants.
- **Always attacker-controlled:** Any cookie value can be edited in the browser or in Burp, so treat every value as untrusted, including ones your app set earlier.
- **Setting cookies:** `setcookie()` must be called before any output is sent, or PHP raises a "headers already sent" warning and the cookie is dropped.
- **Cookie flags:** Use `Secure` so the cookie only travels over HTTPS, `HttpOnly` so JavaScript can't read it, and `SameSite=Lax` or `Strict` to limit cross-site sending. Pass them as an array: `setcookie('name', $value, ['expires' => time()+3600, 'path' => '/', 'secure' => true, 'httponly' => true, 'samesite' => 'Strict']);`
- **Missing flags:** A cookie without `HttpOnly` can be stolen by XSS through `document.cookie`. A cookie without `Secure` can leak over plain HTTP.
- **Sensitive data in cookies:** Anything stored in a cookie is visible to the user and can be modified. Don't store roles, prices, or user IDs that the server trusts without checking.
- **Signing and encryption:** If you must store state in a cookie, sign it with an HMAC using a server-side secret, or encrypt it, and verify it on every request. Unsigned values can be forged.
- **Insecure deserialization:** Storing PHP-serialized objects in cookies and calling `unserialize()` on them can lead to object injection. Use JSON instead, or better, keep the data in `$_SESSION`.
- **Cookie injection and tossing:** Subdomains can set cookies for the parent domain, so a compromised subdomain can overwrite or plant cookies the main site trusts. Set `Domain` only when you need it.
- **Cookie tossing and shadowing:** Two cookies with the same name but different paths or domains can make the app read the attacker's version. Be careful when the app reads `$_COOKIE` by name.
- **Injection through cookie values:** Cookies reach SQL queries, HTML output, and file paths just like `$_GET`, so they need the same validation and escaping.
- **Cookie size:** Browsers limit cookies to about 4 KB each, and servers have header size limits. Oversized cookies can break requests, which can be used for denial-of-service against a specific user.
- **Name and value encoding:** PHP URL-decodes cookie values and replaces dots and spaces in names with underscores, the same as with `$_GET`.
- **Safer handling:** Set all three flags, keep sensitive state server-side in `$_SESSION`, sign any cookie you rely on, and validate values before use.

### `$_ENV`

- **What it is:** `$_ENV` is an associative array of environment variables passed to the PHP process by the operating system or web server, such as `PATH`, database credentials, or API keys set at deploy time.
- **Often empty:** It's only populated if `variables_order` in `php.ini` includes `E`. Many default configurations leave it out, so `$_ENV` may be empty even when the environment has values. Use `getenv()` to read variables regardless of that setting.
- **Not client-controlled:** Clients can't set these values through HTTP requests, so they're trustworthy in the sense that they come from the server's configuration.
- **Still sensitive:** Anything in the environment can leak if the app exposes it, for example through `phpinfo()`, a debug page, or an error message that dumps `$_ENV`. These leaks often expose database passwords and cloud keys.
- **Shared with child processes:** Environment variables are inherited by any process PHP launches with `exec()`, `shell_exec()`, or `proc_open()`. If user input reaches those calls, an attacker may be able to read or misuse the variables.
- **Environment injection:** Some variables change how programs behave. `LD_PRELOAD`, `PATH`, and `PHP_INI_SCAN_DIR` are examples. If an attacker can influence them, they may run code. Keep these out of user-controlled input.
- **Configuration leakage through `.env` files:** Many frameworks load variables from a `.env` file. If that file is in the web root or served by a misconfigured server, its secrets are exposed. Check that it's blocked from direct access.
- **Differences from `$_SERVER`:** `$_SERVER` also includes environment variables, but it adds request data, so headers and paths are mixed in with server configuration.
- **Safer handling:** Store secrets in the environment rather than in code, keep `.env` outside the web root, disable `phpinfo()` and debug output on production, and don't pass environment values into shell commands.

### `$_FILES`

- `$_FILES` is a nested associative array describing files uploaded through a form with `enctype="multipart/form-data"`. The top level is keyed by the form field name.
- **Structure:** Each entry has five keys: `name` (the original filename from the client), `type` (the MIME type the client claims), `tmp_name` (the temporary path on the server), `error` (an `UPLOAD_ERR_*` code), and `size` (bytes). For multiple files, the field name is `files[]`, and each key holds an array.
- **Always attacker-controlled:** The filename, the MIME type, and the content are all supplied by the client. None of them should be trusted.
- **`type` is not validation:** The `type` value is just the header the browser sent. Attackers can set it to `image/png` for any file. Check the real content with `finfo_file($f['tmp_name'], FILEINFO_MIME_TYPE)` or an image library.
- **Filename handling:** `name` can contain path segments or dangerous characters. Don't use it on disk as-is. Generate a random name, such as `bin2hex(random_bytes(16))`, and store the original name in a database if you need it.
- **Dangerous extensions:** Uploading `shell.php`, or a variant like `.phtml`, `.phar`, or `.php5`, into a web-accessible directory can give remote code execution. Double extensions such as `shell.php.jpg` can also be executed on misconfigured Apache or nginx setups.
- **Storage location:** Save files outside the web root when possible. If they must be served from it, disable script execution in that directory, for example with `php_flag engine off` or an nginx rule that doesn't pass `.php` to PHP.
- **Moving files:** Use `move_uploaded_file()` to move the temporary file. Check its return value, and never use `rename()` or `copy()` on `tmp_name`, because `move_uploaded_file()` verifies the file came from an upload.
- **Error codes:** `error` must be checked before anything else. `UPLOAD_ERR_OK` is `0`. Other values mean the upload failed, was partial, or exceeded `upload_max_filesize`, and `tmp_name` may be empty or unusable.
- **Size limits:** `upload_max_filesize` and `post_max_size` in `php.ini` cap uploads. A `MAX_FILE_SIZE` hidden field is only a client-side hint, so enforce the limit with `size` on the server.
- **Content tricks:** A file can be valid as an image and still contain PHP code, which is a polyglot. Re-encoding images with GD or Imagick removes most of that payload.
- **SVG and HTML:** Uploaded SVG or HTML files can run JavaScript when opened on your domain, which leads to stored XSS. Serve user uploads from a separate domain or force `Content-Disposition: attachment`.
- **Archives and resource abuse:** Zip bombs and nested archives can exhaust disk or memory. Limit extraction size and file counts, and don't extract archives into web-accessible paths without checks.
- **Path traversal:** Filenames like `../../index.php` are dangerous if the app builds paths from `name`. Always use the generated name.
- **Temporary files:** PHP deletes `tmp_name` at the end of the request, so if you don't move or process the file during the request, it's gone.
- **Safer handling:** Check `error`, enforce `size`, verify the real content type, rename to a random name, store outside the web root, use `move_uploaded_file()`, and disable execution in the upload directory.