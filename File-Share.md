### Samba-Shares

[Samba](https://www.samba.org/samba/what_is_samba.html) is a software suite that allows you to access file systems over the network. Naturally both your PC and Pi will need to be connected to the same network via Ethernet or Wifi in order to successfully transfer your files. 

- if on windows type `\\OPENDSP` into the computer folder. You can also replace OPENDSP with your OpenDSP IP address

- if on MAC OS X open finder, select "Go" menu and "Connect to Server". Type `smb://opendsp` and hit "Connect".


### SFTP

[SFTP](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol) or SSH File Transfer Protocol also called Secure File Transfer Protocol is a network protocol that allows you to securely transfer files over a network. Naturally both your PC and RetroPie system will need to be connected to the same network via Ethernet or Wifi in order to successfully transfer your files. 

There are many SFTP programs out there:

- Windows: [WinSCP](https://winscp.net/eng/download.php)
- Mac: [Cyberduck](https://cyberduck.io/?l=en)

**Connection settings:** 

- Protocol: `SFTP`
- IP address: To find the IP address of your OpenDSP...
- Username: `opendsp` (default)
- Password: `opendspd` (default)

**Where to drop the files***

Simply drop the files in the /home/opendsp/data/ folder.
