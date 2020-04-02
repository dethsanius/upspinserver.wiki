I actually give up. Feeling like a boomer I create this wiki page to track the issues i know of. Haven't used github in a long time and now i actually can't find it.

## TLS handshake error from
It seems like there is an error when the upspinserver is trying to get certs from letsencryps. Assuming this has to do with the minimal docker image or it might be an issue with kubernetes giving all pods new hostnames.
### Errors
* > acme/autocert: missing server name
* > tls: first record does not look like a TLS handshake
* > urn:ietf:params:acme:error:rejectedIdentifier: Error creating new order :: Cannot issue for
"< ip address >": The ACME server can not issue a certificate for an IP address
### Sidenote
Also worth noting that upspinserver downloads all the certs you have at letsencrypt

## Timeout event
When transfering large files upspin kills the process and the following error is left in the server log.
> dir/server.Watch: timeout sending event

## Postnote
There was something more, but i can't remember atm. Didn't find the issue tab in time and should have written it down elsewere.