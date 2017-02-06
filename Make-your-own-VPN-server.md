#Introduction

In this tutorial i will show you how to make your own VPN (Virtual Private Network) server. This VPN will not allow you to download illegally without sending your IP. It's totally the contrary, cause it will use your home IP address. The principle of this type of VPN which I'm introducing you, is to use your own home IP address, instead of using public like in a Pub's Wi-fi or other public network. Or, if you are travelling in foreign countries, it allows you get a IP address from your country, and can allows watching videos and webpages which are censored by authorities. It also permit you access to your other devices in local, without opening any ports on it to internet. It is usefull.

The principle of OpenVPN, is to make a tunnel between your computer, to your server, and go to internet by the server and your router. At the end of this tutorial, you will test yourself that your IP address will change to your home IP address, by testing with your phone as modem.

To encapsulate our data, I am using a Diffie-Hellman encryption, and to authenticate server to client, and client to server, a Master CA that will sign both client and server private key. We will generate these keys and certificate on the server, and you must transfer the client key from the server to client with USB key by preference, to make sure your data were not sniffed by Man-in-the-Middle attack.

If you want more information about Diffie-Hellman encryption take a look here : 

- https://fr.khanacademy.org/computing/computer-science/cryptography/modern-crypt/v/diffie-hellman-key-exchange-part-2

#1rst step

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

We need to install some components to generate Master CA and keys for both server and client : 
```
sudo apt-get install openvpn easy-rsa openssl
```
