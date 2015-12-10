after installing Vagrant, use `vagrant init [box]` to create a Vagrant file in the current directory. I commonly start with my [box] as `ubuntu/trusty64` and just use a shell provisioning script to get everything set up. Other boxes can be found at [hashicorp](https://atlas.hashicorp.com/boxes/search). Of course you can use other provisioners, or you can [create a custom box](vagrant-custom-box) that will have everything installed by default.

after running `vagrant init ubuntu/trusty64`, you should edit the `Vagrantfile` to configure the guest OS:

* if you are running any web services on the guest, you want to have them accessible via `localhost` from the host OS:
  - `config.vm.network "forwarded_port", guest: 8080, host: 8080, auto_correct: true`
* to access your guest OS via IP:
  - `config.vm.network "private_network", ip: "192.168.33.10"`
* in order to use the shell provisioner:
  - `config.vm.provision :shell, path: "vagrant-provision-dev.sh"`
* if you want to have more files/directories accessible to the guest OS:
  - sample of including git files
  ```
config.vm.provision "file", source: "~/.gitconfig", destination: ".gitconfig"
config.vm.provision "file", source: "~/.ssh/id_rsa", destination: ".ssh/github_id_rsa"
```
  - sample from basic LAMP setup `config.vm.synced_folder ".", "/var/www", :mount_options => ["dmode=777", "fmode=666"]`
* to give the guest OS a custom hostname:
  - `config.vm.hostname = "myBox"`
* to give the guest OS a custom name identifiable by Vagrant on the host OS:
  - probably `config.vm.box = "projectX"`
  - or
  ```
config.vm.define "projectX" do |t|
end
```

##Sample Vagrantfile
```
Vagrant.configure(2) do |config|
  config.vm.box = "ubuntu/trusty64"
  config.vm.network "forwarded_port", guest: 8080, host: 8080, auto_correct: true
  config.vm.network "forwarded_port", guest: 8888, host: 8888, auto_correct: true
  config.vm.provision :shell, path: "vagrant-provision-dev.sh"
end
```