Home­stead is a Vagrant box (along with some set­up & pro­vi­sion­ing scripts). Vagrant is pro­vi­sion­ing soft­ware that uses a pre­con­fig­ured ​“box” to set up a Vir­tu­al Machine from VirtualBox, which​ is what actu­al­ly runs the VM.

The following setup is based on Andrew Welch's article, [Local Development with Vagrant / Homestead](https://nystudio107.com/blog/local-development-with-vagrant-homestead).

## Getting Started

We'll need to install a couple of things before we can set up our environment.

### Homebrew
For Mac package management.

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### Cask
Homebrew package for installing applications.


```
brew tap caskroom/cask
```

### VirtualBox
Our VM provider.

```
brew cask install virtualbox
```

### Vagrant
Our provisioning software.

```
brew cask install vagrant
```

## Setup

Next we'll create and set up our environment.

### Homestead
The environment we want to run.

```
vagrant box add laravel/homestead
```

Install Home­stead by cloning the repo:

```
git clone https://github.com/laravel/homestead.git ~/Homestead
```

Navigate to the Homestead directory:

```
cd ~/Homestead
```

Checkout the latest version:

```
git checkout v7.0.1
```

Initialize Homestead for the first time:

```
bash init.sh
```


### Homestead.yaml
Once you've initialized Homestead, you will have created a Homestead.yaml file in your Homestead directory. This is where all the settings for your VM live, where you create new sites, new databases, set php versions and turn ssl on.

```
vi Homestead.yaml
```

Here's a sample of what my yaml file looks like, you can edit your sites as needed.

```
---
ip: "192.168.10.10"
memory: 2048
cpus: 1
provider: virtualbox
mariadb: true
ssl: true
authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: ~/Documents/Sites
      to: /home/vagrant/sites

sites:
    - map: craft3lab.dev
      to: /home/vagrant/sites/craft3lab/web
      php: "7.0"

    - map: food.dev
      to: /home/vagrant/sites/food/public
      php: "7.0"

    - map: dpl.dev
      to: /home/vagrant/sites/detroit-public-library/public
      php: "7.0"

databases:
    - homestead

```

### Hosts Updater
Updates `/etc/hosts` file automatically for you when you start up your VM.

```
vagrant plugin install vagrant-hostsupdater
```

### Homestead Command Shortcut
Home­stead is a spe­cif­ic type of Vagrant box; so we could use the stan­dard Vagrant com­mands when work­ing with our Home­stead box. But it’s much more con­ve­nient to set up a com­mand that works specif­i­cal­ly with our Home­stead environment.

```
sudo vi ~/.bash_profile
```

Add this to the end of it:

```
function homestead() {
    ( cd ~/Homestead && vagrant $* )
}
```

While you’re in there, if you want the com­mand line prompt to tell you what git repo & branch you’re cur­rent­ly in, add this to the end of your `~/.bash_profile` too:

```
parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \[\033[32m\]\w\[\033[33m\]\$(parse_git_branch)\[\033[00m\] $ "
```

Restart terminal after making this modification.

## Start it up

Run the VM for the first time.

```
homestead up
```
