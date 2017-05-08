#Ubuntu
#Useful commands

Find ip `dig TXT +short o-o.myaddr.l.google.com @ns1.google.com | awk -F'"' '{ print $2}'`

Port forward
```
sudo iptables -t nat -A PREROUTING -p tcp --dport 587 -j REDIRECT --to-port 25
sudo iptables -t nat -I OUTPUT -p tcp -o lo --dport 587 -j REDIRECT --to-ports 25
```

##Useful Directories

Many useful information can be found [here](http://www.tldp.org/LDP/sag/html/fs-background.html)

## clearing old files

find /tmp -type f -mtime +7 -name '*.xml' -execdir rm -- {} +