useradd [name] (add a user)

passwd [name] (add a password to a user)

groupadd [name] (add a group)

mkdir (/)[name] (make a directory)

echo "[string here]" > /[directory]/[filename].txt (make a simple file)

usermod -aG [groupName] [userName] (add a user to a group aka 'Append Group')

chmod [permission modification*] [file/directory] (changes the permissions of a file or directory)

chgrp [groupName] [file/directory] (changes the group that is able to access a file or directory)

Permissions modification has two possibilities. You can either do it like so:

chmod u+rwx,g-rwx,o+rwx /example

or

chmod 707 /example

r means read, w means write, x means execute (can they look at things within the directory (so far only applies to directories?)

drwxrwxrwx

permissions are represented as 10 characters. The first character is so far either a d (for directory) or a dash '-' (for a file). The next 3 characters can be dashes or rwx. The r, w, and x characters are 'flags' and can tell you if those people can read, write, or execute of any kind. So the next 3 characters are anything between rwx and ---. This tells you if the owner of the file/directory can read, write, or execute the file/directory. The next set of 3 characters is the same with rwx and --- except this time it pertains to the group. Usually when a user creates a file, the file is created where the owner is the user and the group is the user. This is because each created user also has its own group named after itself. So user Fred can also be in a group called Fred where the only person in the group is themselves. The owner of the file and the root can change the group of the file. The final 3 characters are also rwx/--- and they pertain to everyone else. They specifically pertain to everyone who is not in the group and not the owner. 

Each character (r,w,x) has a sort of binary number.

r : 100 (4)

w : 010 (2)

x : 001 (1)

Say a user can read, write, and execute a file. Add the 4, 2, and 1 and you'll get 7. The user has a permission level of 7. If you just wanted them to read and write, it would be 6. Read and execute would be 5. Read would be 4. Write and Execute would be 3. Write would be 2. Execute would be 1. If a user can rwx, a group can rx, and everyone else can r, the number that you would get would be 754. Each digit in that number represents the different total permissions. 7 for the user, 5 for the group, and 4 for everyone else. This allows you to shorten the permissions command.

chmod 770 example.txt

That would give the user and the group read, write, and execute permissions and nobody else would be able to even look at the file.