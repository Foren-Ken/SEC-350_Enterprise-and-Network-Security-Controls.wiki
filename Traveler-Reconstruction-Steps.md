### Creation of User + Host Name Setup:
The following command was used to create the new user account:  
`New-LocalUser -Name "KenUser" -Password (Read-Host -AsSecureString "password")`  
<img width="722" height="132" alt="image" src="https://github.com/user-attachments/assets/51af3965-1caa-4802-99ee-410c51de69c3" />  
The following Adds KenUser to the admin group:  
`Add-LocalGroupMember -Group "Administrators" -Member "KenUser"  
The following changes the name and restarts the device:  
`Rename-Computer -NewName "traveler-ken" -Restart`
<img width="609" height="54" alt="image" src="https://github.com/user-attachments/assets/3ef9c616-dee2-45dc-a547-514ef30a3f5c" />
