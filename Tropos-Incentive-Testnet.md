# Introduction

The purpose of Tropos Incentive Testnet is to validate all the technical design and network topology that can achieve the goal of our project — to provide a fully decentralized high-efficiency storage. On Incentive testnet we will continue all the testing we employed on testnet; in addition, we will try to ensure the network is functional as in the real world, to build an environment as close to the mainnet as possible.

During the Stratos Incentive Network testing period, we will prove the architecture is working as we designed, verify the network’s performance can reach the expected level, and confirm the rewarding mechanism is performing as described in the token economy whitepaper.

Our goal for the incentive testnet is to ensure we can migrate to the mainnet smoothly and provide powerful decentralized storage to real corporate world users.

<br>

<details>
    <summary><b>Incentive rewards distribution</b></summary>

<br>

Tropos Incentive Testnet will offer validator providers and SDS resource node providers incentive token rewards TROS(1 TROS = 1,000,000,000 utros) for their effort the same way as the mainnet.
<code>The total rewards will be 1% of the mainnet token supply, meaning 1,000,000 STOS.</code>

On the incentive testnet, the distribution will be similar but with some adjustments. All the rewards will not be in the form of testnet STOS; rewards token will be named as TROS which will be issued to the wallet of all participants during the period of incentive testnet. Each epoch will distribute 80 TROS as the mining reward.

<b>💡 Please be advised that you don't need to use your ERC20 STOS to participate in the incentive testnet. Incentive testnet STOS have no value, only the TROS rewards will have value and TROS will be converted to mainnet STOS</b>.

In our <code>token economy whitepaper</code>, we have described that the mining reward per epoch is 80 STOS that will be distributed as the following:

    🏆 Resource node: 60% of total reward
    
    🏆 Meta node: 20% of total reward
    
    🏆 Blockchain: 20% of total reward

> For resource nodes, the reward will be issued to <code>the top 80% of traffic contributors at the end of each epoch.</code>
>
> For blockchain, all participants who have staking or delegation will be rewarded in each epoch based on their staking or delegation.
>
> For Meta nodes, the reward will be evenly distributed to all meta nodes.

On the incentive testnet, the distribution will be similar but with some adjustments. All the rewards will not be in the form of testnet STOS; rewards token will be named as TROS which will be issued to the wallet of all participants during the period of incentive testnet. Each epoch will distribute 80 TROS as the mining reward.

First, there will be no meta node for public testing. Thus, rewards issued to meta nodes will be changed to a minimum number only for testing purposes.

Second, the staking token for testnet is distributed for free, so it doesn’t reflect the contribution to the network in any sense, we cannot distribute the reward based on staking numbers. We will evenly distribute the reward to all the validators that participate in the voting.

The allocation plan for the reward will also be changed accordingly as follows:

    🏆 Resource node: 78% of total reward
    
    🏆 Meta node: 2% of total reward
    
    🏆 Blockchain: 20% of total reward

At the end of the incentive testnet, we will calculate the total TROS issued and convert it to mainnet STOS based on the ratio of TROS to Total Incentive STOS, which is 1,000,000 tokens. For example, during the incentive testnet there is a total of 2,000,000 TROS issued; this will make the TROS: STOS converting rate be 2:1, which means that every 2 TROS will withdraw 1 STOS from the mainnet STOS pool.

<br>

</details>

<br>

---

# Topics
This document describes how to connect to Tropos Incentive Testnet and run a Stratos-chain full-node as well as SDS resource node. It offers sample code, implementation tips and reference material.

This guide contains information about the following topics:

<br>
<details>
    <summary><b>Setup and Run a Stratos-chain Full-node</b></summary><blockquote>

<br>

Stratos blockchain facilitates all decentralized ledger transactions and functionalities, providing settlement services and related financial payment services for network providers and network users in an efficient, fair and transparent manner.

The Stratos-chain full-nodes are dedicated servers with sufficient computing power that participate in block generation cycle. It is necessary in order to be a validator.

In practice, running a full-node only implies running a non-compromised and up-to-date version of the software with low network latency and without downtime. It is encouraged to run a full-node even if you do not plan to be a validator.

The Stratos-chain validator is a full-node that participates in the Stratos Chain block generation cycle and also voting for the validity of a block proposed.


<br>
<details>
    <summary><b>Requirements</b></summary>

<br>
Here are the recommended hardware/software to run a Stratos-chain full-node

###

- <b>Recommended Hardware</b>

        * CPU           i5 (4 cores)
        * RAM           16GB
        * Hard disk     2TB

###

- <b>Software(tested version)</b>

        * Ubuntu 18.04+
        * Go 1.16+ linux/amd64

#

</details>

<details>
    <summary><b>Setup Environment</b></summary>

<br>

In order to run a Stratos-chain full-node, you may need to build `stratos-chain` source code yourself which requires `Go 1.16+`, `git`, `curl` and `make` installed.

This process depends on your operating system.

- <b>Linux Users</b>

  #### 

  The following example is based on Ubuntu 18.04+ 64-bit(Debian) and assumes you are using a terminal environment by default.
  Please run the equivalent commands if you are running other Linux distributions.

    ```shell
    # Update the system
    sudo apt update
    sudo apt upgrade
        
    # Install git, snap and make(you can also install them separately as your needs)
    sudo apt install git build-essential curl snapd --yes
        
    # Install Go 1.16+ with Snap and export environment variables(You can also install Go 1.16+ in your way)
    sudo snap install go --classic
    echo 'export GOPATH="$HOME/go"' >> ~/.profile
    echo 'export GOBIN="$GOPATH/bin"' >> ~/.profile
    echo 'export PATH="$GOBIN:$PATH"' >> ~/.profile
    source ~/.profile
    ```

<br>


- <b>MacOS Users</b>

  ####

  To install the required build tools, you can easily [install Xcode from the Mac App Store](https://apps.apple.com/hk/app/xcode/id497799835?l=en&mt=12)

  The best practice to install Go is to use [Homebrew](https://brew.sh/)

    ```shell
    # Install software using Homebrew
    brew install go git curl
    
    # Export environment variables
    echo 'export GOPATH="$HOME/go"' >> ~/.profile
    echo 'export GOBIN="$GOPATH/bin"' >> ~/.profile
    echo 'export PATH="$GOBIN:$PATH"' >> ~/.profile
    source ~/.profile
    ```

<br>

- <b>Windows Users</b>

  ####

  It is possible to build and run the software on Windows. However, we did not test it on Windows completely.
  It may give you unexpected results, or it may require additional setup.

  An alternative option is to install a separate virtual Linux system using [VirtualBox](https://www.virtualbox.org/wiki/Downloads) or [VMware Workstation](https://www.vmware.com/ca/products/workstation-player/workstation-player-evaluation.html)

#

</details>

<details>
    <summary><b>Setup a Stratos-chain full-node</b></summary>

<br>

- <b>Create a user account <code>stratos</code>(optional)</b>

  ####

  To create a separated and more secure environment, it is recommended to create a separated user account `stratos` to run your node.

    ```shell
    sudo adduser stratos --home /home/stratos
    ```

  Once the user account `stratos` is created, switch and login the system using `stratos`. You will proceed with the following steps in context of that user.

<br>


- <b>Get release binary executable files</b>

  ####

  There are two ways to get the these binary executables. Please choose either of them based on your working system.
  ###

    - <b>Ubuntu 18.04+</b>

      ####

        - <b>Download binary executables</b>

          ####

          The following two binary executables `stchaincli` and `stchaind` have been built and ready to be downloaded directly.

          ```shell
            # Make sure we are inside the $HOME folder
            cd $HOME
            wget https://github.com/stratosnet/stratos-chain/releases/download/v0.6.2/stchaincli
            wget https://github.com/stratosnet/stratos-chain/releases/download/v0.6.2/stchaind
           ```

          > 💡 These binary executables are built for Ubuntu 18.04+ amd64. if you have other Linux kernels, please follow Step 1.2 to build your own binaries.
          >
          > For ease of use, we recommend saving these binary executables in your `$HOME` folder. If you are not sure what is your `$HOME` folder, in terminal, use `echo $HOME` to check. In the following instruction, we assume you have entered the `$HOME` folder(use `cd $HOME`)

            - <b>Check the granularity</b>

              #### 

              ```shell
              # Make sure we are inside the $HOME folder and check these two binary executables
              cd $HOME

              # Check granularity
              md5sum stchain*

              ## Expected output
              ## 4d22230e457c59431851a0970228a2da  stchaincli
              ## df8601ce7546dc8eafe0e721eabece4c  stchaind
              ```

            - <b>Add execute permission to these binary executables</b>

              ####

              ```shell
              # Make sure files can be executed
              chmod +x stchaincli
              chmod +x stchaind
              ```
            - <b>Add the binary executables to the search path</b>

              ####

              ```shell
              echo 'export PATH="$HOME:$PATH"' >> ~/.profile
              source ~/.profile
              ```
            <br>

    - <b>Compile the binary executables with source code</b>

      ####

      Before the following steps, please make sure you have `Go 1.16+` installed [link](https://golang.org/doc/install).

        - <b>Build the extracted source code</b>

          ```bash
          git clone https://github.com/stratosnet/stratos-chain.git
          cd stratos-chain
          git checkout v0.6.2
          make build
          ```

        The binary files `stchaincli` and `stchaind` can be found in `build` folder. Then, move these two binary files to `$HOME`

        ```shell
        mv build/stchaincli ./
        mv build/stchaind ./
        ```

        - <b>Install the binary executables to `$GOPATH/bin`</b>

        ```shell
        make install
        ```

        - <b>Move the binary executables into the `$HOME` folder</b>

          ####        

          ```shell
          mv build/stchaincli $HOME
          mv build/stchaind $HOME
          ```
          <br>


- <b>Get the genesis and configuration files</b>

  ####

    - <b>Initialize your node</b>

      ####

        ```bash
        # Make sure we are inside the home directory
        cd $HOME
      
        # Create folders and initialize the node
        ./stchaind init "<your_node_moniker>"
      
        # ignore the output since you need to download the genesis file 
        ```

      > 💡 You can choose any `your_node_moniker` you prefer. It will be saved in the `config.toml` under the `.stchaind/config/` directory.

    - <b>Download the `genesis.json` and `config.toml` files</b>

      ####        

      ```bash
      wget https://raw.githubusercontent.com/stratosnet/stratos-chain-testnet/main/genesis.json
      wget https://raw.githubusercontent.com/stratosnet/stratos-chain-testnet/main/config.toml
      ```

      > Tips: use the following command to install `wget` when needed
      >
      > ```shell
      > # Install wget
      > sudo apt install wget
      > ```

    - <b>Change `moniker` in the downloaded `config.toml` file</b>

      ####

      Please change your node moniker by modifying the `config.toml` file. Open the `$HOME/.stchaind/config/config.toml` file with an editor,
      at Line #16, there is a “moniker” field. Change it to any value you like. It’s your node name that will show on the network.

        ```bash
        # A custom human readable name for this node
        moniker = "<your_node_moniker>"
        ```

    - <b>Move the downloaded `config.toml` and `genesis.json` files to `$HOME/.stchaind/config/` folder. Replace if you already have these files.</b>

      ####

        ```bash
        mv config.toml $HOME/.stchaind/config/
        mv genesis.json $HOME/.stchaind/config/
        ```

#

</details>

<details>
    <summary><b>Directory Structure</b></summary>

<br>
When you finished the above steps, Your `$HOME` folder should include the following directories and files.

    ```
    .
    ├── ...
    ├── stchaincli
    ├── .stchaind
    │   ├── config
    │   │   ├── addrbook.json
    │   │   ├── app.toml
    │   │   ├── config.toml
    │   │   ├── genesis.json
    │   │   ├── node_key.json
    │   │   └── priv_validator_key.json
    │   └── data
    │       └── priv_validator_state.json 
    ├── stchaind
    ├── ...
    ```

> 💡 By default, the two binary executable files `stchaincli` and `stchaind` as well as the directory `.stchaind` have been saved or created in the `$HOME` folder. The `.stchaind` folder contains the node's configurations and data.

#

  </details>

<details>
    <summary><b>Run your Stratos-chain full-node</b></summary>

<br>

There are three ways to run your Stratos-chain full-node. Please choose ONE of them to start the node.

- <b>`stchaind start` command</b>

  ####

    ```shell
    # Make sure we are inside the home directory
    cd $HOME
    
    # run your node
    ./stchaind start
    
    # Use `Ctrl+c` to stop the node.
    ```

- <b>Run node in background</b>

  ####

    ```shell
    # Make sure we are inside the home directory
    cd $HOME
    
    # run your node in backend
    ./stchaind start 2>&1 >> chain.log & 
    ```
  Use an editor to check your node log at `chain.log`

  Use the following Linux Command to stop your node.
    ```shell
    pkill stchaind
    ```

- <b>Run node as a service</b>

  ####

  All below steps require root privileges

  ####

    - <b>Create the service file</b>

      ####

      Create the `/lib/systemd/system/stratos.service` file with the following content

      ```shell
      [Unit]
      Description=Stratos Chain Node
      After=network-online.target
  
      [Service]
      User=stratos
      ExecStart=/home/stratos/stchaind start --home=/home/stratos/.stchaind
      Restart=on-failure
      RestartSec=3
      LimitNOFILE=8192
  
      [Install]
      WantedBy=multi-user.target
      ```

      > 💡 In the [service] section
      > - `User` is your system login username
      > - `ExecStart` designates the absolute path to the binary executable `stchaind`
      > - `--home` is the absolute path to your node folder.
      > - We used the default values for these variables. If you use a different username, group or folder to hold your node data instead of the default values, please modify these values according to your situations. Make sure the above values are correct.

    - <b>Start your service</b>

      ####

      Once you have successfully created the service, you need to enable and start it by running

      ```shell
      systemctl daemon-reload
      systemctl enable stratos.service
      systemctl start stratos.service
      ```
  ###

    - <b>Service operations</b>

      ###

        - <b>Check the service status</b>

          ####

          ```shell
          systemctl status stratos.service
          ```
        - <b>Check service log</b>

          ####

          ```shell
          journalctl -u stratos.service -f 
      
          # exit with ctrl+c
          ```

        - <b>Stop the service</b>

          ####

          ```shell
          systemctl stop stratos.service
          ```
  #

    </details>


<details>
    <summary><b>Check node status</b></summary>

<br>

Once you start your full-node, it will connect to the peers and start syncing. You can check the status of the node by running the following command

```shell
# Check the status of the node
./stchaincli status

# Or
curl localhost:26657/status
```

The output will be similar to

```shell
./stchaincli status --chain-id=tropos-1
    {
      "node_info": {
        "protocol_version": {
          "p2p": "7",
          "block": "10",
          "app": "0"
        },
        "id": "e196bf5b3e3d583b48e214cf683b7763686187c8",
        "listen_addr": "tcp://0.0.0.0:26656",
        "network": "tropos-1",
        "version": "0.33.9",
        "channels": "4020212223303800",
        "moniker": "node0",
        "other": {
          "tx_index": "on",
          "rpc_address": "tcp://127.0.0.1:26657"
        }
      },
      "sync_info": {
        "latest_block_hash": "8CA3467E3BF22E17A1649BBA30AC27BC133F7C4E5E085FDEEAAA06D91F2C8A64",
        "latest_app_hash": "7554B2BF2D51F090109EA1DAB447E44EB43984CC2AE1E7A949A00363BDF148C7",
        "latest_block_height": "3898",
        "latest_block_time": "2021-07-24T04:08:54.426398218Z",
        "earliest_block_hash": "8B0BB90BAFA8FC9478782C4CFB71E4A7064E1ACF0AA01D5454716BCC41774761",
        "earliest_app_hash": "",
        "earliest_block_height": "1",
        "earliest_block_time": "2021-06-30T15:20:12.852765697Z",
        "catching_up": false
      },
      "validator_info": {
        "address": "8768780A615692B07081314B502B3C18340244EB",
        "pub_key": {
          "type": "tendermint/PubKeyEd25519",
          "value": "hN3zeGx6LkZcq9lKL+YlakpZLPfGHLPJo2SgrQgDFcs="
        },
        "voting_power": "100"
      }
    }
```

If the `catching_up` value is `false` under the `sync_info` section, it means that you are fully synced.
If it is `true`, it means your node is still syncing.

#

</details>


<details>
    <summary><b>Setup a wallet and faucet</b></summary>

<br>

Once the node finishes catch-up, you are ready to operate your node for various transactions(tx) and queries.

> 💡 By default, the following commands are operated in the node folder(`$HOME`) directory.


- <b>Create a wallet account</b>

  ####

  In order to hold the tokens that you will later delegate to your validator node, or pay staking for your SDS resource node, first you need to create a local wallet account.

  ###

    - <b>Create a new wallet account</b>

      ####

      To create a new wallet account, type the following command

      ```shell
      ./stchaincli keys add <your wallet name> --hd-path="m/44'/606'/0'/0/0" --keyring-backend=<keyring's backend>
      ```

      > 💡 In the testing phase, the `keyring's backend` is `test`, i.e., `--keyring-backend=test`
      >
      > Please select a wallet name that you will easily remember. This name will be used all over the places inside other commands later.

      After creating a new local wallet account, you will get its `address` and `pubkey`.

      In addition, you will have a secret recovery phrase(mnemonic phrase) which can be used to recover an existing wallet account and should be kept secret.

      ###

      <details>
          <summary><b>Example</b></summary>

      ```shell
      ./stchaincli keys add myWallet --hd-path="m/44'/606'/0'/0/0" --keyring-backend=test
    
      - name: myWallet
        type: local
        address: st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar
        pubkey: stpub1addwnpepqdwas23dllhf73ds20fh6kp3zrk3s27xuux8nqfa7qmjq0aym7c3x53pm25
        mnemonic: ""
        threshold: 0
        pubkeys: []
    
    
      **Important** write this mnemonic phrase in a safe place.
      It is the only way to recover your account if you ever forget your password.
    
      enjoy mimic balcony sauce hard sentence breeze viable file wrong foil fork cannon liar fragile feature smooth age hobby warfare phone seminar concert people
      ```

      </details>  

      ###

    - <b>Recover an existing wallet account</b>

      ####

      If you already have a Stratos wallet account, you can recover it by typing the following command

      ```shell
      ./stchaincli keys add <your wallet name> --recover --hd-path="m/44'/606'/0'/0/0" --keyring-backend=<keyring's backend> 
      ```
      > 💡 In the testing phase, `--keyring-backend=test`

      <details>
          <summary><b>Example</b></summary>

      ```shell
      ./stchaincli keys add myWallet1 --recover --hd-path="m/44'/606'/0'/0/0" --keyring-backend=test  
      > Enter your bip39 mnemonic
      enjoy mimic balcony sauce hard sentence breeze viable file wrong foil fork cannon liar fragile feature smooth age hobby warfare phone seminar concert people

      - name: myWallet1
        type: local
        address: st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar
        pubkey: stpub1addwnpepqdwas23dllhf73ds20fh6kp3zrk3s27xuux8nqfa7qmjq0aym7c3x53pm25
        mnemonic: ""
        threshold: 0
        pubkeys: []
      ```

        </details>

      ###

- <b>Check your local wallet accounts</b>

  ####

  There are two ways to check your local wallets

  ####

    - <b>Check all local wallet accounts</b>

      ####

       ```shell
       ./stchaincli keys list --keyring-backend=<keyring's backend> 
       ```
       <details>
           <summary><b>Example</b></summary>

       ```shell
       ./stchaincli keys list --keyring-backend=test
       - name: myWallet1
         type: local
         address: st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar
         pubkey: stpub1addwnpepqdwas23dllhf73ds20fh6kp3zrk3s27xuux8nqfa7qmjq0aym7c3x53pm25
         mnemonic: ""
         threshold: 0
         pubkeys: []
       - name: user0
         type: local
         address: st1esvz67n3vsu2rc009ad4wmnrwqchr9yta9j7un
         pubkey: stpub1addwnpepq2rm0w8m3dpdpdazztgmld6gmyjdlq2mchwaw0vu9umjxvlngq47z5fg3vw
         mnemonic: ""
         threshold: 0
         pubkeys: []
       - name: user1
         type: local
         address: st1wss5jxtcd77z8258kzx0rehjy70g0kk9vqp0t6
         pubkey: stpub1addwnpepqv0a4tzmzazx6vwg27pkv4q9mr5807uetpxer3mxf03u88swzun66c3gzd2
         mnemonic: ""
         threshold: 0
         pubkeys: []
       ```
      </details>

      ###

    - <b>Check a specific local wallet account</b>

      ####

      ```shell
      ./stchaincli keys show <your wallet name> --keyring-backend=<keyring's backend> 
      ```

      <details>
      <summary><b>Example</b></summary>

      ```shell
      ./stchaincli keys show myWallet1 --keyring-backend=test
      - name: myWallet1
      type: local
      address: st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar
      pubkey: stpub1addwnpepqdwas23dllhf73ds20fh6kp3zrk3s27xuux8nqfa7qmjq0aym7c3x53pm25
      mnemonic: ""
      threshold: 0
      pubkeys: []
      ```

      </details>

      <br>


- <b>Check node directory</b>

  ####

  After the above `keys add` command executed, a `.stchaincli` folder will be created under your node folder(`$HOME`), which contains your wallets' information with their addresses. The `.stchaincli` folder looks like

    ```shell
    .
    └── keyring-test-cosmos
        ├── myWallet1.info
        ├── st1esvz67n3vsu2rc009ad4wmnrwqchr9yta9j7un.address
        ├── st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar.address
        ├── st1wss5jxtcd77z8258kzx0rehjy70g0kk9vqp0t6.address
        ├── user0.info
        └── user1.info
    ```

  <br>


- <b>Faucet</b>

  ####

  Faucet will be available at https://faucet-tropos.thestratos.org/ to get test tokens into your wallet.

    ```shell
    curl -X POST https://faucet-tropos.thestratos.org/faucet/<your wallet address>
    ```
  > 💡
  > * 1 stos = 1,000,000,000 ustos
  > * Faucet will send a certain amount of tokens(ustos) to the given wallet address
  > * Maximum 3 faucet requests to arbitrary wallet address from a single IP within an hour
  > * Maximum 1 faucet request to a fixed wallet address within an hour


###


- <b>Check wallet account balance</b>

  ####

  You can query your wallet balance using this command
    ```shell
    ./stchaincli query account <your wallet address>
    ```

    <details>
    <summary><b>Example</b></summary>

    ```shell
    ./stchaincli query account st1esvz67n3vsu2rc009ad4wmnrwqchr9yta9j7un
    |
    address: st1esvz67n3vsu2rc009ad4wmnrwqchr9yta9j7un
    coins:
    - denom: ustos
    amount: "989500000000000"
    - denom: utros
    amount: "990000000000000"
    public_key: stpub1addwnpepq2rm0w8m3dpdpdazztgmld6gmyjdlq2mchwaw0vu9umjxvlngq47z5fg3vw
    account_number: 0
    sequence: 1
    ```

    </details>

  ###

- <b>Try your first tx - `send`</b>

  ####

  This tx command will send an amount of tokens from one wallet address to another

    ```shell
    ./stchaincli tx send <from address> <to address> <amount> --keyring-backend=<keyring's backend> --chain-id=<current chain-id>
    ```
  > 💡
  > * The current `chain-id` can be found on the [`Stratos Explorer`](https://explorer-tropos.thestratos.org/) right next to the search bar at the top of the page.
  > * In the testing phase, `--keyring-backend=test`
  > * Make sure your `from address` wallet has enough tokens
  > * Please wait for around 7 seconds for block generation after a transaction.

  <details>
    <summary><b>Example</b></summary>

  ####

  Let us assume:

    * `from address`: st1esvz67n3vsu2rc009ad4wmnrwqchr9yta9j7un

    * `to address`: st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar

    * `amount`: 1000000000ustos

      ```shell
      ./stchaincli tx send st1esvz67n3vsu2rc009ad4wmnrwqchr9yta9j7un st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar 1000000000ustos --keyring-backend=test --chain-id=test-chain --gas=auto
      gas estimate: 342976
      {"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"342976"},"msgs":[{"type":"cosmos-sdk/MsgSend","value":{"from_address":"st1esvz67n3vsu2rc009ad4wmnrwqchr9yta9j7un","to_address":"st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar","amount":[{"denom":"ustos","amount":"1000000000"}]}}],"memo":""}
      
      confirm transaction before signing and broadcasting [y/N]: y
      height: 0
      txhash: 29A6A9C447769D4EEDF55FD0EED05DCBCA8096C40C229FE007DAB7543D98AB2A
      codespace: ""
      code: 0
      data: ""
      rawlog: '[]'
      logs: []
      info: ""
      gaswanted: 0
      gasused: 0
      tx: null
      timestamp: ""
      ```

      Check the `to address` wallet balance again to see if it receives the same amount of tokens
      ```shell
      ./stchaincli query account st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar
      |
        address: st1wf4640x09xcpyd4j83gg4mgctrxfp0j53uecar
        coins:
        - denom: ustos
          amount: "1000000000"
        public_key: ""
        account_number: 16
        sequence: 0
      ```

    </details>
# 

</details>


🔗 <b>[How to become a validator](https://github.com/stratosnet/stratos-chain/wiki/How-to-Become-a-Validator)</b>


</blockquote></details>

<br>

<details>
    <summary><b>Setup and Run a SDS Resource Node</b></summary><blockquote>

<br>

The Stratos Decentralized Storage (SDS) network is a scalable, reliable, self-balancing elastic acceleration network. We can simply take it as a decentralized file system suitable for running on general-purpose hardware.

SDS is composed of many Resource Nodes that store data, and a few Meta Nodes that coordinate with each other.

Node that provides their resource(disk/bandwidth/computation power) for SDS is called Resource Node.

###

<details>
    <summary><b>Requirements</b></summary>

<br>

Unlike other projects, Stratos does not require expensive GPUs and high wattage power supplies, but the node needs to provide enough bandwidth and storage capacity to ensure the traffic on the node can reach the reward requirements.

####

- <b>Recommended Hardware</b>

    * CPU           i5 (4 cores)
    * RAM           16GB
    * Hard disk     2TB
    * Bandwidth     100M

####

- <b>Software(tested version)</b>

    * Ubuntu 18.04+
    * Go 1.16+ linux/amd64

###

</details>


<details>
    <summary><b>Keywords</b></summary>
<br>

There are some keywords that are widely used in SDS. We describe them as

* `resource node`(`PP` node): Node that participates in the Stratos Resource Network by providing their disk/bandwidth/computation power to earn rewards in the Proof-of-Traffic(PoT) model.

* `meta node`(`indexing node` or `SP` nodes): Node that manages the tasks in the Resource Network between resource nodes, including indexing all content, auditing the traffic report and communicating between Resource Network and Stratos-chain through a relay mechanism.

* `active resource node`: A resource node that has been activated by depositing to the Stratos-chain and registering to a meta node. It is ready to receive tasks assigned by the meta node.

* `suspended resource node`: A resource node that has not satisfied the performance KPI evaluation criteria and is suspended from receiving further tasks from the meta node.

* `traffic`: The data volume evaluated in the Resource Network. The incentive for all participants in the Stratos Ecosystem is based on traffic.

* `STOS`(Stratos Tokens): The native token facilitating value circulation in Stratos Ecosystem.

* `ozone`(oz): The traffic unit used in Stratos Ecosystem.

* `epoch`: The Proof-of-Traffic evaluation periodic window. The traffic for the Resource Network is evaluated at the end of each epoch.

* `value network`: The Stratos-chain, the network that circulates all values in the Stratos Ecosystem.

#

</details>

<details>
    <summary><b>Setup Environment</b></summary>

<br>

In order to run a SDS resource node, you need to build SDS source code which requires `Go 1.16+`, `git`, `curl` and `make` installed.
If you have installed them previously, just skip this section. Otherwise, please install them as the following

This process depends on your operating system.

- <b>Linux Users</b>

  #### 

  The following example is based on Ubuntu 18.04+ 64-bit(Debian) and assumes you are using a terminal environment by default.
  Please run the equivalent commands if you are running other Linux distributions.

    ```shell
    # Update the system
    sudo apt update
    sudo apt upgrade
        
    # Install git, snap and make(you can also install them separately as your needs)
    sudo apt install git build-essential curl snapd --yes
        
    # Install Go 1.16+ with Snap and export environment variables(You can also install Go 1.16+ in your way)
    sudo snap install go --classic
    echo 'export GOPATH="$HOME/go"' >> ~/.profile
    echo 'export GOBIN="$GOPATH/bin"' >> ~/.profile
    echo 'export PATH="$GOBIN:$PATH"' >> ~/.profile
    source ~/.profile
    ```

<br>


- <b>MacOS Users</b>

  ####

  To install the required build tools, you can easily [install Xcode from the Mac App Store](https://apps.apple.com/hk/app/xcode/id497799835?l=en&mt=12)

  The best practice to install Go is to use [Homebrew](https://brew.sh/)

    ```shell
    # Install software using Homebrew
    brew install go git curl
    
    # Export environment variables
    echo 'export GOPATH="$HOME/go"' >> ~/.profile
    echo 'export GOBIN="$GOPATH/bin"' >> ~/.profile
    echo 'export PATH="$GOBIN:$PATH"' >> ~/.profile
    source ~/.profile
    ```

<br>

- <b>Windows Users</b>

  ####

  It is possible to build and run the software on Windows. However, we did not test it on Windows completely.
  It may give you unexpected results, or it may require additional setup.

  An alternative option is to install a separate virtual Linux system using [VirtualBox](https://www.virtualbox.org/wiki/Downloads) or [VMware Workstation](https://www.vmware.com/ca/products/workstation-player/workstation-player-evaluation.html)

#

</details>


<details>
    <summary><b>Setup a SDS resource node</b></summary>

<br>

- <b>Compile the binary executables with source code</b>

  ####

  Before the following steps, please make sure you have `Go 1.16+` installed ([link](https://golang.org/doc/install)).

    ```shell
    git clone https://github.com/stratosnet/sds.git
    cd sds
    git checkout v0.5.0
    make build
    ```
  Then you will find the binary executable `ppd` under the folder `target`

  ###

- <b>Installing the binary executable</b>

  ####

  The binary can be installed to the default `$GOPATH/bin` folder by running:

  ```shell
  make install
  ```
  The binary should then be runnable from any folder if you have set up `go env` properly.

  #
  </details>

<details>
    <summary><b>Create a SDS resource node</b></summary>

###

- <b>Creating a root directory</b>

  ####

  To start a resource node, you need to be in a directory dedicated to your resource node.
  Create a new directory, or go to the root directory of your existing node.
  In the following instruction, we assume you have entered the root directory of the resource node.

    ```shell
    # create a new folder 
    mkdir rsnode
    # Make sure we are inside the root directory of the resource node
    cd rsnode
    ```

  ###

- <b>Configuring SDS resource node</b>

  ####

  Next, you need to generate the configuration file and its accounts of this resource node. The command `ppd config` will help you to generate necessary configurations.
  ####

    - <b>Generate/Recover local wallet</b>
      ###

      The `ppd config` command consists of several flags or subcommand. Let take a look at its general definition using `ppd config -h`.

      ```shell
      ppd config -h
      
      create default configuration file
    
      Usage:
        ppd config [flags]
        ppd config [command]
    
      Available Commands:
        accounts    create accounts for the node
    
      Flags:
        -p, --create-p2p-key   create p2p key with config file, need interactive input
        -w, --create-wallet    create wallet with config file, need interactive input
        -h, --help             help for config
    
      Global Flags:
        -c, --config string   configuration file path  (default "./configs/config.yaml")
        -r, --home string     path for the node (default "<root directory of your resource node>")

      Use "ppd config [command] --help" for more information about a command.
      ```

      If you already have an existing wallet account, you can use the same one here by entering its mnemonic phrase.
      Otherwise, you can generate a new wallet account.

      There are two ways to get the configuration file and its accounts of this resource node.

      ###

        - Option 1: Using <b><code>ppd config -w -p</code></b> command
          > 💡 This command provides an interactive way to communicate with SDS and makes it possible to create the same wallet account for multiple resource nodes.
          >
          > When asking `input bip39 mnemonic`,
          >
          >> Inputing your mnemonic -> recovering an existing wallet account;
          >>
          >> keeping it blank -> generating a new wallet account
          >
          > Please refer to the following examples

          ```shell
          # Make sure we are inside the root directory of the resource node
          cd rsnode
      
          # to create config with interactive key creation
          ppd config -w -p
          ```

            <details>
                <summary><b>Example(recovering an existing wallet account)</b></summary>

          ####    
          You will get the same wallet account as your existing one

          ```shell
          # Make sure we are inside the root directory of the resource node
          cd rsnode
          
          ppd config -w -p

          [INFO]2022/02/22 11:25:19 setting.go:125: The config at location /home/hong/stratos/sds0113/sds/rsnode2/configs/config.yaml does not exist
          generating default config file
          [INFO]2022/02/22 11:25:19 node.go:67: No P2P key specified in config. Attempting to create one...
          Enter password:               # enter your P2P key password
          Enter password again:
          [INFO]2022/02/22 11:25:21 setting.go:251: finished changing configuration file  P2PAddress:  stsdsp2p1arpvg0wthng0yty06ay0uup3vw7k3upm586few
          No wallet key specified in config. Attempting to create one...
          Enter wallet nickname: wallet1            # enter your wallet nickname
          Enter password:                           # enter your wallet key password
          Enter password again:
          
          # Inputting the mnemonic phrase here will recovering an existing wallet account(mnemonic will not show on the screen). 
          input bip39 mnemonic (leave blank to generate a new one)   # It is better to use copy and paste for inputting. 
          input hd-path for the account, default: "m/44'/606'/0'/0/0" :      # Make sure to use the default hd-path
          [INFO] 2022/02/22 11:25:34 setting.go:251: finished changing configuration file  WalletAddress:  st10t5chdnhx6myggwwhfq7q39hnjhzapau9yy6tv
          save wallet password to config file: Y(es)/N(o): Y        # please input Y or Yes
          save the mnemonic phase properly for future recover:
          =======================================================================  
          climb work able lock find blind fire cement exotic outdoor eyebrow panther repeat veteran prosper speak identify wolf mind decorate genre arctic bean gauge
          =======================================================================
          ```

          </details>

          <details>
                <summary><b>Example(creating a new wallet account)</b></summary>

          ####
          You will get a new wallet account

          ```shell
          # Make sure we are inside the root directory of the resource node
          cd rsnode
          
          ppd config -w -p
          [INFO]2022/02/14 10:19:09 setting.go:122: The config at location ./configs/config.yaml does not exist
          generating default config file
          [INFO]2022/02/14 10:19:09 node.go:67: No P2P key specified in config. Attempting to create one...
          Enter password:                           # enter your P2P key password
          Enter password again:
          [INFO]2022/02/14 10:19:29 setting.go:245: finished changing configuration file  P2PAddress:  stsdsp2p1k70qsfx70s2vkyn737hu3yj50ghrn5yz53dzwx
          No wallet key specified in config. Attempting to create one...
          Enter wallet nickname: wallet2            # enter your wallet nickname
          Enter password:                           # enter your wallet key password
          Enter password again:
       
          # Leaving the following blank will generate a new wallet account automatically.
          input bip39 mnemonic (leave blank to generate a new one)  
          generated mnemonic is :  
          =======================================================================  
          interest liberty thrive maple trip fringe nurse deal fresh sport cool hip gate indoor brown mansion what table three wise design master warm apple
          =======================================================================

          input hd-path for the account, default: "m/44'/606'/0'/0/0" :           # Make sure to use the default hd-path
          [INFO]2022/02/14 10:19:48 setting.go:245: finished changing configuration file  WalletAddress:  st1cmu0e9qlypg6j2ck8v5gfty6sxj2jszz84h8gf
          save wallet password to config file: Y(es)/N(o): Y                      # please input Y or Yes
          save the mnemonic phase properly for future recover:
          =======================================================================  
          interest liberty thrive maple trip fringe nurse deal fresh sport cool hip gate indoor brown mansion what table three wise design master warm apple
          =======================================================================
          ```

          </details>

          ###

        - Option 2: Using <b>`ppd config`</b> and <b>`ppd config accounts -n <Wallet-Name> -p <Wallet-Password> -s`</b> commands

          `ppd config`: generating a default config file

          `ppd config accounts  -n <Wallet-Name> -p <Wallet-Password> -s`: adding wallet-name and password to the resource node, then save to configurations to`./configs/config.yaml`

          ```shell
          # Make sure we are inside the root directory of the resource node
          cd rsnode
      
          # to create config without interactive key creation
          ppd config
          
          # to create wallet key and p2p key
          ppd config accounts -n <Wallet-Name> -p <Wallet-Password> -s
          ```

            <details>
                <summary><b>Example</b></summary>

          ```shell
          ppd config
          [INFO]2022/02/14 12:27:36 setting.go:122: The config at location ./configs/config.yaml does not exist
          generating default config file

          ppd config accounts  -n wallet2 -p 123 -s
          generating new p2p key
          [INFO]2022/02/14 12:38:17 setting.go:245: finished changing configuration file  P2PAddress:  stsdsp2p10kxlukmq8a50erv8f5s3mfx8endrrnnseeljlq
          generated mnemonic is :  
          =======================================================================  
          climb work able lock find blind fire cement exotic outdoor eyebrow panther repeat veteran prosper speak identify wolf mind decorate genre arctic bean gauge
          =======================================================================
          ```

          </details>

      ###

    - <b>Directory structure</b>

      ####

      After the above command executed successfully, Your `rsnode` folder should include directories and files similar to the following.

        ```shell
        .
        ├── accounts
        │   ├── st1zqs0dgctktdpr2rt4t2qt72lgxvxweufa42m9f.json
        │   └── stsdsp2p1luy4zsjgr02ee9y50mzaddhd7vwh8jglwxj6k7.json
        ├── configs
        │   └── config.yaml
        └── tmp
            └── logs
                └── stdout.log
        ```

      > `accounts` folder keeps important account info, including the `Wallet Address`(starting with `st1`) and `P2P Address`(starting with `stsdsp2p1`) of your SDS resource node.
      >
      > `configs` folder includes all configurations for this SDS resource node. User may need to modify `configs/config.yaml` file to adapt to specific requirements for the Tropos Incentive Testnet
      >
      > `tmp` folder is hols the logs and outputs.

    <br>

    - <b>Configuration Modification</b>

      ####

      You will need to edit a few lines in `configs/config.yaml` to specify the blockchain you want to connect to.

        - <b>Connect to the Stratos-chain testnet</b>

          ####

          Please make the following changes:

          ```shell
          StratosChainUrl: https://rest-tropos.thestratos.org:443
          ```
          > 💡 <b>You can also configure it to the rest server of your own Stratos-chain full-node. Please refer to [rest-server](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaincli%60-Commands(Part1)#rest-server) document for more details</b>.

          <br>

        - <b>Designate the indexing node list</b>

          ####

          ```shell
          SPList:
          - P2PAddress: ""
            P2PPublicKey: ""
            NetworkAddress: 13.58.35.167:8888
          ```
      <br>

        - <b>Change the value of `ChainId`</b>

          ####

          The value of `ChainId` is visible on [`Stratos Explorer`](https://explorer-tropos.thestratos.org/) right next to the search bar at the top of the page.
          Currently, for the Tropos Incentive Testnet, set `ChainId` as:

          ```shell
           ChainId: tropos-1
          ```
          <br>

        - <b>Set the value of `NetworkAddress`</b>

          ####

          Finally, make sure to set the `NetworkAddress` to your public IP address and port.
          If your resource node is behind a router, you probably need to configure port forwarding on the router, like

            ```shell
            # if your node is behind a router, you probably need to configure port forwarding on the router
            Port: 18081
            NetworkAddress: <your node external ip> 
            ```
          > 💡 It is not the SPList's indexing node NetworkAddress

  ##

</details>

<details> 
    <summary><b>Run a SDS resource node</b></summary>

<br>

- <b>Acquiring test STOS tokens(`faucet`)</b>

  ####

  Before manipulating your resource node, you need to acquire some STOS tokens.
  You can get test tokens through the faucet API

  ```shell
  curl -X POST https://faucet-tropos.thestratos.org/faucet/WALLET_ADDRESS
  ```

    <br>

- <b>Starting SDS resource node</b>

  ####

  After set up configuration properly, filled your wallet with some tokens, you can finally start your resource node.

    - <b>Start resource node</b>

      ####

      It will start the resource node as a daemon in background without interactivity.

      ```shell
      # Make sure we are inside the root directory of the resource node
      cd rsnode
      # start the resource node
      ppd start
      ```
    <br>

    - <b>Interact with resource node</b>

      ####

      In order to interact with the resource node, you need to open A NEW COMMAND-LINE TERMINAL, and enter the root directory of the same resource node.
      Then, use `ppd terminal` command to start the interaction.

      ```shell
      # Open a new command-line terminal
      # Make sure we are inside the root directory of the resource node
      cd rsnode
      # Interact with resource node through a set of "ppd terminal" subcommands
      ppd terminal
      ```
      > 💡 `ppd terminal` needs to be executed in A NEW COMMAND-LINE TERMINAL(let call as `ppd terminal` command-line terminal).
      >
      > All `ppd terminal` [subcommands](https://github.com/stratosnet/sds/wiki/%60ppd-terminal%60--subcommands) should be executed in this new command-line terminal.

  ##

  </details>


<details>
    <summary><b>Start mining</b></summary>

###

Hereafter, we will use a set of `ppd terminal` [subcommands](https://github.com/stratosnet/sds/wiki/%60ppd-terminal%60--subcommands) to communicate with the resource node, which should be executed following the `ppd terminal` command in the new command-line terminal.


- <b>Registering the resource node to a meta node</b>

  ####

  The resource node(PP) should register to a meta node(SP) before doing anything else.
  Following the `ppd terminal` command, input one of the two following identical subcommands

    ```shell
    rp
    
    #or
    registerpeer
    ```

- <b>Activating the resource node by staking</b>

  ####

  Next, activate your resource node using the following subcommand

    ```shell
    activate <stakingAmount> <feeAmount> <gasAmount>
    ```
  > `stakingAmount` is the amount of uSTOS you want to stake for traffic mining. A basic amount would be 1000000000.
  >
  > `feeAmount` is the amount of uSTOS to pay as a fee for the activation transaction. 10000 would work. it will use default number if not provide.
  >
  > `gasAmount` is the amount of gas to pay for the activation transaction. 1000000 would be a safe number. it will use default number if not provide.

  Example:
    ```shell
    activate 1000000000 10000 1000000
    ```

- <b>Starting to mine</b>

  Use this subcommand to start mining. The resource node will start acting as an active resource node, receiving tasks from meta nodes and gaining mining rewards.
    ```shell
    startmining
    ```
  You can exit the `ppd terminal` command-line terminal by typing `exit` and leave the `ppd start` terminal to run the node in background.

##

</details>


<details>
    <summary><b>Use <code>ppd terminal</code> subcommands</b></summary>

<br>

Once an active resource node is running, you can try various `ppd terminal` subcommands to operate this resource node.

Here we introduce a few of these `ppd terminal` subcommands in brief that you can try in the `ppd terminal` command-line terminal.

###

- <b>Purchase `ozone`</b>

  ####

  Ozone is the unit of traffic used by SDS. Operations involving network traffic require `ozone` to be executed.
  You can purchase ozone with the following command

    ```shell
    prepay <purchaseAmount> <feeAmount> <gasAmount>
    ```
  > `purchaseAmount` is the amount of uSTOS you want to spend to purchase ozone.
  >
  > The other two parameters are the same as above.

###


- <b>Create a new wallet, input password after prompt</b>
  > 💡 execution of this command will rewrite the existing wallet configuration in `configs/config.yml` imported with `ppd config -w -p` command.
  ###

    ```shell
    newwallet <walletName> 
    ```

###

- <b>Upload a file</b>

  ###

    ```shell
    put FILE_PATH
    ```

###

- <b>Upload a media file for streaming</b>

  ###

  Streaming is the continuous transmission of audio or video files(media files) from a server to a client.
  In order to upload a streaming file, first you need to install a tool `ffmpeg` for transcoding multimedia files.

  In Linux Terminal:

    ```shell
    sudo apt update
    sudo apt install ffmpeg
    
    # use ffmpeg -version to check its version
    ffmpeg -version
    ```
  In MacOS Terminal:

    ```shell
    brew update
    brew install ffmpeg
    ```

  ###
  Then, back to the `ppd terminal` command-line terminal, use `putstream` command to upload a media file

    ```shell
    putstream FILE_PATH
    ```

  > `FILE_PATH` is the absolute path of the file to be uploaded, or a relative path starting from the root directory of the resource node.

###

- <b>List all uploaded files</b>

  ####

    ```shell
    list
    ```
###

- <b>Query a specific uploaded file by name</b>

  ####

    ```shell
    list FILE_NAME
    ```
###

- <b>Download an uploaded file</b>

  ####

    ```shell
    get sdm://WALLET_ADDRESS/FILE_HASH
    ```
  > 💡 Every file uploaded to SDS is attributed with a unique file hash.
  >
  > You can view the file hash for each of your files when your `list` your uploaded files.
  >
  > The downloaded file will be saved into `download` folder by default under the root directory of the SDS resource node, like

  ```shell
    .
    ├── accounts
    │   ├── st1q26pj0hs7xf6s2l3mshlf2wyfl5282p68hjfm2.json
    │   └── stsdsp2p1dgwea3fxl22pleuuzfwg4ys7m6ur7j62fjlvck.json
    ├── configs
    │   └── config.yaml
    ├── download
    │   └── README.md     # downloaded file
    ├── peers
    │   └── pp-list
    └── tmp
        └── logs
  ```

###

- <b>Delete an uploaded file</b>

  ####

    ```shell
    delete FILE_HASH
    ```

###

- <b>Share(public) an uploaded file</b>

  ####

    ```shell
    sharefile FILE_HASH EXPIRY_TIME PRIVATE
    ```

  > `EXPIRY_TIME` is the unix timestamp where the file share expires. Put `0` for unlimited time.
  >
  > `PRIVATE` is whether the file share should be protected by a password. Put `0` for no password, and `1` for a password.

####

- <b>List All Shared Files</b>

  ####

    ```shell
    allshare
    ```
####

- <b>Download a shared file</b>

  ####

    ```shell
    getsharefile SHARE_LINK PASSWORD
    ```
  > Leave the `PASSWORD` blank if it's a public shared file.
  >
  > `SHARE_LINK` could be found when your use `allshare` to list all available shared files

###

- <b>Cancel file share</b>

  ####

    ```shell
    cancelshare SHARE_ID
    ```
  > `SHARE_ID` could be found when your use `allshare` to list all available shared files

###

- <b>View resource utilization</b>

  ####

    ```shell
    # show the resource utilization monitor
    monitor
    
    # hide the resource utilization monitor
    stopmonitor
    ```
###

- <b>Update stake of active resource node</b>

  ####

    ```shell
    updateStake <stakeDelta> <fee> <gas> <isIncrStake> 
    ```
  > `stakeDelta` is the absolute amount of difference between the original and the updated stake. It should be a positive integer, in the unit of `ustos`.
  >
  > `isIncrStake` is a flag with `0` for decreasing the original stake and `1` for increasing the original stake.
  >
  > The other two parameters are the same as above.

  Example:
    ```shell
    updateStake 1000000000 10000 1000000 1
    ```
  The above command will increase 1000000000 ustos to stake, use 10000 ustos for tx fee and 1000000 ustos for tx gas.

</details>

<details>
    <summary><b>Check resource node status and PoT rewards</b></summary>

  ###

There are a set of Restful APIs to check resource node status and Proof of Traffic(PoT) rewards. 
You can input the following APIs in an explorer directly. We list some of them here and more details as well as examples can be found in [Stratos Chain REST APIs](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-REST-APIs)

- Check node registration status(`register` module)
    ####

  - <b>Query total staking state of all registered resource nodes and indexing nodes</b>

    ####

      ```shell
      https://rest-tropos.thestratos.org/register/staking
      ```    
    ####

  - <b>Query params of `register` module</b>

    ####

      ```shell
      https://rest-tropos.thestratos.org/register/params
      ```    
    ####

  - <b>Get all staking info of a specific owner</b>

    ####

      ```shell
      https://rest-tropos.thestratos.org/register/staking/owner/<owner wallet address>
      ```    
    ###

- Check PoT rewards(`PoT` module)
    ####

  - <b>Query PoT rewards of a wallet_address at a specific epoch</b>

    ####

      ```shell
      https://rest-tropos.thestratos.org/pot/rewards/epoch/<epoch number>?wallet_address=<wallet address>
      ```    
    ####

  - <b>Query current Pot rewards of a wallet_address</b>

    ####

      ```shell
      https://rest-tropos.thestratos.org/pot/rewards/wallet/<wallet address>
      ```  
      ####

- Check SDS `prepay` and `Ozone`(`SDS` module)
  ####

    - <b>Get a simulated prepay result</b>

      ####

        ```shell
        https://rest-tropos.thestratos.org/sds/simulatePrepay/<amount of `ustos` to prepay>
        ```    
      ####   

    - <b>Get current uozPrice</b>

      ####

      ```shell
      https://rest-tropos.thestratos.org/sds/uozPrice
      ```    
      #### 

    - <b>Get current uozSupply</b>

      ####

      ```shell
      https://rest-tropos.thestratos.org/sds/uozSupply
      ```    
      #### 

<br>

</details>

#

</blockquote></details>

<br>

<details>
    <summary><b>Reference Information</b></summary><blockquote>

<br>

<details>
    <summary><b><code>Stratos-chain</code> Command List</b></summary>

<br>

* ['stchaincli' Commands(Part1)](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaincli%60-Commands(Part1))

* [stchaincli' Commands(Part2)](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaincli%60-Commands(Part2))

* ['stchaind' Commands](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands)

* [REST APIs](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-REST-APIs)

* [How to become a validator](https://github.com/stratosnet/stratos-chain/wiki/How-to-Become-a-Validator)

</details>

<br>

<details>
    <summary><b><code>SDS</code> Command List</b></summary>


<br>

* [`ppd terminal` subcommands](https://github.com/stratosnet/sds/wiki/%60ppd-terminal%60--subcommands)

</details>

<br>

<details>
    <summary><b><code>Stratos-chain</code> Explorers</b></summary>

<br>

* [Stratos Explorer](https://explorer-tropos.thestratos.org/)


</details>

</blockquote></details>

<br>

<details>
    <summary><b>Technical Support</b></summary><blockquote>

<br>

* [Discord](https://discord.com/channels/799573145019219968/799573146020741162)


</blockquote></details>

<br>

# Upgrade-from-Tropos1-to-Tropos2

<details>
    <summary><b>Reason to Upgrade Software</b></summary><blockquote>

###

We fixed an issue on the Proof-of-Traffic calculation on the chain code. Therefore, we made a [proposal #3](https://explorer-tropos.thestratos.org/proposals) to upgrade the software from `v0.6.1` to version `v0.6.2`
after height `152200` and updated the `chain-id` from `tropos-1` to `tropos-2` accordingly. When the blockchain reaches the height, your node will stop automatically.

For Stratos-chain full-node operator, you need to update the binary and restart your full-node with the new updated genesis file.

For SDS node operator, you may need to change the line `ChainId: tropos-1` to `ChainId: tropos-2` in the `configs/config.yaml` file under your resource node directory. 
The Stratos-chain related functionalities may be unavailable during the blockchain downtime.

</blockquote></details>

<br>

<details>
    <summary><b>How to Upgrade Software</b></summary><blockquote>

###

1. Stop your node AFTER it synchronizes to `height=152200`.

   ####

   Depending on how you started your node, you have three cases to stop your node as the following

    - <b>If using `stchaind start` command</b>

      Use `Ctrl+c` to stop the node.

      ####

    - <b>If using `stchaind start 2>&1 >> chain.log &` to run your node in background</b>

      Use the following command to stop your node.

       ```shell
       pkill stchaind
       ```

    - <b>If running node as a service</b>

      ####

      Use the following command to stop your node.

       ```shell
       systemctl stop stratos.service
       ```
   #

2. Get the updated binary executable files

   ####
   There are two ways to get the these binary executables. Please choose either of them based on your working system.
   ###

    - <b>Ubuntu 18.04+</b>

         ####

      - <b>Download binary executables</b>

        ####

        The following two binary executables `stchaincli` and `stchaind` have been built and ready to be downloaded directly.

        ```shell
        # Make sure we are inside the $HOME folder
        cd $HOME
        wget https://github.com/stratosnet/stratos-chain/releases/download/v0.6.2/stchaincli
        wget https://github.com/stratosnet/stratos-chain/releases/download/v0.6.2/stchaind
         ```
        > 💡 These binary executables are built for Ubuntu 18.04+ amd64. if you have other Linux kernels, please follow the next section `Compile the binary executables with source code` to build your own binaries.

      - <b>Check the granularity</b>

        #### 

        ```shell
        # Check granularity
        md5sum stchain*
      
        ## Expected output 
        ## 4d22230e457c59431851a0970228a2da  stchaincli
        ## df8601ce7546dc8eafe0e721eabece4c  stchaind
        ```

      - <b>Add execute permission to these binary executables</b>

        ####

        ```shell
        # Make sure files can be executed
        chmod +x stchaincli
        chmod +x stchaind
        ```
        <br>

    - <b>Compile the binary executables with source code</b>

      ####

      - <b>Build with source code</b>

        ```bash
        git clone https://github.com/stratosnet/stratos-chain.git
        cd stratos-chain
        git checkout v0.6.2
        make build
        ```
      
        The binary files `stchaincli` and `stchaind` can be found in `build` folder. Then, move these two binary files to `$HOME`
    
        ```shell
        mv build/stchaincli $HOME
        mv build/stchaind $HOME
        ```

   #

3. <b>Get the updated `genesis.json` file</b>

   ####

    - <b>Download the updated `genesis.json` file</b>

      ####        

      ```bash
      wget https://raw.githubusercontent.com/stratosnet/stratos-chain-testnet/main/tropos-2/genesis.json
      ```
      ####

    - <b>Move the downloaded `genesis.json` file to `$HOME/.stchaind/config/` folder and replace the old file.</b>

      ####

        ```bash
        mv genesis.json $HOME/.stchaind/config/
        ```
   #

4. <b>Clean up the data in the folder `.stchaind/data`</b>

    #### 

    - <b>In the `.stchaind/data` folder, Reset the file `priv_validator_state.json` with the following command</b>
   
        ```shell
        # Make sure we are inside the $HOME folder
        cd $HOME
      
        echo '{ "height": "0", "round": "0", "step": "0" }' > .stchaind/data/priv_validator_state.json
        ```
    ####

    - <b>In the `.stchaind/data` folder, remove all other sub-folders</b> 
   
      ```shell
        # Make sure we are inside the $HOME folder
        cd $HOME
      
        rm -rf .stchaind/data/*.db .stchaind/data/*.wal
      ```

      ```shell
        .
        ├── ...
        ├── stchaincli               <-- use the downloaded `stchaincli` file to replace the old one
        ├── .stchaind
        │   ├── config
        │   │   ├── addrbook.json
        │   │   ├── app.toml
        │   │   ├── config.toml
        │   │   ├── genesis.json     <-- use the downloaded `genesis.json` file to replace the old one
        │   │   ├── node_key.json
        │   │   └── priv_validator_key.json
        │   └── data                 <-- remove all sub-folders under 'data' folder               
        │       └── priv_validator_state.json    <-- reset this file as mentioned above       
        ├── stchaind                 <-- use the downloaded `stchaind` file to replace the old one
        ├── ...
      ```

   #

5. Start the Stratos-chain full-node

   ####

   There are three ways to run your Stratos-chain full-node. Please choose ONE of them to start the node.

    - <b>Using `stchaind start` command</b>

        ```shell
        # Make sure we are inside the home directory
        cd $HOME
    
        # run your node
        ./stchaind start
        ```

    - <b>Running node in background</b>

        ```shell
        # Make sure we are inside the home directory
        cd $HOME
    
        # run your node in backend
        ./stchaind start 2>&1 >> chain.log & 
        ```

    - <b>Starting node with a service</b>

      ####

        ```shell
        sudo systemctl daemon-reload
        sudo systemctl enable stratos.service
        sudo systemctl start stratos.service
        ```
</blockquote></details>

<br>

---

# Contribution

Thank you for considering to help out with the source code! We welcome contributions
from anyone on the internet, and are grateful for even the smallest of fixes!

If you'd like to contribute to SDS(Stratos Decentralized Storage), please fork, fix, commit and send a pull request
for the maintainers to review and merge into the main code base.

Please make sure your contributions adhere to our coding guidelines:

* Code must adhere to the official Go [formatting](https://golang.org/doc/effective_go.html#formatting)
  guidelines (i.e. uses [gofmt](https://golang.org/cmd/gofmt/)).
* Code must be documented adhering to the official Go [commentary](https://golang.org/doc/effective_go.html#commentary)
  guidelines.
* Pull requests need to be based on and opened against the `dev` branch, PR name should follow `conventional commits`.
* Commit messages should be prefixed with the package(s) they modify.
    * e.g. "pp: make trace configs optional"

<br>

---

# License

Copyright 2022 Stratos

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the [License](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

<br>

