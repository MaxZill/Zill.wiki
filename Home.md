# Parastate node guide.

Hi guys!
Keep my guide on Parastate node!The guide is very simple and detailed

## Technical characteristics.
Technical characteristics are indicated in the official guide of Parastate developers: https://github.com/ParaState/frontier/wiki/ParaState-Testnet-Node-Setup-Guideline#add-your-key-to-your-parastate-node.

> CPU: 2.0 
> GHz x86–64 CPU
> Memory: 8GB RAM
> Disk: 500GB High-Speed Storage (SSD)

## Server selection.
First you need to rent a server. I like the digital ocean service:https://cloud.digitalocean.com/

![](https://github.com/MaxZill/Zill/blob/main/%D0%B8%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5_viber_2021-06-01_09-28-04.jpg)

Choose ubuntu 20.o4.
Choose the basic tariff.

Server cost will be $ 48 per month.

Then create a drop.

![](https://github.com/MaxZill/Zill/blob/main/%D0%B8%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5_viber_2021-06-01_09-43-31.jpg)

## Server connection
Then you need to connect to your drop using putty or MobaXTerm. I will use MobaXTerm.

You can download the MobaXTerm program on the official website for free
https://mobaxterm.mobatek.net/
 
Create new ssh connection in MobaXTerm with username root.
The connection will look like this.

![](https://github.com/MaxZill/Zill/blob/main/%D0%B8%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5_viber_2021-06-01_09-55-20.jpg)

Next, you need to enter the commands. Commands are entered by clicking the mouse wheel.
## Set up Environment
Copy and paste the code.
Press Enter to start installation.

    apt update 
    apt install -y \
        software-properties-common \
        wget \
        cmake \
        ninja-build \
        curl \
        git \
        libboost-all-dev \
        llvm-dev \
        liblld-10-dev \
        clang

## Install nodejs.

    curl -sL https://deb.nodesource.com/setup_14.x | bash
    apt install -y nodejs

## Install yarn.
    curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add -
    echo "deb https://dl.yarnpkg.com/debian/ stable main" >
    /etc/apt/sources.list.d/yarn.list
    apt update && apt install -y yarn

## Install rust
    curl https://sh.rustup.rs -sSf | sh -s -- -y
    source $HOME/.cargo/env
    rustup update nightly && rustup update stable
    rustup target add wasm32-unknown-unknown --toolchain nightly


## Key creation
You need to create and save the keys and addresses sr25519 and ed25519.

 Сreate and save the keys and addresses sr25519. 

     curl https://getsubstrate.io -sSf | bash -s -- --fast
     cargo install --force subkey --git https://github.com/paritytech/substrate --version 2.0.1 --locked

    subkey generate --scheme sr25519

Сreate and save the keys and addresses ed25519.

     subkey inspect --scheme ed25519 "<Your Mnemonic>"

You should have two keys. Keys and   mnemonic phrase should appear.

![](https://github.com/MaxZill/Zill/blob/main/%D0%91%D0%B5%D0%B7%D1%8B%D0%BC%D1%8F%D0%BD%D0%BD%D1%8B%D0%B9.png)

Store them in a safe place.

Use tmux to run node when you will close MobaxTerm.

     tmux new -s state

![](https://github.com/MaxZill/Zill/blob/main/tm.jpg)

Enter the next command.
Do not forget to come up with and substitute your node name for < Your Node Name >.

    git clone https://github.com/ParaState/frontier.git
    cd frontier
    cargo run --release --bin frontier-template-node -- \
        --execution=Native \
        --base-path ./data \
        --chain ./specs/2021-04-22-spec-raw.json \
        --port 30333 \
        --rpc-port 9933 \
        --ws-port 9944 \
        --validator \
        --telemetry-url 'wss://telemetry.polkadot.io/submit/ 0' \
        --name '<Your Node Name>' \
        --bootnodes /ip4/13.67.57.72/tcp/30333/p2p/12D3KooWNwpkJk3f4fUEc9cjSzLC5xE3opf25pjt7izfNGc1v5Tu

![](https://github.com/MaxZill/Zill/blob/main/%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D1%82%D0%B8%D0%BB%D0%B8%20%D0%BD%D0%BE%D0%B4%D1%83.png)

The name of your node, which you came, should appear in the telemetry.

https://telemetry.polkadot.io/#list/ParaState%20Testnet%202021-04-22.


![](https://github.com/MaxZill/Zill/blob/main/%D1%82%D0%B5%D0%BB%D0%B5%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D1%8F.png)

## Add Your Key to Your ParaState Node.
We need to restart our node with temporary keys –rpc-methods Unsafe and –unsafe-ws-external
Go to docker container.
    docker exec -it parastate bash
Connect to your screen.
    screen -rd parastate
Press Ctrl-C
Start your node – do not forget to insert your node name:

    cargo run --release --bin frontier-template-node -- \
    --execution=Native \
    --base-path ./data \
    --chain ./specs/2021-04-22-spec-raw.json \
    --port 30333 \
    --rpc-port 9933 \
    --ws-port 9944 \
    --validator \
    --telemetry-url 'wss://telemetry.polkadot.io/submit/ 0' \
    --name 'Your Node Name' \
    --bootnodes /ip4/13.67.57.72/tcp/30333/p2p/12D3KooWNwpkJk3f4fUEc9cjSzLC5xE3opf25pjt7izfNGc1v5Tu \
    --rpc-methods Unsafe \
    --unsafe-ws-external
Now you can detach screen by pressing Ctrl+A then D. And disconnect from docker container using

## SSH tunneling
An SSH tunnel needs to be created from your host to your workstation. This can be done using MobaXterm. The MobaXterm panel has a tunneling option.
Select this option and fill in the fields.

The images used below are taken from open source https://nodes.guru/parastate/setup-guide/en.


![Image taken from open source https://nodes.guru/parastate/setup-guide/en](https://github.com/MaxZill/Zill/blob/main/tonn.jpg)



![Image taken from open source https://nodes.guru/parastate/setup-guide/en](https://github.com/MaxZill/Zill/blob/main/tonn2.jpg)


Click start.

This is going to connect your IP with node so you can see yourself at Polkadot-JS Apps UI.

## Polkadot interface

Go to the Polkadot interface:
https://polkadot.js.org/apps/

Developer -> RPC Call and choose author and insertKey

At this step we will need our generated sr25519 and ed25519 keys.

` 	keytype: aura`

`	suri: <Your Mnemonic>`

` 	publicKey: <Your Raw sr25519 Key>`


+
`    keytype: gran`

`    suri: <Your Mnemonic>`

`    publicKey: <Your Raw ed25519 Key>`




Final step is to join validator set.
Developer -> RPC Call and choose author and rotateKeys()
Submit and copy result.
Developer -> Extrinsics and choose session and setKeys(keys, proof). Paste copied hex value (rotate keys) to keys field and set 0x00 to the proof field.


![](https://github.com/MaxZill/Zill/blob/main/polka.jpg)



I wish you success!

## Official guide:

https://github.com/ParaState/frontier/wiki/ParaState-Testnet-Node-Setup-Guideline#add-your-key-to-your-parastate-node
