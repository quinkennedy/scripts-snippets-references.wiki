This is meant to be a collection of (almost) one-liners for installing various packages or programs. This is primarily aimed at Ubuntu.

* [Nodejs](https://nodejs.org/en/)
  - I like to use NVM for managing node, especially for Vagrant or Installation machines (because of the easy install process)
  - ```
    # install NVM
    curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | sh
    source ~/.nvm/nvm.sh
    
    # list available versions
    nvm ls-remote
    
    # install whatever version you want
    nvm install 5.1.0
    
    # configure that version as system default
    nvm alias default 5.1.0
    ```
  - Alternatives for OSX (using homebrew):
    * `brew install nvm`
    * follow the post-install instructions provided by brew
    * `nvm install node` for latest
    * `nvm install --lts` for latest long-term support
* Heroku toolbelt
  - `wget -qO- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
* PIP
  - `sudo apt-get install -y python-pip`
* AWS CLI
  - `sudo pip install awscli`
  - and then in vagrant we want to authenticate once and use that in subsequent VMs
    ```
    mkdir /home/vagrant/.aws
    cp /vagrant/watchdog/aws_config /home/vagrant/.aws/config
    cp /vagrant/watchdog/aws_credentials /home/vagrant/.aws/credentials
    ```
* Install MongoDB (adapted from [official documentation](https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/))
  - ```
    # import key
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    
    # add source
    echo "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
    
    # now update to grab info from that new source
    sudo apt-get update
    
    # actual installation
    # the website linked above has instructions for installing specific versions
    sudo apt-get install -y mongodb-org
    ```