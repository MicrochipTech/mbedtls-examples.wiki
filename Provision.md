## Provisioning (provision.c)

This is the second of the programs to run in order to provision an  ATECC device with a certificate chain required for mutual authentication

### Prequisites

In order for the provision application to properly build and write certificates into the device an example [PKI](https://en.wikipedia.org/wiki/Public_key_infrastructure) needs to be created to build the certificate chain. These steps are detailed in [[Creating an Example PKI]] and must be completed before continuing.

Requried before continuing with provisioning:
* Device was configured properly in [[Configure]]
* provision.h

### Linux/Windows Platforms

If built on an OS with cmake an executable will have been created and simply needs to be run.

```
> provision
```

### Embedded Platforms

On any embedded platform the function atca_provision() will need to be called from the host application.

## Expected Output

```
Writing Root Public Key
Writing Signer Certificate
Writing Device Certificate
Reading Signer Certificate
Comparing Signer Certificate
Reading Device Certificate
Comparing Device Certificate

Device Provisioning Successful!
```