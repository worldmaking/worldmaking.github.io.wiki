## If you don't have SSH authoerized keys setup, follow these instructions.

```bash
# Generate client-side key from Terminal:
cd ~
ssh-keygen -t rsa
# when it asks, don't enter a password.
# creates the following 2 files in the hidden ~/.ssh directory:
# ~/.ssh/sshid_rsa
# ~/.ssh/id_rsa.pub
# id_rsa.pub is the public key that gets uploaded to the server
# e.g. to your account on github
```

## Remote (SSH)

```bash
# launch remote gui apps on local
ssh -X <command>

# launch remote gui apps on remote
export DISPLAY=:0
<command>
```

multi-cast ssh: look at `mssh <user@domain> host1 host2 host3 etc.`
in an ssh -X context: `dbus-launch mssh ...`
