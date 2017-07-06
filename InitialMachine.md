# Config Machine Learning Environment

## Install ubuntu server 16.04.01

## Enable ssh

ref: <http://ubuntuhandbook.org/index.php/2016/04/enable-ssh-ubuntu-16-04-lts/>

```bash
# 1. To install it, open terminal (Ctrl+Alt+T) or log in Ubuntu server and run command:
sudo apt-get install openssh-server

# 2. After that, you should have SSH service enabled in your system, you may check its status by running command:
sudo service ssh status

# *3. You may change some settings (e.g., the listening port, and root login permission) by editing the configuration file via command:
sudo nano /etc/ssh/sshd_config
## On Ubuntu desktop, you may use gedit instead of nano:
# Finally apply the changes by restarting or reloading SSH:
sudo service ssh restart

```

## Install git

```bash
sudo apt-get install git
```

## Check python

```bash
python
```

## Install the letest version of pip

Install if hasn't been there

```bash
sudo apt install python-pip
```

Then ensure have the latest version and if not, upgrade it

```bash
pip install -U pip
```

## Install TensorFlow

```bash
pip install -U --user tensorflow
```

## Create Application Default Credentials

```bash
gcloud auth application-default login;
```