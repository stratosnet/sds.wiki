'ppd terminal' subcommands are used to operate PP(resource) node in 'ppd terminal' command-line terminal

## `help`
Show all the `ppd terminal` sub-commands' description.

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
get <sdm://account/filehash>                                    download file, need to consume ozone
        e.g: get sdm://st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg/e2ba7fd2390aad9213f2c60854e2b7728c6217309fcc421de5aacc7d4019a4fe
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

## `rp` or `registerpeer`
Register a PP node to an SP(meta, or indexing) node.

Example:

```shell
>rp
Request Accepted
>[INFO]2022/04/17 10:06:14 register_new_pp.go:25: get RspRegisterNewPP
[INFO]2022/04/17 10:06:14 register_new_pp.go:31: get RspRegisterNewPP RES_SUCCESS 
[INFO]2022/04/17 10:06:14 register_new_pp.go:39: registered as PP successfully, you can deposit by `activate`
```

> 💡 After receiving the response `registered as PP successfully, you can deposit by activate`, you can execute the next `activate` command to activate your resource node.
> 
> `rp` or `registerpeer` command may raise an error because of its CPU chips which are not supported by SDS currently. e.g.,
> 
```shell
# Run on Macs with an Arm-based M1 chip

>rp
[ERROR]2022/04/15 11:38:22 service.go:185: RPC method sds_registerPP crashed: runtime error: index out of range [0] with length 0
...

```


## `activate`
Send transaction to Stratos chain to become an active PP node

```shell
activate <amount> <fee> <gas>
```
> 💡 `stakingAmount` is the amount of uSTOS you want to stake for traffic mining. A basic amount would be 1000000000.
>
> `feeAmount` is the amount of uSTOS to pay as a fee for the activation transaction. 10000 would work. it will use default number if not provide.
>
> `gasAmount` is the amount of gas to pay for the activation transaction. 1000000 would be a safe number. it will use default number if not provide.

Example:

```shell
>activate 10000000000 10000 1000000
Request Accepted
>[INFO]2022/04/17 13:11:45 activate.go:49: Sending activate message to SP: 34.218.184.132:8888, from: stsds16yqtx05m5m8f3u7rm703qxqty48gd8wev2hht8
[INFO]2022/04/17 13:11:45 activate.go:62: get RspActivatePP RES_SUCCESS 
[INFO]2022/04/17 13:11:49 rest.go:265: {"height":"261210","txhash":"3B51B7C868BFA365C4D48EDB5C022287DA1B0D005002522427516D8579953EF2","raw_log":"[{\"msg_index\":0,\"log\":\"\",\"events\":[{\"type\":\"create_resource_node\",\"attributes\":[{\"key\":\"sender\",\"value\":\"st14fhdl3ql7jdf87vhv5m4h89zu0y73456dy2fpa\"},{\"key\":\"network_address\",\"value\":\"stsds16yqtx05m5m8f3u7rm703qxqty48gd8wev2hht8\"},{\"key\":\"pub_key\",\"value\":\"1624de6420e29af4f41ae8a0e600fd2848777e9eb0c709b2211c77fe7776a319080374cd31\"},{\"key\":\"ozone_limit_changes\",\"value\":\"10000000000000\"},{\"key\":\"initial_stake\",\"value\":\"10000000000\"}]},{\"type\":\"message\",\"attributes\":[{\"key\":\"action\",\"value\":\"create_resource_node\"},{\"key\":\"module\",\"value\":\"register\"},{\"key\":\"sender\",\"value\":\"st14fhdl3ql7jdf87vhv5m4h89zu0y73456dy2fpa\"}]}]}]","logs":[{"msg_index":0,"log":"","events":[{"type":"create_resource_node","attributes":[{"key":"sender","value":"st14fhdl3ql7jdf87vhv5m4h89zu0y73456dy2fpa"},{"key":"network_address","value":"stsds16yqtx05m5m8f3u7rm703qxqty48gd8wev2hht8"},{"key":"pub_key","value":"1624de6420e29af4f41ae8a0e600fd2848777e9eb0c709b2211c77fe7776a319080374cd31"},{"key":"ozone_limit_changes","value":"10000000000000"},{"key":"initial_stake","value":"10000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_resource_node"},{"key":"module","value":"register"},{"key":"sender","value":"st14fhdl3ql7jdf87vhv5m4h89zu0y73456dy2fpa"}]}]}],"gas_wanted":"1000000","gas_used":"89758"}
[INFO]2022/04/17 13:11:49 activate.go:79: The activation transaction was broadcast
[INFO]2022/04/17 13:11:54 activate.go:95: get RspActivatedPP RES_SUCCESS 
[INFO]2022/04/17 13:11:54 activate.go:98: `This PP node is now active`
[INFO]2022/04/17 13:11:54 start.go:39: SendMessage(conn, req, header.ReqRegister) to SP
[INFO]2022/04/17 13:11:55 register_to_sp.go:58: get RspRegister &{34.218.184.132:8888 {0xbdeb40 0xbdf000 0xbdec40 0xbdebc0 100 false true true 7} 0 0xc000592c40 0xc0004968a0 0xc0004968c0 0xc00023cde0 0xc00023ce40 {0 0} 34.218.184.132:8888 [] 0xc000498140 0x5088a0 [0xc000cb0230 0xc000cb02a0] 74 0 0xc000496840 0xc000496848 0 0xc000496860 0 0xc000496868 863 0xc000496880 1284 0xc000496888 false}
[INFO]2022/04/17 13:11:55 register_to_sp.go:63: target.RspRegister stsds16yqtx05m5m8f3u7rm703qxqty48gd8wev2hht8
[INFO]2022/04/17 13:11:55 register_to_sp.go:70: get RspRegister  RES_SUCCESS 
[INFO]2022/04/17 13:11:55 register_to_sp.go:78: Register successful 
[INFO]2022/04/17 13:11:56 register_to_sp.go:100: This node is suspended. A request to unsuspend has been sent. The node will start mining automatically if the request is successful.
[INFO]2022/04/17 13:12:08 register_to_sp.go:104: `start mining`
[INFO]2022/04/17 13:12:08 pp.go:39: StartListenServer!!!  18097
...

```
> The response `This PP node is now active` means that the resource node has been activated successfully.
> 
> After the resource node has been activated, it is initially suspended and a request will be sent automatically to unsuspend it. 
> Just wait for a second to get the response `start mining`
> 
> The response `start mining` indicates that the resource node has started to mining.

## `startmining`(deprecated)
Resource node will start to receive tasks from meta nodes and thus gain mining rewards.
From SDS v0.7.0, user does not need to use this command any more since resource node will start mining automatically when the status of a resource node is `Mining: ONLINE`.   

Example:
```shell
startmining
```

## `status`
Query the current status of a resource node.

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
> 💡 `Activation` indicates the activation state of a resource node, including `Active`, `Inactive` and `Unbonding`. 
> 
> `Mining` indicates the mining state of a resource node, including `ONLINE`, `OFFLINE` and `SUSPEND`. 
> 
> When a resource node becomes `Mining: SUSPEND` due to its poor performance, user may use `updateStake` command to update its state and re-start mining by increasing its stake.


## `updateStake`
Update stake of an active resource node.

```shell
updateStake <stakeDelta> <fee> <gas> <isIncrStake> 
```
> `stakeDelta` is the absolute amount of difference between the original and the updated stake. It should be a positive integer, in the unit of `ustos`.
>
> `isIncrStake` is a flag with `0` for decreasing the original stake and `1` for increasing the original stake.
>
> The other two parameters are the same as above.

Example:

The following command will increase 1000000000ustos to stake, use 10000ustos for tx fee and 1000000ustos for tx gas.

```shell
>updateStake 1000000000 10000 1000000 1
[INFO]2022/04/18 10:38:02 update_stake.go:24: Sending update stake message to SP! stsds1h77uqmj2snxcx27jrefjm4lp4tuug2k8mw888f
[INFO]2022/04/18 10:38:02 client.go:52: connect success
Request Accepted
>[INFO]2022/04/18 10:38:02 update_stake.go:37: get RspUpdateStakePP RES_SUCCESS 
[INFO]2022/04/18 10:38:02 rest.go:265: {"height":"0","txhash":"0D27BB7E5B5E34FA2E0DE0853FED8235FBC36F817521E2EA6280A7327D1705FC","raw_log":"[]"}
[INFO]2022/04/18 10:38:02 update_stake.go:51: The UpdateStake transaction was broadcast
[INFO]2022/04/18 10:38:04 update_stake.go:62: get RspUpdatedStakePP, StakeBalance: 15940073499, NodeTier: 2, Weight_Score: 5000
```

> 💡 When a resource node is `Mining: SUSPEND` due to poor performance(e.g., frequently offline, task uncompleted, unstable connection, unreachable node, etc.), 
> use this command to update its state and re-start mining by increasing its stake. 

Example:

```shell
[INFO]2022/04/18 10:31:59 register_to_sp.go:100: This node is suspended due to bad performance, cannot start mining
>updateStake 1000000000 10000 1000000 1
[INFO]2022/04/18 10:38:02 update_stake.go:24: Sending update stake message to SP! stsds1h77uqmj2snxcx27jrefjm4lp4tuug2k8mw888f
[INFO]2022/04/18 10:38:02 client.go:52: connect success
Request Accepted
>[INFO]2022/04/18 10:38:02 update_stake.go:37: get RspUpdateStakePP RES_SUCCESS 
[INFO]2022/04/18 10:38:02 rest.go:265: {"height":"0","txhash":"0D27BB7E5B5E34FA2E0DE0853FED8235FBC36F817521E2EA6280A7327D1705FC","raw_log":"[]"}
[INFO]2022/04/18 10:38:02 update_stake.go:51: The UpdateStake transaction was broadcast
[INFO]2022/04/18 10:38:04 update_stake.go:62: get RspUpdatedStakePP, StakeBalance: 15940073499, NodeTier: 2, Weight_Score: 5000
>status
Request Accepted
>[INFO]2022/04/18 10:38:18 get_pp_status.go:70: *** current node status ***
Activation: Active | Mining: SUSPEND | Initial tier: 2 | Ongoing tier: 2 | Weight score: 5000
[INFO]2022/04/18 10:38:20 client.go:52: connect success
[INFO]2022/04/18 10:38:20 start.go:39: SendMessage(conn, req, header.ReqRegister) to SP
[INFO]2022/04/18 10:38:20 register_to_sp.go:58: get RspRegister &{54.212.112.93:8888 {0xbdeb40 0xbdf000 0xbdec40 0xbdebc0 100 false true true 7} 0 0xc000010008 0xc0010fe0d0 0xc0010fe0e0 0xc00110c120 0xc00110c180 {0 0} 54.212.112.93:8888 [] 0xc000e28080 0x5088a0 [0xc000c40a80 0xc000c40c40] 74 0 0xc0010fe0a0 0xc0010fe0a8 460 0xc0010fe0b0 0 0xc0010fe0b8 0 0xc0010fe0c0 0 0xc0010fe0c8 false}
[INFO]2022/04/18 10:38:20 register_to_sp.go:63: target.RspRegister stsds1h77uqmj2snxcx27jrefjm4lp4tuug2k8mw888f
[INFO]2022/04/18 10:38:20 register_to_sp.go:70: get RspRegister  RES_SUCCESS 
[INFO]2022/04/18 10:38:20 register_to_sp.go:78: Register successful 
[INFO]2022/04/18 10:38:21 register_to_sp.go:100: This node is suspended. A request to unsuspend has been sent. The node will start mining automatically if the request is successful.
[INFO]2022/04/18 10:38:32 register_to_sp.go:104: start mining
[INFO]2022/04/18 10:38:33 register_to_sp.go:104: start mining
[INFO]2022/04/18 10:38:35 peer_list.go:186: #pp_in_list:[0], #pp_connected:[0]
[INFO]2022/04/18 10:38:36 peer_list.go:186: #pp_in_list:[0], #pp_connected:[0]
>status
Request Accepted
>[INFO]2022/04/18 10:38:42 get_pp_status.go:70: *** current node status ***
Activation: Active | Mining: ONLINE | Initial tier: 2 | Ongoing tier: 2 | Weight score: 5000

```

## `prepay`
Ozone is the unit of traffic used by SDS. Operations involving network traffic require ozone to be executed.
User can always `prepay` stos to get Ozone any time before uploading/downloading files. 

```shell
prepay <purchaseAmount> <feeAmount> <gasAmount>
```
> `purchaseAmount` is the amount of uSTOS you want to spend to purchase ozone.
>
> The other two parameters are the same as above.

Example:

```shell
>prepay 10000000000 10000 1000000
[INFO]2022/04/17 13:40:35 prepay.go:22: Sending prepay message to SP! st14fhdl3ql7jdf87vhv5m4h89zu0y73456dy2fpa
Request Accepted
>[INFO]2022/04/17 13:40:35 prepay.go:35: get RspPrepay RES_SUCCESS 
[INFO]2022/04/17 13:40:35 rest.go:265: {"height":"0","txhash":"D8E873542EC2AB6FD723BCC816C922D18B413BCE02991DA6EE83E1ED505B1BEA","raw_log":"[]"}
[INFO]2022/04/17 13:40:35 prepay.go:44: The prepay transaction was broadcast
```

## `getoz`
Query ozone balance of a node's wallet

```shell
getoz <walletAddress>
```

Example:

```shell
>getoz st1jw73xjh9h9la95dnautnqq9rdm6k4d3jl3rpz5
input password
password: 
[INFO]2022/04/18 10:51:33 terminal_cmd.go:50: find file: /home/hong/stratos/tropos/qb1094/devsds/sds/rsnode-dev/accounts/st1jw73xjh9h9la95dnautnqq9rdm6k4d3jl3rpz5.json
Request Accepted
>[INFO]2022/04/18 10:51:33 get_wallet_oz.go:16: Querying current ozone balance of the wallet: st1jw73xjh9h9la95dnautnqq9rdm6k4d3jl3rpz5
[INFO]2022/04/18 10:51:33 get_wallet_oz.go:32: get GetWalletOz RSP, the current ozone balance of st1jw73xjh9h9la95dnautnqq9rdm6k4d3jl3rpz5 = 10011337510779
```

## `put`
upload a file. It will consume Ozone.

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
Then, use `putstream` command to upload a media file

```shell
putstream FILE_PATH
```

> `FILE_PATH` is the absolute path of the file to be uploaded, or a relative path starting from the root directory of the resource node.

Example:

```shell
putstream example_01.mp4
```

## `list` or `ls`
List all uploaded files

```shell
ls
```

Example:

```shell
>ls
Request Accepted
>[INFO]2022/04/17 13:47:13 find_file.go:56: _______________________________
[INFO]2022/04/17 13:47:13 find_file.go:61: File name: relayd1.yaml
[INFO]2022/04/17 13:47:13 find_file.go:62: File hash: v05ahm53r94dpsj7o4na8qdj86ek8bpdvp7iab4o
[INFO]2022/04/17 13:47:13 find_file.go:64: CreateTime : 1650217623
```

## `list FILE_NAME`
Query a specific uploaded file by name

```shell
ls FILE_NAME
```

Example:

```shell
>ls relayd1.yaml
Request Accepted
>[INFO]2022/04/17 13:48:38 find_file.go:56: _______________________________
[INFO]2022/04/17 13:48:38 find_file.go:61: File name: relayd1.yaml
[INFO]2022/04/17 13:48:38 find_file.go:62: File hash: v05ahm53r94dpsj7o4na8qdj86ek8bpdvp7iab4o
[INFO]2022/04/17 13:48:38 find_file.go:64: CreateTime : 1650217623
```


## `get`
Download an uploaded file

```shell
get sdm://WALLET_ADDRESS/FILE_HASH
```
> Every file uploaded to SDS is attributed with a unique file hash.
>
> View the file hash for each of your files when you `list` your uploaded files.
>
> The downloaded files will be saved into the folder `download` by default under the root directory of your resource node, like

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

> The `download` folder is defined by `DownloadPath` in the file `configs/config.yaml` under the root directory of your resource node.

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
> `EXPIRY_TIME` is time period(in seconds) when the file share expires. Put `0` for unlimited time.
>
> `PRIVATE` is whether the file share should be protected by a password. Put `0` for no password, and `1` for a password.
> 
> After this command has been executed successfully, SDS will provide a password to this shared file, like ` SharePassword 3gxw`. 
> Please keep this password for future use.

Example:

```shell
>sharefile v05ahm51i7l9ja80kcl69h6vllf8ikfeq3olfqk0 0 0
Request Accepted
>[INFO]2022/04/18 10:45:38 share.go:93: ShareId 70abaac12d873bac
[INFO]2022/04/18 10:45:38 share.go:94: ShareLink T5Nunp_70abaac12d873bac
[INFO]2022/04/18 10:45:38 share.go:95: SharePassword 

```

## `allshare`
List All Shared Files.

```shell
allshare
```

Example:
```shell
>allshare
Request Accepted
>[INFO]2022/04/18 10:42:44 share.go:62: _______________________________
[INFO]2022/04/18 10:42:44 share.go:63: file_name: relayd2.yaml
[INFO]2022/04/18 10:42:44 share.go:64: file_hash: v05ahm50kbfha74f8lnk8s262msir1jjo5s4r140
[INFO]2022/04/18 10:42:44 share.go:65: file_size: 517
[INFO]2022/04/18 10:42:44 share.go:66: link_time: 1649986367
[INFO]2022/04/18 10:42:44 share.go:67: link_time_exp: 0
[INFO]2022/04/18 10:42:44 share.go:68: ShareId: af1cd5df0f67b826
[INFO]2022/04/18 10:42:44 share.go:69: ShareLink: rEs40y_af1cd5df0f67b826
[INFO]2022/04/18 10:42:44 share.go:62: _______________________________
[INFO]2022/04/18 10:42:44 share.go:63: file_name: relayd1_copy.yaml
[INFO]2022/04/18 10:42:44 share.go:64: file_hash: v05ahm53rvlvavfj404ngc6q47uecv3n8nvjmas0
[INFO]2022/04/18 10:42:44 share.go:65: file_size: 478
[INFO]2022/04/18 10:42:44 share.go:66: link_time: 1649986770
[INFO]2022/04/18 10:42:44 share.go:67: link_time_exp: 1649989770
[INFO]2022/04/18 10:42:44 share.go:68: ShareId: eff754503b8af307
[INFO]2022/04/18 10:42:44 share.go:69: ShareLink: D28o3K_eff754503b8af307
```

## `getsharefile`
Download a shared file.

```shell
getsharefile ShareLink PASSWORD
```
> Leave the `PASSWORD` blank if it's a public shared file.
>
> `ShareLink` could be found when your use `allshare` to list all available shared files.
> 
> The downloaded files will be saved into the folder `download` by default under the root directory of your resource node.

Example:

```shell
>getsharefile T5Nunp_70abaac12d873bac
Request Accepted
>[INFO]2022/04/18 10:47:11 share.go:160: get RspGetShareFile RES_SUCCESS request success
[INFO]2022/04/18 10:47:11 share.go:165: FileInfo: [file_size:517  file_hash:"v05ahm51i7l9ja80kcl69h6vllf8ikfeq3olfqk0"  file_name:"relayd3.yaml"  create_time:1650029808  owner_wallet_address:"st1jw73xjh9h9la95dnautnqq9rdm6k4d3jl3rpz5"  share_link:"T5Nunp_70abaac12d873bac"]
[INFO]2022/04/18 10:47:12 query_file_info.go:213: get，RspFileStorageInfo
[INFO]2022/04/18 10:47:12 query_file_info.go:218: download starts: 
[INFO]2022/04/18 10:47:13 client.go:52: connect success
[INFO]2022/04/18 10:47:13 download_task.go:376: downloaded：100.00 %
```

## `cancelshare`
Cancel file share

```shell
cancelshare ShareId
```
> `ShareId` could be found when your use `allshare` to list all available shared files

Example:

```shell
cancelshare e649fa6300920e58
```


## `monitor`
View resource utilization.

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


## `wallets`
acquire all wallets' addresses

```shell
wallets
```

Example:

```shell
>wallets

[INFO]2022/04/18 10:48:32 account.go:109: st1jw73xjh9h9la95dnautnqq9rdm6k4d3jl3rpz5
```

## `ver`
show current SDS version

Example:

```shell
>ver
version: v0.7.0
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
create a new wallet or recover an existing wallet, input password after prompt

```shell
newwallet <walletName>
```

Example:

```shell
>newwallet myWallet
Enter wallet nickname: mywallet
Enter password: 
Enter password again: 
input bip39 mnemonic (leave blank to generate a new one)
input hd-path for the account, default: "m/44'/606'/0'/0/0" : 
save the mnemonic phase properly for future recovery: 
=======================================================================  
possible wrap snake retreat offer tuna soon rug skull behave inch table galaxy eyebrow people mansion obscure swallow motion record hen mom sample energy
======================================================================= 

[INFO]2022/04/18 10:50:02 config.go:186: Wallet st1z0aa7a8t8hyul843h4dtpaaz06ss7zq5wmlrtr has been generated successfull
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

## `config`

Set config key value pairs in the file `configs/config.yaml`, separated by one space.

```shell
config <key> <value>
```
Example:

```shell
config WalletPassword "stratos"
```
