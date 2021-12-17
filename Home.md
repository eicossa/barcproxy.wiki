Welcome to the barcproxy wiki!
So, you want to run your Linux machine behind a corporate proxy ?
Here's what you need to know. 

# Characterize your proxy  
## find it's IP address(es)  
Either call your network administrator or   

    dig proxy.org +short


## auth used ?

### ntlm

### basic vs digest auth

HTTP/1.0 supports two authentication schemes - Digest and Auth.  
You can see the HTTP communication headers sent back and forth  
between your client machine and the proxy server by [starting up  
Wireshark](https://stackoverflow.com/a/45239317) to find out.

The Basic authentication scheme seems to work faster, but is always
supposed
