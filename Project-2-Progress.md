# Project 2 notes

## Pseudocode for mail.sh

* All references to syntax refer to syntax of original code. 
* Code is pseudocode, not intended to be syntactically correct. 

### Make sure is root before doing anything. 

`if(user != root):`
 `exit 1`
<br/><br/>

### Check to see if -f flag is provided and its argument is not null.

`if (arg[1] == "-f"):`
 `exit 1`
`else if (arg[2] == null):`
 `exit 1`
`fi`
<br/><br/>
* Get argument for -f. 
`for each (tag in "f:"):`
 `case tag: `
    `f) filename=getargument(tag)`

Source used: lab 6.2, iteration


<br/><br/>
### Check to see if argument for -f is a file that exists. 

`if (doesnotexist(filename)){`
 `exit 0`
`}`

<br/><br/>

### Syntax for while loop taken from lab 6.2, iteration
While loop, for each email entry in file. 

`for each (email in file):`

<br/><br/>
 ### Generate a random password 16 characters. 

 `randPassword = createRandomPassword -base64 -12`

 Source used: https://www.howtogeek.com/howto/30184/10-ways-to-generate-a-random-password-from-the-command-line/

<br/><br/>
 ### Get username by selecting 1st field before @ character. 

 `username = cut -d "@" -f 1 email`

<br/><br/>
 ### Send email containing password. 

 `echo "body" | mail "subject" email`

 Source used for mailutils: https://linuxhint.com/bash_script_send_email/
 Source used: https://stackoverflow.com/questions/5155923/sending-a-mail-from-a-linux-shell-script

<br/><br/>
 ### Get hash of password in order to create new account. 

` pass = hash randPassword`

<br/><br/>
 ### If username does not exist, create a new user with generated password and use hash to set password. 

 `__if (user does not exist):__`
  `__adduser -p pass username__`

 Source used: https://www.cyberciti.biz/tips/howto-write-shell-script-to-add-user.html

<br/><br/>
 ### If username does exist, change password. 

 `if (user does exist):`
  `echo randPassword | change passwd username`

 Source used: https://www.cyberciti.biz/faq/linux-set-change-password-how-to/

<br/><br/>
 ### Force the user to change password on next login. 

 `passwd --expire username`

 Source used: https://www.tecmint.com/force-user-to-change-password-next-login-in-linux/
<br/><br/>

Done with while loop. 


## Chronology

* Code for check if root, check if arguments are valid, and get argument contents added 10/18, updated 10/21. 
* Code for generate random password written 10/20. 
* Code for while loop, mailing, new users, and password setting written 10/21, and updated 10/22. 