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

### `$_SERVER`

- 