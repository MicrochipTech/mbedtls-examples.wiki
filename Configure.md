## Configuration (configure.c)

This is the first of the programs to run in order to configure a new ATECC device.

### Linux/Windows Platforms

If built on an OS with cmake an executable will have been created and simply needs to be run.

```
> configure
```

### Embedded Platforms

On any embedded platform the function atca_configure() will need to be called from the host application with the target i2c address. 

## Expected Output

```

```