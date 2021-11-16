Bill's Notes:

Additional Installs in Docker:
* apt-get install vim
* apt-get install emacs
* astroconda?

Create Accounts:
* useradd -m -s /usr/bin/tcsh <username>
* For admin accounts: usermod -aG root <username>
* touch .Xauthority
* possibly update $PATH in .tcshrc


Forwarding X11 to Docker:
* After logging into Box: xauth list $DISPLAY
* Copy DISPLAY information
* After logging into Docker: xauth add [DISPLAY info, e.g., ip-10-39-83-66/unix:10  MIT-MAGIC-COOKIE-1  fb0d8b90f33be6c4da039bf5fa44d4d4]
