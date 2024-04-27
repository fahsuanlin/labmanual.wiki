This is a page about file transferring **outside SRI** to our servers at the interim of migrating to new robin. Tested on March 21 2024.


## 1. Establish an SSH tunnel

Establish an SSH tunnel from your local computer to lin1 or lin2 server at SRI at a command window:

- lin1
```
$ ssh -L 2222:142.76.29.235:22 fhlin@142.76.1.189
```
- lin2
```
$ ssh -L 2222:142.76.25.154:22 fhlin@142.76.1.189
```
Here port 2222 at your local computer is used to built a tunnel of SSH traffic to port 22 of a remote machine (142.76.25.154 is the IP of lin2). Port 22 is used for SSH and SCP. This tunneling is built through "old robin" (IP: 142.76.1.189). 

While we are using the old robin to login, you should use your password for new robin because the new robin is the authentication computer.

**NOTE:** Keep this window alive!

IP for lin1: 142.76.29.235

IP for lin2: 142.76.25.154


## 2. Copy files through the SSH tunnel

Use scp to copy files.
```
$ scp -P 2222 fhlin@localhost:/space_lin2/fhlin/seeg_ccep/test.txt .

```
the "-P 2222 fhlin@localhost" is considered as the remote address here, because it is the established tunnel in step 1.

