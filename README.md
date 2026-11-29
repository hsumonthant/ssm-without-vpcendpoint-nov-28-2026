### To download session manager plugin
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/ubuntu_64bit/session-manager-plugin.deb" -o "session-manager-plugin.deb"

### To install plugin
sudo dpkg -i session-manager-plugin.deb

### installation success or not 
session-manager-plugin

### To delete downoaded package
rm -f session-manager-plugin.deb

### To check AWS identity
aws sts get-caller-identity

### To check AWS region
aws configure get region

terraform output
Outputs:

instance_ids = {
  "instance01" = "i-0c0646843579e52f0"
  "instance02" = "i-079363c1731ad2090"
  "instance03" = "i-0fddea48fe46386a7"
}
session_manager_commands = {
  "instance01" = "aws ssm start-session --target i-0c0646843579e52f0"
  "instance02" = "aws ssm start-session --target i-079363c1731ad2090"
  "instance03" = "aws ssm start-session --target i-0fddea48fe46386a7"
}
session_manager_role_arn = "arn:aws:iam::077578771152:role/frontend-session-manager-role"

To Connect to your private EC2 instances with session manager
To connect to private instance 01
$ aws ssm start-session --target i-0c0646843579e52f0

Starting session with SessionId: hsumonthant-xvrvdih5jy8v8zqek67ud3x824
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:ff:d2:19:ef:ff brd ff:ff:ff:ff:ff:ff
    inet 10.0.253.226/24 metric 100 brd 10.0.253.255 scope global dynamic enX0
       valid_lft 2047sec preferred_lft 2047sec
    inet6 fe80::4ff:d2ff:fe19:efff/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-253-226
$ 

### To enter instance 02 
exit

To connect to private instance 02
$ aws ssm start-session --target i-079363c1731ad2090

Starting session with SessionId: hsumonthant-q227tivfzkhstdaz5rvr7bd5ge
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 02:ff:e8:12:12:db brd ff:ff:ff:ff:ff:ff
    inet 10.0.254.93/24 metric 100 brd 10.0.254.255 scope global dynamic enX0
       valid_lft 1926sec preferred_lft 1926sec
    inet6 fe80::ff:e8ff:fe12:12db/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname 
ip-10-0-254-93
$ 

### To enter instance 03 
exit

To connect to private instance 03
$ aws ssm start-session --target i-0fddea48fe46386a7

