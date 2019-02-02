## Connecting to an Endpoint (connect.c)

This is the last of the programs to run which demonstrates using mbedtls to connect to an endpoint using mutual authentication.

### Prequisites

* Device has been successfully provisioned in [[Provision]].

### Linux/Windows Platforms

If built on an OS with cmake an executable will have been created and simply needs to be run with the endpoint name or IP address and the port to connect on:

```
> connect server.domain 8883
```

### Embedded Platforms

On any embedded platform the function atca_connect() will need to be called from the host application with the host name or ip and port (as a string value)

## Expected Output

```
> connect server.example-domain.com 8883

  . Seeding the random number generator... ok
  . Setting up the SSL/TLS structure... ok
  . Set up the client credentials. ok
  . Connecting to tcp/server.example-domain.com/8883... ok
  . Performing the SSL/TLS handshake... ok

TLS Session Established and a Socket is ready for an Application
```