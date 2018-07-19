Okay so Im super tired so let's make this one quick:

So install the dependencies required for the pool:

`sudo apt-get install git build-essential redis-server libboost1.55-all-dev nodejs-dev nodejs-legacy npm cmake libssl-dev node-gyp`

Aight cool now since the pool software is a bitch you have to use a certain version of nodejs (0.10.25), so follow [this](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-with-nvm-node-version-manager-on-a-vps) guide.

Once you have that installed then do
`cd pool`
`sudo npm update`

Now theres a weird bug with downloading node modules, if you go into the node_modules folder after doing npm update, node-multihash will be called turtlecoin, rename it to its normal package name and your good to go.

Now I manage my shit with screen, so I would make a screen for 42 daemon, a screen for walletd, a screen for redis, and a screen for the pool.

Start the pool with  `sudo node init.js` and have fun.

aight now i gotta sleep night