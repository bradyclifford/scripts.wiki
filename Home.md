# Bash

## Search Text
```
tail file.log -f | grep pattern
```

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/4/html/Step_by_Step_Guide/s1-viewingtext-terminal.html

## Curl
* Continuously ping an endpoint, only returning the Http status code
```
while true; do curl http://endpoint -s -I 
  | grep HTTP/1.1 
  | awk {'print $2'}; sleep 1; done
```
