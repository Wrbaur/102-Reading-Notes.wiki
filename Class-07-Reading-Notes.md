### Readings: Network Connectivity
Reading
[SSH Protocol](https://www.ssh.com/ssh/protocol/)

## Why this Matters?
- Modern IT requires the ability to remote into computers. This will allow us as cyber professionals to work on networks across the country and even the globe. It provides added security and strong encryption. 

## What is the Secure Shell (SSH) Protocol?
- SSH - Secure Shell. It is a method to remotely and securely log into one computer from another computer.

## What are the typical uses of the SSH protocol?
- Secure access for users and automated processes, Interactive and automated file transfers, issuing remote commands, manage network infrastructure and other mission-critical system components. [source](https://www.ssh.com/academy/ssh/protocol)

## How does the SSH protocol work?
- There are a few steps in the process. 
  1. The client side starts the connection by using a cryptography key to verify its identity to the server.
  2. The server then uses symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data.
  3. Once the connection and security have been set up the user logs into the host operating system. 
![image](https://github.com/Wrbaur/102-Reading-Notes/assets/146786765/2311c2e2-e86f-4183-8765-c6b28cdaeb1f)[Image source](https://www.ssh.com/academy/ssh/protocol)

## How is the data kept safe when transmitted between the SSH client and server?
- The data being transferred by defined parameters established during the setup of the connection. This is agreed upon by the server and client during this step. After this the data is encrypted upon being sent and the client has the code to decrypt it on their end. Another form of this would be iMessege on iPhone.

## What is SFTP?
- Secure File Transfer Protocol 

## [What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

## What is Windows Remote Desktop Connection?
- RDP, Remote Desktop Protocol

## What is RDP?
- This is a proprietary protocol that rivals RDP but specifically for Windows machines. It allows users to remote into a machine over a network or internet connection, giving the shared user control over peripherals to the remote machine.

## What is the RDP port number?
- 3389