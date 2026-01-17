## Initial Setup of Road Warrior:
### ChampUser Password Change
The default password used for each VM is very similar to one another, due to this and since this is a security class, it is beneficial to change default passwords to new login credentials. This was simply done by utilizing the `passwd` command while logged into ChampUser.  
The following depicts the changes made:  
<img alt="Image Showing Screenshot of Command" src="https://github.com/user-attachments/assets/58b030b0-910e-42b2-a0c7-f80cd87d1ffc" />

### Creation of the KenUser Account
Just to ensure I keep my account creation skills sharp. I had used the `adduser` command to create the kenuser. In addition, the command `usermod -aG sudo kenuser` was utilized to add the new user to the accounts capable of sudo.  
<img width="586" height="553" alt="image" src="https://github.com/user-attachments/assets/03f045d3-6855-4d49-8dfc-e10e22f3e129" />

### Change of Hostname:
Using the command `hostnamectl set-hostname rw01-ken` I was successfully able to change the hostname of the device. 