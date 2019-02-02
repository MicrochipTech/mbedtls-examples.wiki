# mbedTLS Integration Examples

## Getting Started

* Clone the mbedtls-examples repository and it's submodules (i.e. using the --recursive option)
* Configure the project for your platform. On Windows and Linux this will be by running cmake. For example:
```
mbedtls-examples> mkdir build
mbedtls-examples> cd build
mbedtls-examples> cmake ../
```
* On embedded platforms the sources will have to be included. Examples for embedded projects can be found in the `boards` folder.
