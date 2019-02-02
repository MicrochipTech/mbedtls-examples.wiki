## Algorithm Support

The ECC class devices only support the SECP256r1 curve so if mbedTLS is compiled with additional curve support errors in ECDH and ECDSA operations may occur. In order to avoid errors make sure only MBEDTLS_ECP_DP_SECP256R1_ENABLED is defined in the final mbedtls configuration (either comment out all other curves in config.h or undefine them in your configuration. The later option has been done in mbedtls_config.h)

## Key Limitations

When mbedTLS is configured to utilize hardware keys for an operation it becomes impossible to utilize software keys. In other words it will not be possible to generate a software EC key and then attempt a sign operation with it. The key must exist in hardware and the function atca_mbedtls_pk_init must be used to initialize a key struction for mbedtls to use.