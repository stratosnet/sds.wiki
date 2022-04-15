'ppd terminal' subcommands are used to operate PP(resource) node in 'ppd terminal' command-line terminal

## `help`
Show all the commands' description
```shell
>help

help                                                            show all the commands
wallets                                                         acquire all wallet wallets' address
newwallet                                                       create new wallet, input password in prompt
login <walletAddress> ->password                                unlock and log in wallet, input password in prompt
registerpeer                                                    register peer to index node
rp                                                              register peer to index node
activate <amount> <fee> <gas>                                   send transaction to stchain to become an active PP node
updateStake <stakeDelta> <fee> <gas> <isIncrStake>              send transaction to stchain to update active pp's stake
deactivate <fee> <gas>                                          send transaction to stchain to stop being an active PP node
startmining                                                     start mining
prepay <amount> <fee> <gas>                                     prepay stos to get ozone, amount in ustos
put <filepath>                                                  upload file, need to consume ozone
putstream <filepath>                                            upload video file for streaming, need to consume ozone (alpha version, encode format config impossible)
list <filename>                                                 query uploaded file by self
list                                                            query all files
delete <filehash>                                               delete file
get <sdm://account/filehash|filename>                           download file, need to consume ozone
        e.g: get sdm://st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg/e2ba7fd2390aad9213f2c60854e2b7728c6217309fcc421de5aacc7d4019a4fe|test.mp4
sharefile <filehash> <expiry> <private>                         share an uploaded file
allshare                                                        list all shared files
getsharefile <sharelink> <password>                             download a shared file, need to consume ozone
cancelshare <shareID>                                           cancel a shared file
ver                                                             version
monitor                                                         show monitor
stopmonitor                                                     stop monitor
config  <key> <value>                                           set config key value
getoz <walletAddress> ->password                                get current ozone balance
status                                                          get current resource node status
```

## `config`

Set config key value pairs in the file `configs/config.yaml`, separated by one space.

```shell
config <key> <value>
```
Example:

```shell
config WalletPassword "stratos"
```

## `rp` or `registerpeer`
Register a PP node to a SP(meta, or indexing) node

Example:

```shell
rp
```

## `activate`
Send transaction to stchain to become an active PP node

```shell
activate <amount> <fee> <gas>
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

## `startmining`
Start the resource node as a daemon in background without interactivity

Example:
```shell
startmining
```

## `prepay`
prepay stos to get ozone

```shell
prepay <purchaseAmount> <feeAmount> <gasAmount>
```
> `purchaseAmount` is the amount of uSTOS you want to spend to purchase ozone.
>
> The other two parameters are the same as above.

Example:

```shell
prepay 10000000000 10000 1000000
```

## `put`
upload a file. It will consume ozone

```shell
put FILE_PATH
```

Example:

```shell
put example/relayd2.yaml
```


## `putstream`
Upload a media file for streaming

Streaming is the continuous transmission of audio or video files(media files) from a server to a client.
In order to upload a streaming file, first you need to install a tool `ffmpeg` for transcoding multimedia files.

```shell
sudo apt update
sudo apt install ffmpeg

# use ffmpeg -version to check its version
ffmpeg -version
```
###
Then, use `putstream` command to upload a media file

```shell
putstream FILE_PATH
```

> `FILE_PATH` is the absolute path of the file to be uploaded, or a relative path starting from the root directory of the resource node.

Example:

```shell
putstream example_01.mp4
```

## `list`
List all uploaded files

```shell
list
```
> `FILE_PATH` is the absolute path of the file to be uploaded, or a relative path starting from the root directory of the resource node

Example:

```shell
list
```

## `list FILE_NAME`
Query a specific uploaded file by name

```shell
list FILE_NAME
```

Example:

```shell
list relayd2.yaml
```


## `get`
Download an uploaded file

```shell
get sdm://WALLET_ADDRESS/FILE_HASH
```
> Every file uploaded to SDS is attributed with a unique file hash.
>
> View the file hash for each of your files when your `list` your uploaded files.
>
> The downloaded file will be saved into the folder `download` by default under the root directory of your resource node, like

```shell
.
├── accounts
│   ├── st1q26pj0hs7xf6s2l3mshlf2wyfl5282p68hjfm2.json
│   └── stsdsp2p1dgwea3fxl22pleuuzfwg4ys7m6ur7j62fjlvck.json
├── configs
│   └── config.yaml
├── download
│   └── README.md     # downloaded file
├── peers
│   └── pp-list
└── tmp
    └── logs

```

Example:

```shell
get sdm://st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg/v05ahm54tomvrfp7ip9fn8tmvolj4glbvqg54l7o
```

## `delete`
Delete an uploaded file

```shell
delete FILE_HASH
```

Example:

```shell
delete v05ahm51p91bf998i01k7o6u972t17uurhtnr2u8
```

## `sharefile`
Share(public) an uploaded file

```shell
sharefile FILE_HASH EXPIRY_TIME PRIVATE
```
> `EXPIRY_TIME` is the time period(in seconds) where the file share expires. Put `0` for unlimited time.
>
> `PRIVATE` is whether the file share should be protected by a password. Put `0` for no password, and `1` for a password.

Example:

```shell
sharefile v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0 0 0
```

## `allshare`
List All Shared Files

Example:

```shell
allshare
```

## `getsharefile`
Download a shared file

```shell
getsharefile SHARE_LINK PASSWORD
```
> Leave the `PASSWORD` blank if it's a public shared file.
>
> `SHARE_LINK` could be found when your use `allshare` to list all available shared files

Example:

```shell
getsharefile 2bQvnK_e649fa6300920e58
```

## `cancelshare`
Cancel file share

```shell
cancelshare SHARE_ID
```
> `SHARE_ID` could be found when your use `allshare` to list all available shared files

Example:

```shell
cancelshare e649fa6300920e58
```


## `monitor`
View resource utilization

```shell
monitor
```

Example:

```shell
# show the resource utilization monitor
>monitor
[INFO]2022/02/07 19:43:58 sys.go:151:         Download    : 0.000000 MB/s 
[INFO]2022/02/07 19:43:58 sys.go:175: __________________________________________________________________________
[INFO]2022/02/07 19:44:00 sys.go:124: __________________________________________________________________________
[INFO]2022/02/07 19:44:00 sys.go:125:         Mem         : 12927 MB  Free: 6561 MB Used:6091 Usage:47.118188%
[INFO]2022/02/07 19:44:00 sys.go:130:         CPU          : Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz   1 cores 
[INFO]2022/02/07 19:44:00 sys.go:130:         CPU          : Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz   1 cores 
[INFO]2022/02/07 19:44:00 sys.go:130:         CPU          : Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz   1 cores 
[INFO]2022/02/07 19:44:00 sys.go:130:         CPU          : Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz   1 cores 
[INFO]2022/02/07 19:44:00 sys.go:139:         CPU Used    : 19.109948% 
[INFO]2022/02/07 19:44:00 sys.go:142:         HD          : 137 GB  Free: 27 GB Usage:79.235489%
[INFO]2022/02/07 19:44:00 sys.go:150:         Upload      : 0.000000 MB/s 
[INFO]2022/02/07 19:44:00 sys.go:151:         Download    : 0.000000 MB/s 
[INFO]2022/02/07 19:44:00 sys.go:175: __________________________________________________________________________
```

## `stopmonitor`
Hide the resource utilization monitor

```shell
stopmonitor
```

## `updateStake`
Update stake of an active resource node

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
>updateStake 1000000000 10000 1000000 1
Request Accepted
>[INFO]2022/04/07 17:04:07 update_stake.go:24: Sending update stake message to SP! stsds1np4d8re98lpgrcdqcas8yt85gl3rvj268leg6v
[INFO]2022/04/07 17:04:07 update_stake.go:37: get RspUpdateStakePP RES_SUCCESS 
[INFO]2022/04/07 17:04:07 rest.go:266: {"height":"0","txhash":"D2AAD7F807FEAC5EC33FEA9862E09E9BEED336C44C77E0E7B04F2264F0763A33","raw_log":"[]"}
[INFO]2022/04/07 17:04:07 update_stake.go:51: The UpdateStake transaction was broadcast
[INFO]2022/04/07 17:04:09 peer_list.go:186: #pp_in_list:[0], #pp_connected:[0]
[INFO]2022/04/07 17:04:13 update_stake.go:62: get RspUpdatedStakePP, StakeBalance: 3000000000, NodeTier: 1, Weight_Score: 5000
[INFO]2022/04/07 17:04:14 peer_list.go:186: #pp_in_list:[0], #pp_connected:[0]
```
The above command will increase 1000000000ustos to stake, use 10000ustos for tx fee and 1000000ustos for tx gas.


## `wallets`
acquire all wallets' addresses

```shell
wallets
```

Example:

```shell
>wallets

[INFO]2022/04/07 17:11:39 account.go:109: st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq
```

## `ver`
show version

Example:

```shell
>ver
version:%!(EXTRA string=v0.4.0)
```

## `deactivate`
send transaction to Stratos-chain to stop being an active resource node

```shell
deactivate <fee> <gas>
```

Example:

```shell
>deactivate 10000 1000000
```

## `newwallet`
create new wallet, input password after prompt
```shell
newwallet <walletName>
```
Example:

```shell
newwallet myWallet
```

## `login`
unlock and log in wallet, input password in prompt

```shell
login <wallet-address>
```

Example:

```shell
>login st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq
password: 
[INFO]2022/04/07 17:01:08 account.go:125: st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq.json
[INFO]2022/04/07 17:01:08 account.go:90: unlock wallet successfully  st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq
[INFO]2022/04/07 17:01:08 setting.go:260: finished changing configuration file  WalletAddress:  st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq
```

## `getoz`
Query ozone balance of a node's wallet

```shell
getoz <walletAddress>
```

Example:

```shell
>getoz st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq
Enter password: 
[INFO]2022/04/07 16:59:37 terminal.go:86: find file: /home/hong/stratos/tropos/qb1094/devsds/sds/rsnode/accounts/st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq.json
[INFO]2022/04/07 16:59:37 get_wallet_oz.go:16: Querying current ozone balance of the wallet: st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq
Request Accepted
>[INFO]2022/04/07 16:59:37 get_wallet_oz.go:27: get GetWalletOz RSP, the current ozone balance of st1ukwal2gq49kvr8vesnc0c9y6njhqjqcycgynaq = 8500528541226
```

## `status`
Query the current status of a resource node

```shell
status
```

Example:
```shell
>status
Request Accepted
>[INFO]2022/04/07 17:00:08 get_pp_status.go:70: *** current node status ***
Activation: Active | Mining: ONLINE | Initial tier: 1 | Ongoing tier: 1 | Weight score: 5000
```
