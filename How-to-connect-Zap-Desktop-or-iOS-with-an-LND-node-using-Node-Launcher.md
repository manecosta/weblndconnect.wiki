## Assumptions:

* Using Node Launcher version 5.6.0 or above
* Zap Desktop and/or Zap iOS installed depending on which you want to set up

## Contents

There are all combinations of connections I could think of. Each section is completely self contained and can be seen as an individual tutorial.

**1.** Connect to LND with Zap Desktop in the same machine

**2.** Connect to LND with Zap Desktop in a different machine within the same local network

**3.** Connect to LND with Zap iOS within the same local network

**4.** Connect to LND with Zap Desktop over the internet

**5.** Connect to LND with Zap iOS over the internet

**0.** Troubleshooting

## 1. Connect to LND with Zap Desktop in the same machine

**a.** Open _Node Launcher_

**b.** Click _Launch Bitcoin_ button in _Node Launcher_

You need to allow _Bitcoin Core_ time to sync up with the blockchain. This will take a few hours. Be patient!

**c.** Click _Launch LND_ button in _Node Launcher_

If you don't yet have a wallet you'll need to create one. Do this by clicking the _create_ button in the _LND Wallet_ section of _Node Launcher_
If you already have a wallet, you'll be asked to unlock it. If this is the first time you open LND you'll need to go back to _Node Launcher_ and click the _unlock_ button in the _LND Wallet_ section. Otherwise, _Node Launcher_ should unlock it automatically.

**d.** Wait for _LND_ to catch up with the blockchain

This will take a while.
You'll now it's ready to work when you start seeing messages like:

`Updated vertex data for node=...`

`New channel discovered! ...`

If you don't see _Lnd_ doing anything it might just be stuck. I've experienced this myself where the solution is to simply terminate it and start it again.

**e.** Open _Zap Desktop_

**f.** Go back to _Node Launcher_ and click _Configure Zap Desktop_ within the _Zap Desktop Wallet_ section

You should see all connection fields filled in _Zap Desktop_. Now just click _Next_ and then _Next_ again

You should now be able to use _Zap Desktop_ to interact with your _LND_ node

## 2. Connect to LND with Zap Desktop in a different machine within the same local network

**a.** Open _Node Launcher_

**b.** Click _Launch Bitcoin_ button in _Node Launcher_

You need to allow _Bitcoin Core_ time to sync up with the blockchain. This will take a few hours. Be patient!

**c.** Figure out what is the local network IP address of the machine running your nodes

A simple suggestion is to go to [What Is My IP?](www.whatismyip.com). You'll see something like `Your Local IP is: 192.168.1.47`. Copy that IP address somewhere you can later reference.

If you don't see the `Your Local IP is: ...` section it might be unable to get it. Local IP addresses are generally of the form `192.168.X.X` or `10.X.X.X`. If you're getting something different it's likely not your local IP address.

Go on Google and search how to find your local IP address for the specific Operating System you're on.

**d.** Still on the same machine you're running the nodes, on _Node Launcher_ click _Advanced..._. On that new screen click _Show lnd.conf_

This should open the folder where you have your _Lnd_ configurations

Open `lnd.conf` in a text editor and add/edit the following lines:

`tlsextraip=<your_local_IP>`

This will define a new IP to be added to your node's certificates so that _Lnd_ can accept connections on it

`rpclisten=0.0.0.0:10009`

This will make it so that _Lnd_ can accept incoming management connections through any IP (in particular your local IP address)

Save and exit

**e.** Still within that same `Lnd` folder delete `tls.cert` and `tls.key` files

We need to delete those because they need to be generated again with the new valid IP

**f.** Click _Launch LND_ button in _Node Launcher_

If you don't yet have a wallet you'll need to create one. Do this by clicking the _create_ button in the _LND Wallet_ section of _Node Launcher_
If you already have a wallet, you'll be asked to unlock it. If this is the first time you open LND you'll need to go back to _Node Launcher_ and click the _unlock_ button in the _LND Wallet_ section. Otherwise, _Node Launcher_ should unlock it automatically.

Launching _Lnd_ will have the side effect of generating new `tls.cert` and `tls.key` with the new added valid IP

**g.** Wait for _LND_ to catch up with the blockchain

This will take a while.
You'll now it's ready to work when you start seeing messages like:

`Updated vertex data for node=...`

`New channel discovered! ...`

If you don't see _Lnd_ doing anything it might just be stuck. I've experienced this myself where the solution is to simply terminate it and start it again.

**h.** Go back to the `Lnd` folder where you previously found `lnd.conf`. You should see new `tls.cert` and `tls.key` files in there. Grab `tls.cert` file into some usb pen drive or just keep it some way you can copy it over to the other machine where you want to run _Zap Desktop_ from.

**i.** On that `Lnd` folder now navigate into `data` then `chain` then `bitcoin` then `mainnet`/`testnet`. You'll see a `admin.macaroon` file. Grab that file also and copy it over to the other machine together with `tls.cert`.

You need these 2 files to be able to connect to your node. `tls.cert` will make sure you're connecting to your node and not being tricked into connecting to another one and `admin.macaroons` will serve as your authentication

**j.** Go to your other machine and open up _Zap Desktop_

Click the button to _Create new wallet_. Select the option to _Connect your own node_

Fill out the details

On `Host` write down your node's machine local IP address and port, like `192.168.1.47:10009`

On `TLS Certificate` write down the path to where you copied the `tls.cert` file

On `Macaroon` write down te path to where you copied the `admin.macaroon`file

Click _Next_ and then _Next_ again

You should now be able to use _Zap Desktop_ to interact with your _LND_ node

## 3. Connect to LND with Zap iOS within the same local network

**a.** Open _Node Launcher_

**b.** Click _Launch Bitcoin_ button in _Node Launcher_

You need to allow _Bitcoin Core_ time to sync up with the blockchain. This will take a few hours. Be patient!

**c.** Figure out what is the local network IP address of the machine running your nodes

A simple suggestion is to go to [What Is My IP?](www.whatismyip.com). You'll see something like `Your Local IP is: 192.168.1.47`. Copy that IP address somewhere you can later reference.

If you don't see the `Your Local IP is: ...` section it might be unable to get it. Local IP addresses are generally of the form `192.168.X.X` or `10.X.X.X`. If you're getting something different it's likely not your local IP address.

Go on Google and search how to find your local IP address for the specific Operating System you're on.

**d.** Still on the same machine you're running the nodes, on _Node Launcher_ click _Advanced..._. On that new screen click _Show lnd.conf_

This should open the folder where you have your _Lnd_ configurations

Open `lnd.conf` in a text editor and add/edit the following lines:

`tlsextraip=<your_local_IP>`

This will define a new IP to be added to your node's certificates so that _Lnd_ can accept connections on it

`rpclisten=0.0.0.0:10009`

This will make it so that _Lnd_ can accept incoming management connections through any IP (in particular your local IP address)

Save and exit

**e.** Still within that same `Lnd` folder delete `tls.cert` and `tls.key` files

We need to delete those because they need to be generated again with the new valid IP

**f.** Click _Launch LND_ button in _Node Launcher_

If you don't yet have a wallet you'll need to create one. Do this by clicking the _create_ button in the _LND Wallet_ section of _Node Launcher_
If you already have a wallet, you'll be asked to unlock it. If this is the first time you open LND you'll need to go back to _Node Launcher_ and click the _unlock_ button in the _LND Wallet_ section. Otherwise, _Node Launcher_ should unlock it automatically.

Launching _Lnd_ will have the side effect of generating new `tls.cert` and `tls.key` with the new added valid IP

**g.** Wait for _LND_ to catch up with the blockchain

This will take a while.
You'll now it's ready to work when you start seeing messages like:

`Updated vertex data for node=...`

`New channel discovered! ...`

If you don't see _Lnd_ doing anything it might just be stuck. I've experienced this myself where the solution is to simply terminate it and start it again.

**h.** Go to [Web LND Connect](https://github.com/manecosta/weblndconnect) and download the repository as a zip file by clicking on the green _Clone or download_ button and then picking _Download Zip_

**i.** Unpack that zip file and open the `weblndconnect.html` file in your browser.

Fill out the fields

For `Lnd Host` add your local ip address (if it's not already prefilled)

For `Lnd Port` add `10009` (should be prefilled also)

On `Certificate File (tls.cert)` navigate to your `tls.cert` file which was next to `lnd.conf` which you previously edited

On `Macaroon File (admin.macaroon)` navigate to your `admin.macaroon` file which should sit in a sub folder of the folder where you found `tls.cert`. Go from that folder into `data` then `chain` then `bitcoin` then `mainnet`/`testnet`.

Now click _Generate_ and you should see a big QRCode showing. If it is too big to fully show on your screen you can adjust the `QR Code Scale` value to something lower.

What _Web LND Connect_ is doing is that it is encoding all your connection details (host and port) and the files needed to connect to your node (`tls.cert` and `admin.macaroon`). `tls.cert` will make sure you're connecting to your node and not being tricked into connecting to another one and `admin.macaroons` will serve as your authentication

**j.** Grab your iPhone and open the _Zap iOS_ app

Tap on _Scan_ and scan the QRCode you just generated. If everything goes well you should now be able to connect by tapping _Connect_.

You should now be able to use _Zap iOS_ to interact with your _LND_ node

## 4. Connect to LND with Zap Desktop over the internet

Work in progress...

If you want to go ahead before I have the full tutorial up, it's very similar to connecting over a local network. Just grab your public address instead of the local network one.
You'll need an extra step to forward a port on your router to your machine running the nodes. The relevant port is `10009`. You can check [How to Set Up Port Forwarding on a Router](https://www.wikihow.com/Set-Up-Port-Forwarding-on-a-Router).

Since your external IP address can change, one good option is to use a dynamic dns service. A suggestion is the [NoIP.com](https://www.noip.com/) service. In that case you should setup an account, create a new domain name for yourself and download the automatic updater to your node machine so it keeps the domain name updated with the IP as it changes.
You'll need to do something slightly different on `lnd.conf` where instead of `tlsextraip=<yourip>` you actually set `tlsextradomain=<yourdomain>`.

## 5. Connect to LND with Zap iOS over the internet

Work in progress...

If you want to go ahead before I have the full tutorial up, it's very similar to connecting over a local network. Just grab your public address instead of the local network one.
You'll need an extra step to forward a port on your router to your machine running the nodes. The relevant port is `10009`. You can check [How to Set Up Port Forwarding on a Router](https://www.wikihow.com/Set-Up-Port-Forwarding-on-a-Router).

Since your external IP address can change, one good option is to use a dynamic dns service. A suggestion is the [NoIP.com](https://www.noip.com/) service. In that case you should setup an account, create a new domain name for yourself and download the automatic updater to your node machine so it keeps the domain name updated with the IP as it changes.
You'll need to do something slightly different on `lnd.conf` where instead of `tlsextraip=<yourip>` you actually set `tlsextradomain=<yourdomain>`.

## 0. Troubleshooting

**General**

If you ran previous versions of the _Node Launcher_ you might run into issues with configurations. You should delete `lnd.conf` and possibly `bitcoin.conf` also (you can use _Node Launcher_ to find the location of the file much like what is done to find the `lnd.conf` one) and restart _Node Launcher_ so it generates new ones.

**No QRCode showing on WebLNDConnect**

Make sure you've unpacked the zip file contents into a folder and not tried to run it from inside the zip itself (allowed in Windows at least).

**Could not connect to server on iOS**

This can either mean your node is unreachable for your iOS device or you have some issue with your certificate files.

We can first take a look at connectivity. Download [iNetTools (iOS)](https://itunes.apple.com/us/app/inettools-ping-dns-port-scan/id561659975?mt=8) on your iPhone. Open the app and tap the _Port Scan_ option. Fill _host name_ with the IP you're using to connect to your node (local or external IP address) and below input the port (generally `10009`). Stap _Start_.

You should either see the `10009` showing up below ports or `None`. If you see the `10009` connectivity is fine. If you see `None` it means your iPhone has no connectivity to your node. Make sure the IP address actually points to the machine running your nodes. If you're accessing over a local network make sure both your iPhone and the nodes machine are connected to the same local network. Also make sure that the _Lnd_ node is running. If you're accessing over the internet, make sure that you're using the right external facing IP and that you've configured the router to correctly route that port to your node.

Once you get connectivity out of the way, if you still get this issue it means that there's something wrong with the certificate files. Go back to the tutorial and make sure you've correctly set the required values in `lnd.conf` and that you deleted both `tls.cert` and then restarted _Lnd_ to generate the certificate again. Import the newly generated ones into WebLndConnect again to generate a new QRCode. Read the QRCode on iOS again and try connecting.

One extra check you can do is to go to [Certificate Decoder](https://www.sslshopper.com/certificate-decoder.html) website and paste the contents of your `tls.cert` file. Search in there for the IP address that you're using to connect to your node. If you can find the IP there, it means that the certificates are fine. If you don't it means you should try generating them again. Make sure you've got the right configurations on `lnd.conf`, delete `tls.cert` and `tls.key`, restart _Lnd_ and go paste your `tls.cert` file into that website again.