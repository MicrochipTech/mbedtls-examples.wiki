## Configuration Concepts

mbedTLS accepts a configuration file in the compile time define MBEDTLS_CONFIG_FILE. This must be provided to all of the sources expecting the configuration file, otherwise mbedTLS is utilize the default config.h file found in the mbedtls/include/mbedtls folder. The provided CMakeLists.txt files in this project will properly assign the mbedtls_config.h file found in the source folder. If using an embedded project MBEDTLS_CONFIG_FILE with have to be set or otherwise the config.h file included in mbedtls will have to be modified.

### MBEDTLS_ECDH_GEN_PUBLIC_ALT

This define is used to inform mbedTLS to not include its own software implementation of the ECDH key generation function but to use an external one (in this case provided by cryptoauthlib)

### MBEDTLS_ECDH_COMPUTE_SHARED_ALT

Similarly this will make mbedTLS use the cryptoauthlib implementation for the ECDH calculation

### MBEDTLS_ECDSA_SIGN_ALT

mbedTLS will use the cryptoauthlib implementation which requires a key that was set up via atca_mbedtls_pk_init

