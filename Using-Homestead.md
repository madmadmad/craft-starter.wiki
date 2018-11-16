## Homestead Commands

### Reload your box
Use to reboot if it went to sleep or reload after Homestead.yaml changes.

```
homestead reload --provision
```

### Edit Homestead.yaml
Use to change box settings or add a new site.

```
vi ~/Homestead/Homestead.yaml
```
You can also open that file in a text editor. The homestead folder is located in your Users/yourname folder. Don't forget to reload after modifying this file.

### SSH into box
In case you need to install server level plugins/software.

```
homestead ssh
```

## Homestead Settings

### php.ini
You will want to modify the php.ini file to increase max vars and enable php short tags. To do this, you'll need to ssh into the box. Navigate to where the php.ini file lives. Make sure to cd to the correct version of PHP that you are using.

```
cd /etc/php/7.1/fpm
sudo su
vi php.ini
```

Press `i` to enter insert mode. Press `esc` to exit insert mode. Type `:wq` to save and exit.

Run homestead reload --provision

👍

### PHP short open tags
Not enabled by default. SSH into box and add this line to the php.ini.

```
short_open_tag=On
```


### Max Input Vars
Increase if using Matrix. SSH into box and add this line to the php.ini.

```
max_input_vars=5000
```

### Base path
This is actually set in your Homestead.yaml file, but if you followed the start up doc it should be consistent across the board.

```
/home/vagrant/sites/yoursitename
```

