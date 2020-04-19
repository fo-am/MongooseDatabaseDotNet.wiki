How to set up terminal access to a remote raspberry pi so we can set it up/tweak it

Raspberry pi (on field site in rural Uganda)
--------------------------------------------

  * The pi user has modified password from the default, but auto login is enabled
  * There is an ssh key pair for this user with no passphrase so ssh can be auto/scripted
  * We create and checks a tunnel periodically (at startup?) via: 

    $ ssh -N -R 2222:localhost:22 user:server.com

On the server
-------------

  * There is a special user with the pi's public key in authorized_keys
  * Login for this user is disabled via setting the shell in `/etc/passwd` to `/bin/false`
  * We can login to it from the server (when connected) via:

    $ ssh -l pi -p 2222 localhost

The potential risk is that someone can steal the Raspberry Pi or sdcard, get the private key and uses it to gain access to our server.

  * They could only gain access via mongoose user, no login possible
  * We would have notice from the field site of theft/loss so could easily revoke the authorized_key
  * We can update the private keys periodically as we update the system
