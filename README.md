
## Keepalived: Loadbalancing & High-Availability

`Keepalived` is a tool used primarily for high availability (HA) and load balancing on Linux. It helps to manage virtual IP addresses and can provide failover capabilities between multiple servers.


**To set up Keepalived for redundancy between two servers**, you will configure one server as the `MASTER` and the other as the `BACKUP`. Here’s how to configure both servers to work together:



### Environment:
- Server-1 (Master) : 192.168.10.190
- Server-2 (Backup) : 192.168.10.191
- Virtual IP (VIP)  : 192.168.10.194, 192.168.10.195


### Install Keepalived: 

_Install Keepalived on both servers:_

```
yum install keepalived -y
```


```
keepalived -v
```


## Configure Keepalived:


### Configure the `MASTER` Server:

_Open the Keepalived configuration file on the MASTER server:_

```
vim /etc/keepalived/keepalived.conf


vrrp_instance VI_1 {
    state MASTER                   # This server is the MASTER
    interface ens160               # Interface to monitor, Replace with your actual network interface
    virtual_router_id 51           # Must be the same on both MASTER and BACKUP
    priority 101                   # Higher priority means MASTER

    advert_int 1                   # Advertisement interval in seconds


    virtual_ipaddress {
        192.168.10.194              # VIP to be used by MASTER and BACKUP
        192.168.10.195              # VIP to be used by MASTER and BACKUP
    }

}

```


```
systemctl start keepalived
systemctl status keepalived
systemctl enable keepalived
```



```
journalctl -u keepalived | grep MASTER

Aug 25 12:10:23 ns1.idea.com Keepalived_vrrp[724204]: (VI_1) Entering MASTER STATE
Aug 25 12:28:16 ns1.idea.com Keepalived_vrrp[726991]: (VI_1) Entering MASTER STATE
```


### Configure the `BACKUP` Server: 

_Open the Keepalived configuration file on the BACKUP server:_

```
vim /etc/keepalived/keepalived.conf


vrrp_instance VI_1 {
    state BACKUP                   # This server is the BACKUP
    interface ens33                # Interface to monitor, Replace with your actual network interface
    virtual_router_id 51           # Must be the same on both MASTER and BACKUP
    priority 90                    # Lower priority means BACKUP

    advert_int 1                   # Advertisement interval in seconds

    virtual_ipaddress {
        192.168.10.194              # VIP to be used by MASTER and BACKUP
        192.168.10.195              # VIP to be used by MASTER and BACKUP
    }

}

```



```
systemctl start keepalived
systemctl status keepalived
systemctl enable keepalived
```


```
journalctl -u keepalived | grep BACKUP

Aug 25 12:33:24 minio1 Keepalived_vrrp[26897]: VRRP_Instance(VI_1) Entering BACKUP STATE
```


### Test Redundancy:

Stop the Keepalived service on the `MASTER` server:
```
systemctl stop keepalived
```


### Keepalived Logs:

This command shows all logs related to the Keepalived service. You can add `-f` to follow the logs in real-time:

```
journalctl -u keepalived -f
```



Depending on your logging configuration, Using `/var/log/messages` or `/var/log/syslog`:

```
tail -f /var/log/messages
```


With this setup, you have a basic redundant configuration using Keepalived on two servers. If the MASTER fails, the BACKUP will take over the VIP, ensuring that your services remain available.


