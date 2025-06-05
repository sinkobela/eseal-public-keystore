## eCMR eSEAL Truststore for public keys

When sealed eCMRs are exchanged between different instances, they must first be verified on the receiving end. This requires access to the public key of the seal.

Individual public keys are stored in this repository within in the truststore for testing the eCMR service.

### Setup
The `Fraunhofer-test-truststore.jks` file must be specified as a fully qualified URI for the variable `ecmr.seal.verify.truststore.url:`. This then looks like this:

`ecmr.seal.verify.truststore.url: https://git.openlogisticsfoundation.org/wg-electronictransportdocuments/ecmr/eseal-public-keystore/-/raw/main/fraunhofer-test-truststore.jks`

The JSK type must also be specified via `ecmr.seal.verify.truststore.type`.
`ecmr.seal.verify.truststore.type: JKS`
