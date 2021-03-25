- **[Dirb](http://dirb.sourceforge.net/) - A Web Content Scanner.It looks for existing (and/or hidden) Web Objects. It basically works by launching a dictionary based attack against a web server and analyzing the response.**
  ```
  # Example of basic usage:
  # To scan the HTTP port (80) with the default dirb wordlist the syntax is the following
  ```
  ```console
  root@UniWA-CTF:~# dirb http://<IP ADDRESS>:80
  ```
  ```
  # To scan with a custom wordlist you have to type: 
  ```
  ```console
  root@UniWA-CTF:~# dirb http://<IP ADDRESS>:80 /path/to/the/wordlist
  ```
  ```
  # More options and info can be found in the manual page. You can read it by typing:
  ```
  ```console
  root@UniWA-CTF:~# man dirb
  ```
- **[Dirbuster](https://owasp.org/projects/) - A multi threaded Java application designed to brute force directories and files names on web/application servers.**
- **[Gobuster](https://github.com/OJ/gobuster) - Directory/File, DNS and VHost busting tool written in Go.**
  ```
  # Example of basic usage:
  # To scan the HTTP port (80) with the wordlist of your choice, you type the following:
  ```
  ```console
  root@UniWA-CTF:~# gobuster -u http://<IP ADDRESS>:80 -w /path/to/the/wordlist -o /path/to/your/output/file
  ```
  ```
  # More options and info can be found in the help page. You can read it by typing:
  ```
  ```console
  root@UniWA-CTF:~# gobuster --help
