#Introduction

In this tutorial I will show you how to make your own VPN (Virtual Private Network) server. This VPN will not allow you to download illegally without sending your IP. It's totally the opposite, cause it will use your home IP address. The principle of this type of VPN which I'm introducing you, is to use your own home IP address, instead of using public like in a Wi-fi hotspot or any other public network. Or, if you are travelling in foreign countries, it allows you to get an IP address from your country, and allows watching videos and webpages which are censored by authorities. It also permits you to access to your other devices in local, without opening any ports on it to internet. It is usefull.

The principle of OpenVPN, is to make a tunnel between your computer, to your server, and go to internet through the server and your router. At the end of this tutorial, you will test and check your IP address will change to your home IP address, by testing with your phone as modem.

To encapsulate our data, I am using a Diffie-Hellman encryption, and to authenticate server to client, and client to server, a Master CA that will sign both client and server private key. We will generate these keys and certificate on the server, and you must transfer the client key from the server to client with USB key by preference, to make sure your data was not sniffed by Man-in-the-Middle attack.

If you want more information about Diffie-Hellman encryption take a look here : 

- https://fr.khanacademy.org/computing/computer-science/cryptography/modern-crypt/v/diffie-hellman-key-exchange-part-2

#1rst step

To make this tutorial, I used a server with Debian LITE Jessie distribution, and a client with Ubuntu:16.04 LTS. Make this first step on both client and server.

Make sure your repositories are updated and upgraded : 
```
sudo apt-get update
sudo apt-get upgrade
```
and also your distribution : 
```
sudo apt-get dist-upgrade
```
#Installing and configuring OpenVPN

On the server, we need to install some components to generate Master CA and keys for both server and client : 
```
sudo apt-get install openvpn easy-rsa openssl
```
Create an `easy-rsa` directory in OpenVPN, and copy all `easy-rsa` original scripts in : 
```
sudo mkdir /etc/openvpn/easy-rsa
sudo mkdir /etc/openvpn/easy-rsa/keys
sudo cp /usr/share/easy-rsa/* /etc/openvpn/easy-rsa
```
We must change the directory and sub-directory rights of `easy-rsa` to your actual user (a `sudoer` so...): 
```
sudo chown -R $USER /etc/openvpn/easy-rsa
```
Edit `vars` file from `easy-rsa`. I use `vim` as text editor, so you can also use `nano` : 
```
sudo vim /etc/openvpn/easy-rsa/vars
```
Make changes you need to generate the certificate and keys, in my case, I live in Paris, so I made changes like : 
```
# easy-rsa parameter settings

# NOTE: If you installed from an RPM,
# don't edit this file in place in
# /usr/share/openvpn/easy-rsa --
# instead, you should copy the whole
# easy-rsa directory to another location
# (such as /etc/openvpn) so that your
# edits will not be wiped out by a future
# OpenVPN package upgrade.

# This variable should point to
# the top level of the easy-rsa
# tree.
export EASY_RSA="`pwd`"

#
# This variable should point to
# the requested executables
#
export OPENSSL="openssl"
export PKCS11TOOL="pkcs11-tool"
export GREP="grep"


# This variable should point to
# the openssl.cnf file included
# with easy-rsa.
export KEY_CONFIG=`$EASY_RSA/whichopensslcnf $EASY_RSA`

# Edit this variable to point to
# your soon-to-be-created key
# directory.
#
# WARNING: clean-all will do
# a rm -rf on this directory
# so make sure you define
# it correctly!
export KEY_DIR="$EASY_RSA/keys"

# Issue rm -rf warning
echo NOTE: If you run ./clean-all, I will be doing a rm -rf on $KEY_DIR

# PKCS11 fixes
export PKCS11_MODULE_PATH="dummy"
export PKCS11_PIN="dummy"

# Increase this to 2048 if you
# are paranoid.  This will slow
# down TLS negotiation performance
# as well as the one-time DH parms
# generation process.
export KEY_SIZE=2048

# In how many days should the root CA key expire?
export CA_EXPIRE=3650

# In how many days should certificates expire?
export KEY_EXPIRE=3650

# These are the default values for fields
# which will be placed in the certificate.
# Don't leave any of these fields blank.
export KEY_COUNTRY="FR"
export KEY_PROVINCE="IDF"
export KEY_CITY="PARIS"
export KEY_ORG="NONE"
export KEY_EMAIL="NONE@NONE.NONE"
export KEY_OU="MyOrganizationalUnit"

# X509 Subject Field
export KEY_NAME="EasyRSA"

# PKCS11 Smart Card
# export PKCS11_MODULE_PATH="/usr/lib/changeme.so"
# export PKCS11_PIN=1234

# If you'd like to sign all keys with the same Common Name, uncomment the KEY_CN export below
# You will also need to make sure your OpenVPN server config has the duplicate-cn option set
# export KEY_CN="CommonName"
```
Don't change any path, all is already configured by creating previous directories. You can decrease KEY_SIZE value for Diffie-Hellman (DH) but I advise you not to. More security is preferable. You do not want that someone connects on your VPN and use your home IP address no?

###Generate Master CA, server and clients keys : 

Change directory into `easy-rsa` : 
```
cd /etc/openvpn/easy-rsa
```

Now, launch the `vars` script, if you got some difficulties by generating next scripts, make sure you got `$USER` rights in `easy-rsa` and sub-directory : 
```
. ./vars
```
Yes, the command is well : Point --> Space --> Point --> Slash --> `vars`
```
./clean-all
./build-ca
```
Ok your Master CA is now built. OpenVPN works on PKI (Public Key Infrastructure). It means that server and all clients owns a certificate (or Public Key) and a Private Key. A Master CA and a Private Key are used to sign server and clients certificates. The Master CA permits a bidirectional authentication : each server and client mutually authenticate, verifying if the certificate that each propose to the other were signed by Master CA. This medium is a good defense against Man-in-the-Middle attack.

This script made certificate `ca.crt` and key `ca.key` lets take a look inside our keys directory : 
```
ls -l /etc/openvpn/easy-rsa/keys
```
Ok, now we will create our server and clients keys. In my case, I only use one client. It is my personal VPN. If you need more client, just repeat the client key generating commands for each client you need. Just don't forget to name your client keys (client1, client2,client3 and so on...)

On the following commands, you can choose any name for your server. But I advise you to use your server hostname for more clarity. Each time this name is required, you must give it.

Server keys :  
```
./build-key-server your_server_name
```
- As we ever edited the `vars` file, normally all information between `[ ]` must be correct, so just press ENTER. When `common-name` is required just type `your_server_name` you previously typed on last command line.

- `sign the certificate?` : yes

- `1 out of 1 certificate requests certificated, commit` : yes

This script made `your_server_name.crt` and `your_server_name.key` in our keys directory : 
```
ls -l /etc/openvpn/easy-rsa/keys
```
Now we will generate clients keys. As I told you previously, I only use one client in this conf. Repeat the next command line for each client you need. I also put a passphrase in my client key, I advise you to do the same for more security.

Generate client key with passphrase : 
```
./build-key-pass client1
```
With no passphrase : 
```
./build-key client1
```
You can change `client1` by other name. Just don't forget the names you inquired for each client key generated.

- `common-name` : inquire the name you previously typed for key generating

- `sign the certificate?` : yes

- `1 out of 1 certificate requests certificated, commit` : yes

###Generate Diffie-Hellman encryption protocol : 

Diffie-Hellman parameters are generated using : 
```
./build-dh
```
This command line can take several minutes to generate a 2048 bits encryption file. It depends your computer's configuration.

It results a `dh2048.pem` file, let check : 
```
ls -l /etc/openvpn/easy-rsa/keys
```
OK, all our VPN security is ready, now we can configure our server and OpenVPN client.

##OpenVPN Server configuration

In this part, we will configure the server, giving the pathes to Master CA and both server and client keys. Also, we will configure max client number. In my case, I wish to be the only VPN user. I also created a SSH connection with RSA security to got a power on my server if for example, someone cracked my VPN, I can connect on my server and poweroff immediatly if necessary. We need to configure the VPN IP address, and DNS (VPN rules like a DHCP for clients) and allow clients to connect on internet, getting home IP address. We must configure IP forwarding and POSTROUTING at end of this tutorial.

Now, we need to copy config files into our OpenVPN directory. For the server conf : 
```
sudo cp /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz /etc/openvpn/
```
Client conf : 
```
cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf /etc/openvpn/
```
Change directory into : 
```
cd /etc/openvpn
```
Extract the `server.conf` file : 
```
sudo gunzip server.conf.gz
```
If it does not work, make sure you got `gunzip` package : 
```
sudo apt-get install gunzip
```
Now, edit `server.conf` file : 
```
sudo vim server.conf
```
You can use my `server.conf` from this repository just right <a href=https://github.com/pixhub/OpenVPN/blob/master/server.conf>here</a href> just changing 

----------TO BE CONTINUED----------