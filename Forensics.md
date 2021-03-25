- **[ExifTool](https://exiftool.org/) - A customizable set of Perl modules plus a full-featured CLI application for reading and writing meta information in a wide variety of files.**
  ```
  # Example of basic usage:
  ```
  ```console
  root@UniWA-CTF:~# exiftool /path/to/your/file
  ```

- **[Steghide](http://steghide.sourceforge.net/) - A steganography program that is able to hide data in various kinds of image- and audio-files.**
  ```
  # Example of basic usage:
  # This command will embed the file secret.txt in the cover file picture.jpg. 
  ```
  ```console
  root@UniWA-CTF:~# steghide embed -cf picture.jpg -ef secret.txt
  Enter passphrase:
  Re-Enter passphrase:
  embedding "secret.txt" in "picture.jpg"... done
  ```
  ```
  # After you have embedded your secret data as shown above you can send the file picture.jpg to  
  # the person who should receive the secret message. The receiver has to use steghide in the 
  # following way: 
  ```
  ```console
  root@UniWA-CTF:~# steghide extract -sf picture.jpg
  Enter passphrase:
  wrote extracted data to "secret.txt".
  ```
  ```
  # If the supplied passphrase is correct, the contents of the original file secret.txt will be extracted
  # from the stego file picture.jpg and saved in the current directory.
  # More options and info can be found in the manual page. You can read it by typing:
  ```
  ```console
  root@UniWA-CTF:~# man steghide
  ```
  
- **[Tcpflow](https://linux.die.net/man/1/tcpflow) - A CLI tool that captures data transmitted as part of TCP connections (flows), and stores the data in a way that is convenient for protocol analysis or debugging.**
  ```
  # Example of basic usage:
  ```
  ```console
  root@UniWA-CTF:~# tcpflow -r foo.pcapng
  ```
  ```
  # Stdout won't give something but if you ls the contents of your folder you will see that
  # there are some new folders and files that you can enumerate.
  ```
- **[Wireshark](https://www.wireshark.org/) - Widely-used network protocol analyzer.**
