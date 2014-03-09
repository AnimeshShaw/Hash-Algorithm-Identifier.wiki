Hash-Algorithm-Identifier
=========================

A python tool to identify different Hash Function Algorithms.

### Project site

http://psychocoderhc.github.io/Hash-Algorithm-Identifier

This is my first python tool. Its a Hash Identifier which can be used to identify the login hash or cookie hash, password hash etc. This tool can detect the algorithm used to store the password in a database in hash form, of various forums like MyBB, phpBB3, Drupal, Joomla, wordpress etc.

If you don't know what a Hash Function is then I recommend you to reading about it here :- http://en.wikipedia.org/wiki/Hash_function

Anyone who have used Kali Linux or Backtrack Linix, they may know that you have a tool named hash-identifier and the link to the source of the tool is given below :

https://code.google.com/p/hash-identifier/

But the code isn't very efficient and has a huge if-else-if and method construct which is repetitive and this makes the code redundant.

Here's my version of HashIdentifier. (# of lines of code : 156)

### Screenshot

![hash-identifier](http://i.imgur.com/Ewre6ve.png?1)

The style and design of the code has been kept same as the original hash-identifier in the Google-code project link given above.

### How to Use ?
To use this simply run (The app will start):-

`python HashIdentifier.py`

To make it executable as well run :-

`chmod +x HashIdentifier.py`

and then starting it by executing (One's the executable is made you can start it by typing the following text only):- 

`./HashIdentifier.py`

If you don't understand the steps above then don't worry. In the github repository posted you will find a file named start.sh, just execute it and it will start running.

To execute the start.sh, type the following in the terminal :- 

`sh start.sh`

### About the Code

As it is evident from the code that I have used regular expressions to identify the hashes. The hashes are being identified because they have certain characteristics and when matched properly they will give give the correct results. Using regular expressions to identify the hash makes the code neat and easy to understand only if you have a proper understanding of them. 

To understand the regex expressions used in the code, [VISIT THIS SITE] (http://regex101.com/) and paste the Regex Expression in its proper place and thereby you get the explanation.

#### Specifications :- 

**Encryption formats supported** :- 144 Hashes (Listed below)

* Adler32
* Apache MD5
* Blowfish crypt
* Blowfish(Eggdrop)
* Blowfish(OpenBSD)
* CRC-16
* CRC-16-CCITT
* CRC-32
* CRC-32B
* CRC-64
* CRC-96(ZIP)
* Cisco IOS SHA256
* Cisco-IOS MD5
* DES crypt
* DES hash(Traditional)
* DES(Oracle)
* DES(Unix)
* Domain Cached Credentials 2(DCC2)
* Domain Cached Credentials(DCC)
* ELF-32
* FCS-16
* FCS-32
* FNV-164
* FNV-32
* Fletcher-32
* Fortigate (FortiOS)
* FreeBSD MD5
* GHash-32-3
* GHash-32-5
* GOST R 34.11-94
* HAVAL-128
* HAVAL-128(HMAC)
* HAVAL-160
* HAVAL-192
* HAVAL-224
* HAVAL-256
* Joaat
* Keccak-224
* Keccak-256
* Keccak-512
* LM
* Lineage II C4
* Lotus Domino
* MD2
* MD2(HMAC)
* MD4
* MD4(HMAC)
* MD5
* MD5 apache crypt
* MD5 crypt
* MD5(APR)
* MD5(Chap)
* MD5(Cisco PIX)
* MD5(HMAC(Wordpress))
* MD5(HMAC)
* MD5(IP.Board)
* MD5(Joomla)
* MD5(MyBB)
* MD5(Palshop)
* MD5(Unix)
* MD5(Wordpress)
* MD5(ZipMonster)
* MD5(osCommerce)
* MD5(phpBB3)
* MSCASH2
* MSSQL(2000)
* MSSQL(2005)
* MSSQL(2008)
* Minecraft(Authme)
* MySQL 3.x
* MySQL 4.x
* MySQL 5.x
* NSLDAP
* NT crypt
* NTLM
* Netscape LDAP SHA
* RAdmin v2.x
* RIPEMD-128
* RIPEMD-128(HMAC)
* RIPEMD-160
* RIPEMD-160(HMAC)
* RIPEMD-256
* RIPEMD-256(HMAC)
* RIPEMD-320
* RIPEMD-320(HMAC)
* SALSA-10
* SALSA-20
* SAM(LM_Hash:NT_Hash)
* SHA-1
* SHA-1 crypt
* SHA-1(Django)
* SHA-1(Hex)
* SHA-1(LDAP) Base64
* SHA-1(LDAP) Base64 + salt
* SHA-1(MaNGOS)
* SHA-1(MaNGOS2)
* SHA-1(Oracle)
* SHA-224
* SHA-224(HMAC)
* SHA-256
* SHA-256 crypt
* SHA-256(Django)
* SHA-256(HMAC)
* SHA-256(Unix)
* SHA-3(Keccak)
* SHA-384
* SHA-384(Django)
* SHA-512
* SHA-512 crypt
* SHA-512(Drupal)
* SHA-512(HMAC)
* SHA-512(Unix)
* SHA3-384
* SHA3-512
* SSHA-1
* Skein-1024
* Skein-1024(384)
* Skein-1024(512)
* Skein-256
* Skein-256(128)
* Skein-256(160)
* Skein-256(224)
* Skein-512
* Skein-512(128)
* Skein-512(160)
* Skein-512(224)
* Skein-512(256)
* Skein-512(384)
* Snefru-128
* Snefru-128(HMAC)
* Snefru-256
* Snefru-256(HMAC)
* TIGER-160
* TIGER-160(HMAC)
* TIGER-192(HMAC)
* Tiger-128
* Tiger-128(HMAC)
* Tiger-192
* VNC
* Whirlpool
* XOR-32
* substr(md5($pass),0,16)
* substr(md5($pass),16,16)

#### No. of Hashes it can Identify : 160+

This Tool will be updated soon to support several other Hashes. Suggestion and feedback are welcome.