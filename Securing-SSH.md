## How to disable ssh root login

* Go to sshd_config (sudo vi /etc/ssh/sshd_config)
* Type in PermitRootLogin no under #PermitRootLogin yes
* Press esc and :wq
* You're done! 

## Where to find root's Uid

* type in “sudo cat /etc/passwd”
> * you can add '| grep "root"' in order to filter the results by the word root.
* that's all!