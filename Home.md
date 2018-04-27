# Bash
## Curl
* Continuously ping an endpoint, only returning the Http status code

```while true; do curl https://devhouseholdmanagement.exchange-solutions.tech/health -s -I | grep HTTP/1.1 | awk {'print $2'}; sleep 1; done```
