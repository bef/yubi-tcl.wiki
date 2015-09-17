This project implements a validation server for [Yubikey](http://www.yubico.com/developers-intro) One-Time-Passwords. It is written in Tcl as CGI in order to be used with any CGI capable webserver - such as boa or apache2. It comes with a client library, although [other client libraries](http://www.yubico.com/web-api-clients) are supported.

The server implementation is minimal and acts as a centralized validation server for small environments.

Features include:
  * mostly [Validation Protocol 2.0](http://code.google.com/p/yubikey-val-server-php/wiki/ValidationProtocolV20) compliant
  * file based user and yubikey management; does not require any DBMS
  * arbitrary keyboard layout support - Dvorak, Neo2 and QWERTY-alike layouts are supported by default, others - e.g. Russian - are supported with CFGFLAG\_SEND\_REF enabled
  * client library with example