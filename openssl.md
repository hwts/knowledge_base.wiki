### Encrypt Files

```bash
# tar -czf - * | openssl enc -e -aes256 -out secured.tar.gz
```
Explanation of the above command:

enc – openssl command to encode with ciphers

-e – a enc command option to encrypt the input file, which in this case is the output of the tar command

-aes256 – the encryption cipher

-out – enc option used to specify the name of the out filename, secured.tar.gz

Decrypt Files in Linux

To decrypt a tar archive contents, use the following command.
```bash
# openssl enc -d -aes256 -in secured.tar.gz | tar xz -C test
```
Explanation of the above command:

-d – used to decrypt the files

-C – extract in subdirectory named test