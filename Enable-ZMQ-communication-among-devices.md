# UFW (Uncomplicated Firewall)

* Enable UFW
```
sudo ufw enable
```
* Check the status of UFW
```
sudo ufw status verbose
```
* Disable UFW
```
sudo ufw disable
```
* Allow
```
sudo ufw allow <port>/<optional: protocol>
```
* Deny
```
sudo ufw deny <port>/<optional: protocol>
```
(Reference: [UFW](https://help.ubuntu.com/community/UFW))

# How to enabled ZMQ communication using computers at BNL
* Server side:
```
zmq_bind (responder, "tcp://*:<port>");
```
* Client side:
```
zmq_connect(requester, "tcp://<host_ip>:<port>");
```
## Method 1: VPN
* VPN (Virtual Private Network) establishes a protected network connection when using public networks.
* BNL no longer support `openconnect` command, so we have to use Cisco AnyConnect GUI

## Method 2: SSH Gateways
* Secure Shell (SSH) is a network protocol that facilitates secure data exchange between networked devices. 
```
ssh <your_user_name>@ssh.bnl.gov
````
* Setup the port, so we can communicate via the BNL SSH gateways
<p align="center">
<img src="https://github.com/5G-Framework/CommFramework/blob/main/figures/BNL_SSH_gateway.png">

* Add exception port to be opened for ZMQ (using `-L`  (hostport) option of SSH)

(Reference: [https://www.bnl.gov/itd/unix/ssh/](https://www.bnl.gov/itd/unix/ssh/))