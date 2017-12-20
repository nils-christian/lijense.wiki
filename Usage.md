Additional to this Wiki entry, please consult also the project's [JavaDoc](https://static.javadoc.io/de.rhocas.lijense/lijense/1.0.0/de/rhocas/lijense).

# Keys

_liJense_ uses currently RSA keys with the size of 4096 bit. Neither the key algorithm nor the key size can currently be changed via the API.

## Generating New Keys

Generating a new pair of private and public keys is quite easy. You can use _KeyUtil.generateNewKeyPair()_ to do this. The currently used random generator to create the key pair is [SHA1PRNG](https://docs.oracle.com/javase/7/docs/technotes/guides/security/StandardNames.html#SecureRandom). 

    KeyPair keyPair = KeyUtil.generateNewKeyPair( );
    PrivateKey privateKey = keyPair.getPrivate( );
    PublicKey publicKey = keyPair.getPublic( );

If you want to generate the keys yourself (for instance, if you want to use an own random generator), you can do so and still use them with _liJense_, as long as the resulting keys are 4096 Bit RSA keys.

## Saving and Loading Keys

The _KeyUtil_ class provides various methods to store and retrieve keys. In order to save a private or public key to a file, you can use _KeyUtil.saveKeyToFile(Key,File)_. 

    KeyUtil.saveKeyToFile( privateKey, new File( "key.private" ) );
    KeyUtil.saveKeyToFile( publicKey, new File( "key.public" ) );

If you want to store the keys in a database, you might want to consider to use the _getEncoded()_ methods of the keys instead.

    byte[] binaryPrivateKey = privateKey.getEncoded();

In order to load keys, _liJense_ provides three methods for the private and the public key respectively. Keys can be loaded from a file, an input stream (useful if the public key is within your JAR file) or from an array containing binary data (useful if the key is loaded from a database blob).

    PrivateKey privateKey = KeyUtil.loadPrivateKeyFromFile( new File( "key.private" ) );
    PublicKey publicKey = KeyUtil.loadPublicKeyFromArray( binaryPublicKey );

Visit the [JavaDocs](https://static.javadoc.io/de.rhocas.lijense/lijense/1.0.0/de/rhocas/lijense/key/KeyUtil.html) for more detailed information on the methods.