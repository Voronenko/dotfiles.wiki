# Automatic passwords for private keys

From the `ssh-add` manpage:

```bash
 DISPLAY and SSH_ASKPASS
         If ssh-add needs a passphrase, it will read the passphrase from
         the current terminal if it was run from a terminal.  If ssh-add
         does not have a terminal associated with it but DISPLAY and
         SSH_ASKPASS are set, it will execute the program specified by
         SSH_ASKPASS (by default ``ssh-askpass'') and open an X11 window
         to read the passphrase.  This is particularly useful when calling
         ssh-add from a .xsession or related script.  (Note that on some
         machines it may be necessary to redirect the input from /dev/null
         to make this work.)
```

So we can use this to cheat a little.

We start with no identities in the agent:

```bash
$ ssh-add -l
The agent has no identities.
```

So now we need a program that will supply the password:

naive:

```bash
$ cat ~/dotfiles/get_sshkey_pass
#!/bin/sh
echo test123
```

with pass backend
or ```bash
pass /privatekeypass/somepass 2>/dev/null
```

And then convince ssh-add to use that script:

```bash
$ SSH_ASKPASS_REQUIRE=force SSH_ASKPASS="~/dotfiles/get_sshkey_pass" ssh-add test < /dev/null
Identity added: test (slavko@rocketracoon)
```

And there it is:

```bash
$ ssh-add -l                                          
4096 SHA256:07qZby7TafI10LWAMSvGFreY75L/js94pFuNcbhfSC0 slavko@rocketracoon (RSA)
```

You could also make a trick to pass password  as a variable, 
and the askpass helper script use that variable, kind of 

```bash
$ cat /usr/local/sbin/auto-add-key
#!/bin/sh
echo $SSH_PASS
```

$ SSH_PASS=test123 SSH_ASKPASS_REQUIRE=force SSH_ASKPASS=/usr/local/sbin/auto-add-key ssh-add test < /dev/null
Identity added: test (slavko@rocketracoon)
```

In the workflow presented you would do `SSH_PASS=$passphrase` to use the newly generated passphrase.