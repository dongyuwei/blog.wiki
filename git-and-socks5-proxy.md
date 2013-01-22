1. `ssh  -NfD 9999 username@vps-server-ip-or-domain` 
1. in ubuntu bash, exec `sudo apt-get install connect-proxy`
2. config ssh client using ProxyCommand
`vim ~/.ssh/config`
```
## Outside of the firewall, use connect command with SOCKS conenction.
Host *
   ProxyCommand connect -S 127.0.0.1:9999 %h %p

## Inside of the firewall, use connect command with direct connection.
Host *.tbox.me
   ProxyCommand connect %h %p
```
### 
3. do git pull or clone or push...