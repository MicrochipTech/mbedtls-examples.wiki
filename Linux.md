
1. Clone the mbedtls-examples repository and it's submodules (i.e. using the --recursive option)

```
$ git clone --recursive https://github.com/MicrochipTech/mbedtls-examples.git 
```

2. Configure the project for your platform.

```
$ cd mbedtls-examples
mbedtls-examples $ mkdir build
mbedtls-examples $ cd build
mbedtls-example/build $ cmake ../
```

3. Build and run configure program

```
mbedtls-examples/build $ cmake --build . --target configure
``` 

```
mbedtls-examples/build $ ./configure
```

4. Use the public key to create the device certificate. See [[Creating an Example PKI]].

5. Build and run the provison program

```
mbedtls-examples/build $ cmake --build . --target provision
``` 

```
mbedtls-examples/build $ ./provision
```

6. Build and run the connect program

```
mbedtls-examples/build $ cmake --build . --target connect
``` 

```
mbedtls-examples/build $ ./connect <your-endpoint.com> <port>
```