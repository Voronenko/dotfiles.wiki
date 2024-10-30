Welcome to the dotfiles wiki!

## Bootstrapping new box

[Preparing multiboot USB drive with Ventoy](Multiboot-USB-drive)

[Resize EFI partition to 1G with PartitionMagic](EFI-%E2%80%90-extend-partition)

Here you make partitions and install OS of your choice.
Remember - if after install your new OS is not seen on a boot menu, check EFI partition first.
BIOS might have F8 key to show uefi menu to choose the OS.

Also your friend is `sudo bootctl list`

## Keyless workplace

For new working place requires few steps.

[Import signing GPG key stored on smart card (1/2)](Configuring-github-gitlab-connectivity)

Now you need to tell new workplace that you trust the gpg key on the smartcard (once).

On a new computer, where you intend to encrypt/decrypt using key from Yubikey,
copy contents of [dotfiles/gnugpg/gpg.conf](https://github.com/Voronenko/dotfiles/blob/master/gnugpg/gpg.conf) to `~/.gnupg`:

`cp ~/dotfiles/gnugpg/gpg.conf ~/.gnupg/`

Depending on state, you might want to kill/restart gpg agent with

`pkill gpg-agent` or`gpgconf --kill gpg-agent`

Should everything be ok, you should see reasonable output from `gpg2 --card-status`.

Should you see error `gpg: OpenPGP card not available: No SmartCard daemon` - you are missing smartcard daemon installed.
On most of the debian systems - `sudo apt install scdaemon`

Perform dummy check: `echo "test" | gpg --clearsign`

If everything is ok, you should be able to encrypt some test.txt file with `gpg --output test.txt.gpg --encrypt --recipient F262FB038EFB3A88 test.txt`, also you should be able to decrypt the same message with `gpg --decrypt ./test.txt.gpg`

Also at this moment should start working gpg commit signing, and pass git gpg backend

[First steps for yubikey nitrokey](First-steps-for-yubikey---nitrokey)

[Links to related smartcard blog articles](SmartCard)

[Troubleshouting: how to fully reset gpg card on smartkey](Resetting-gpg-card-in-nitrokey)

## Linux WSL on Windows with smart card

[Forwarding USB port with smart key inside Windows WSL instance](Forwarding-yubikey-nitrokey-to-WSL-on-windows)

## Roaming GPG encrypted password store

[Configure pass password backend with your gpg key](Making-pass-store-linked-to-your-gpg-key)

## Weird playing with kernels

Install on your risk not standard kernels - mainline

```sh
sudo add-apt-repository ppa:cappelikan/ppa
sudo apt update

sudo apt install mainline
```

to uninstall custom kernel - boot in a previous kernel - on a restart - hit space constantly.

Reinstall older kernel, kind of
```
sudo apt-get install 6.9.3-76060903-generic --reinstall
```

to ensure that it will rebuilt itself and put as a default option for boot