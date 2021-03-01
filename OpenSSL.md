You might not want to use your distribution's secure by default OpenSSL library.

Consider doing something like this:

`./config --prefix=/home/ubuntu/unsafe_openssl --openssldir=/home/ubuntu/unsafe_openssl shared zlib enable-weak-ssl-ciphers enable-ssl3 enable-ssl3-method enable-ssl2`
`make depend`
`make`
`make -i install`

`PATH=/home/ubuntu/unsafe_openssl/bin:$PATH LD_LIBRARY_PATH=/home/ubuntu/unsafe_openssl/lib`