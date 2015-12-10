The benefit of creating a custom box is that you don't need to worry so much about automating installation of every component, or having internet access available (for package installation) every time you boot up your guest OS.

these directions have been derived from [Matt Barton](https://atlas.hashicorp.com/mattbarton/boxes/node-aws) and [Nicholas Cerminara](https://scotch.io/tutorials/how-to-create-a-vagrant-base-box-from-an-existing-one)

---
###Start with a base

In this case we will build off the official Ubuntu long-term release. You can find others on [Hashicorp](https://atlas.hashicorp.com/boxes/search)

```
mkdir vagrant-box
cd vagrant-box
vagrant init ubuntu/trusty64
vagrant up
vagrant ssh
```

###Then install whatever you need

###Then clean up for packaging

do this in the _guest OS's_ shell

```
##
## clean up box for packaging
##

# remove apt cache
sudo apt-get clean

# zero out drive
sudo dd if=/dev/zero of=/EMPTY bs=1M
sudo rm -f /EMPTY

# clear bash history and exit VM
cat /dev/null > ~/.bash_history && history -c && exit
```

###Create package

do this in your _host OS's_ shell
```
vagrant destroy
vagrant package --output mynew.box
```

###Add the box locally for testing
```
vagrant box add mynewbox mynew.box
```

###Use the box in a project
```
vagrant init mynewbox
```