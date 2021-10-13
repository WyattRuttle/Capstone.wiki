# Hyperledger Fabric
For this project I have chosen to use hyperledger fabric as the open source tool for creating a blockchain. This will be much faster than creating a custom blockchain for securing my systems logs. 
## Download Fabric samples, docker images, and binaries
* `$ mkdir -p $HOME/go/src/github.com/<your_github_userid>`
* `$ cd $HOME/go/src/github.com/<your_github_userid>`
## Download the latest release of Fabric samples, docker images, and binaries
* `curl -sSL https://bit.ly/2ysbOFE | bash -s`
# Set up a test network
* `cd fabric-samples/test-network`
* `./network.sh down`
* `./network.sh up`
## Test Network Controls
* network.sh <Mode> [Flags]
* Modes:
      * up - Bring up Fabric orderer and peer nodes. No channel is created
      * up createChannel - Bring up fabric network with one channel
      * createChannel - Create and join a channel after the network is created
      * deployCC - Deploy a chaincode to a channel (defaults to asset-transfer-basic)
      * down - Bring down the network

* Flags:
    * Used with network.sh up, network.sh createChannel:
    * -ca <use CAs> -  Use Certificate Authorities to generate network crypto material
    * -c <channel name> - Name of channel to create (defaults to "mychannel")
    * -s <dbtype> - Peer state database to deploy: goleveldb (default) or couchdb
    * -r <max retry> - CLI times out after certain number of attempts (defaults to 5)
    * -d <delay> - CLI delays for a certain number of seconds (defaults to 3)
    * -i <imagetag> - Docker image tag of Fabric to deploy (defaults to "latest")
    * -cai <ca_imagetag> - Docker image tag of Fabric CA to deploy (defaults to "latest")
    * -verbose - Verbose mode