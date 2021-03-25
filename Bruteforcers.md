- **[John The Ripper](http://www.openwall.com/john/) - Swiss army knife of Password Cracking.**
- **[Zip2john](https://github.com/magnumripper/JohnTheRipper/blob/bleeding-jumbo/src/zip2john.c) - Tool allowing to extract the hash of a password protected .zip file, so that can be cracked with John The Ripper.**
  ```
  # Example of basic usage:
  # First step is to extract the hash from your password protected .zip or .rar and save it to a .txt file
  ```
  ```console
  root@UniWA-CTF:~# zip2john foo.zip > hash.txt
  ```
  ```
  # Then you can crack the hash with john utilizing a ready-made wordlist from those that come out of the 
  # box with penetration testing distros
  ```
  ```console
  root@UniWA-CTF:~# john --format=zip --wordlist /usr/share/wordlists/rockyou.txt hash.txt
  ```
