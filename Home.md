# Notes on How to Build

## Packer
This blog post is awesome. Well done: https://blog.codeship.com/packer-vagrant-tutorial/.

ISOLINUX for 16.04 has changed, so I had to modify the `boot_command` parameter to enter the installer parameters.

You also need the Virtualbox guest addtions when building the Packer image:

```
sudo apt-get install virtualbox-guest-additions-iso
```

Ubuntu preseed: https://help.ubuntu.com/16.04/installation-guide/i386/apbs01.html#preseed-methods. This post also had lots of good info about the preseed (amongst other things): http://blog.scottlowe.org/2015/05/20/fully-automated-ubuntu-install/. The Gist from the preceding solved my question about how to get past the package selection questions: https://gist.github.com/lowescott/9116c0bf80f931a5eca2.

From http://stackoverflow.com/questions/32272413/passwordless-sudo-using-ubuntu-preseed-and-packer:
```
d-i preseed/late_command string \
    echo 'vagrant ALL=(ALL) NOPASSWD: ALL' > /target/etc/sudoers.d/vagrant ; \
    in-target chmod 440 /etc/sudoers.d/vagrant ;
```

## Manual
The rest of this is what I was doing earlier:

 1. Download the Ubuntu server ISO file from ubuntu.com
 2. Create a new VM from the VirtualBox GUI
 3. Start the new VM
 4. Connect the VM to the Ubuntu ISO file
 5. Use the defaults for most everything (I used my own location, however)
	 6. Use "vagrant" with password "vagrant" for the user
 7. Don't change the options on installed software (we'll install the software later)
 8. `sudo apt-get install openssh-server linux-headers-$(uname -r) build-essential dkms`
 9. Restart the guest
 9. `sudo mount /dev/cdrom /media/cdrom`
 10. `sudo sh /media/cdrom/VBoxLinuxAdditions.run`
 11. Restart the guest
 12. `sudo apt-get update; sudo apt-get dist-upgrade`
 13. Restart the guest
 9. `sudo apt-get install ruby sqlite3`
 10. Nokogiri build dependencies (from http://www.nokogiri.org/tutorials/installing_nokogiri.html#ubuntu___debian)
 15. `sudo apt-get install patch ruby-dev zlib1g-dev liblzma-dev`
 16. `apt-get install libsqlite3-dev`
 16. `sudo gem install rails -v 5.0.0.beta3 --pre`
 17. `sudo gem install jekyll`
 18. Install Node (from https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
```
    curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
     sudo apt-get install -y nodejs
```

19. Set up the insecure key according to the instructions at: https://www.vagrantup.com/docs/boxes/base.html, about half way down the page
20. 