SSH, known as Secure Shell Protocol, is the network protocol used to remotely use a machine from another machine. The key portion to SSH is that it is encrypted; meaning that the connection is secure, which is why it isn't a **shell protocol,** its a **secure** shell protocol. 

In order to "SSH" into another machine in windows you can do the following:

1. Open Command Prompt
2. Type in ssh 'hostname'
3. Type in the password for a user on that device
4. You're all good!

Notes:
* The device you're sshing into is required to be within your network.
* This is very dangerous if you allow someone to do this to your device without trust and permission, because they can install bad things, or configure settings to make your device's experience worse. 