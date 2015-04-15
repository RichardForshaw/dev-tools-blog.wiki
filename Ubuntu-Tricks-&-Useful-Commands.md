# Ubuntu Tricks and Useful Commands

| What you want | Command(s) | What it does |
|---------------|---------|--------------|
| List all users | `lastlog` | Shows all users and when they last logged in |
| Enable Samba   | Edit /etc/samba/smb.conf<br>Add user with `sudo smbpasswd -a user`<br>Ensure service is started: `sudo service smbd restart` | Enables you to access files from your host OS |

