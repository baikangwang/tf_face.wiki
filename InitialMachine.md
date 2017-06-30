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

## Install Google CloudPlatform SDK

1. add could.google.com to hosts

    ```bash
    sudo gedit /etc/hosts

    172.217.6.14 cloud.google.com
    172.217.6.14 packages.cloud.google.com
    172.217.6.14 www3.l.google.com
    ```
1. Install with apt if the network is available to access google
    ```bash
    # Create an environment variable for the correct distribution
    export CLOUD\_SDK\_REPO="cloud-sdk-$(lsb_release -c -s)"

    # Add the Cloud SDK distribution URI as a package source
    echo "deb http://packages.cloud.google.com/apt $CLOUD\_SDK\_REPO main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

    # Import the Google Cloud Platform public key
    curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

    # Update the package list and install the Cloud SDK
    sudo apt-get update && sudo apt-get install google-cloud-sdk
    ```
1. Install with offline-package. Dowload sdk packages Linux(x86_64) from <https://cloud.google.com/sdk/downloads>
    ```bash
    wget https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-sdk-160.0.0-linux-x86_64.tar.gz -O google-cloud-sdk.tar.gz
    mkdir google-cloud-sdk
    tar -xvf google-cloud-sdk.tar.gz google-cloud-sdk
    ```
1. Extract and install sdk
    ```bash
    ./google-cloud-sdk/install.sh
    ```
1. Optional. Install google cloud components
    ```bash
    # additional information is available at <https://cloud.google.com/sdk/usage-statistics>
    # install or remove components
    $ gcloud components install COMPONENT_ID
    $ gcloud components remove COMPONENT_ID
    ```

## Initialize the SDK

1. Run the following at a command prompt:
    ```bash
    gcloud init --skip-diagnostics
    ```
1. Accept the option to log in using your Google user account:
    ```bash
    To continue, you must log in. Would you like to log in (Y/n)? Y
    ```
1. In your browser, log in to your Google user account when prompted and click **Allow** to grant permission to access Google Cloud Platform resources.
1. At the command prompt, select a Cloud Platform project from the list of those where you have **Owner**, **Editor** or **Viewer** permissions:
    ```bash
    Pick cloud project to use:
     [1] [my-project-1]
     [2] [my-project-2]
     ...
    Please enter your numeric choice:
    ```
1. If you only have one project, `gcloud init` selects it for you.
1. If you have the Google Compute Engine API enabled, gcloud init allows you to choose a default Compute Engine zone:
    ```bash
    Which compute zone would you like to use as project default?
     [1] [asia-east1-a]
     [2] [asia-east1-b]
     ...
     [14] Do not use default zone
    Please enter your numeric choice:
    # You can change it by running [gcloud config set compute/zone **NAME**]
    ```
    `gcloud init` confirms that you have complete the setup steps successfully:
    ```bash
    gcloud has now been configured!
    You can use [gcloud config] to change more gcloud settings.

    Your active configuration is: [default]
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