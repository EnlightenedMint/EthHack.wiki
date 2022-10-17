### Grabing password hashes:
`tail -n 3 /etc/passwd`
`tail -n 3 /etc/shadow`
### /etc/shadow file format:
```
bill:$6$.n.:17736:0:99999:7:::
[--] [----] [---] - [---] ----
|      |      |   |   |   |||+-----------> 9. Unused
|      |      |   |   |   ||+------------> 8. Expiration date
|      |      |   |   |   |+-------------> 7. Inactivity period
|      |      |   |   |   +--------------> 6. Warning period
|      |      |   |   +------------------> 5. Maximum password age
|      |      |   +----------------------> 4. Minimum password age
|      |      +--------------------------> 3. Last password change
|      +---------------------------------> 2. Encrypted Password
+----------------------------------------> 1. Username
```
```
Username. The user account that exist on the system.

Encrypted Password. The password is using the $type$salt$hashed format. $type is the method cryptographic hash algorithm and can have the following values:

$1$ – MD5
$2a$ – Blowfish
$2y$ – Eksblowfish
$5$ – SHA-256
$6$ – SHA-512
If the password field contains an asterisk (*) or exclamation point (!), the user will not be able to login to the system using password authentication. Other login methods like key-based authentication or switching to the user are still allowed.

In older Linux systems, the user’s encrypted password was stored in the /etc/passwd file.

Last password change. This is the date when the password was last changed. The number of days is counted since January 1, 1970 (epoch date).

Minimum password age. The number of days that must pass before the user password can be changed. Typically it is set to zero, which means that there is no minimum password age.

Maximum password age. The number of days after the user password must be changed. By default, this number is set to 99999.

Warning period. The number of days before the password expires during which the user is warned that the password must be changed.

Inactivity period. The number of days after the user password expires before the user account is disabled. Typically this field is empty.

Expiration date. The date when the account was disabled. It is represented as an epoch date.

Unused. This field is ignored. It is reserved for future use.

The /etc/shadow file should not be edited by hand unless you know what you are doing. Always use a command that is designed for the purpose. For example, to change a user password, use the passwd command, and to change the password aging information, use the chage command.
```
Source: https://linuxize.com/post/etc-shadow-file/

### Use of unshadow
Unshadow combines /etc/shadow & /etc/passwd so that John can use them. 
`unshadow password-file shadow-file`

### Cracking with John
The three main methods used by John the Ripper to break passwords are incremental, wordlist, and single crack. If you need to crack a complete password file, the single crack mode is the fastest and best option. The hash is compared to a list of potential password matches in wordlist mode. The most powerful mode, incremental, might not conclude. This is the standard brute force method, which attempts every character combination until it produces an outcome.

`john passwordfile` - single crack

`john passwordfile –wordlist=”wordlist.txt”` - wordlist

`john --incremental passwordfile` = incremental

`john –show passwordfile` - viewoutput
### Cracking with hashcat
`hashcat [options]... hash|hashfile|hccapxfile [dictionary|mask|directory]...` | `hashcat -m 1800 -a 0 -o cracked.txt unshadow.txt /usr/share/wordlists/rockyou.txt `

### Reflection:
The hardest part of the lab is the long wait times for the programs to run through any large wordlists. I plan on using other systems to handle the cracking in the future. As for password managers, I like them and use them myself. I find it nice that I can use a many long, complex passwords that I don't have the burden of remembering. Instead, I only have the burden of remembering one complex password.