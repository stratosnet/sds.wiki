'ppd terminal' subcommands are used to operate PP(resource) node in 'ppd terminal' command-line terminal

## `help`
Show all the commands' description
```shell
>help

help                                                            show all the commands
wallets                                                         acquire all wallet wallets' address
newwallet ->password                                            create new wallet, input password in prompt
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
        e.g: get sdm://st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg/e2ba7fd2390aad9213f2c60854e2b7728c6217309fcc421de5aacc7d4019a4fe
sharefile <filehash> <expiry> <private>                         share an uploaded file
allshare                                                        list all shared files
getsharefile <sharelink> <password>                             download a shared file, need to consume ozone
cancelshare <shareID>                                           cancel a shared file
ver                                                             version
monitor                                                         show monitor
stopmonitor                                                     stop monitor
config  <key> <value>                                           set config key value
```

## `config`
set config key value pairs in the file `configs/config.yaml`, separated by one space
```shell
>config <key> <value>
```
<details>
  <summary><b>Example</b></summary>

```shell
>config WalletPassword stratos
Request Accepted
```
</details>

## `rp` or `registerpeer`
Register a PP node to a SP(meta, or indexing) node
```shell
>rp
Request Accepted
[INFO]2022/01/11 15:15:38 register_new_pp.go:25: get RspRegisterNewPP
[INFO]2022/01/11 15:15:38 register_new_pp.go:31: get RspRegisterNewPP RES_SUCCESS 
[INFO]2022/01/11 15:15:38 register_new_pp.go:39: registered as PP successfully, you can deposit by `activate`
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

<details>
  <summary><b>Example</b></summary>

```shell
>activate 1000000000 10000 1000000
Request Accepted
>[INFO]2022/02/04 10:19:27 activate.go:49: Sending activate message to SP: 127.0.0.1:8888, from: stsdsp2p1ttpyyh9p7udalhwcz7sh5f5zfzuhpm0hlxct6l
[INFO]2022/02/04 10:19:27 activate.go:62: get RspActivatePP RES_SUCCESS 
[INFO]2022/02/04 10:19:27 rest.go:205: {"height":"0","txhash":"18202BF546CCEADFD9B13BC342006F5303BA3EF7A2832C93BD9F9BF373975A80","raw_log":"[]"}
[INFO]2022/02/04 10:19:27 activate.go:77: The activation transaction was broadcast
[INFO]2022/02/04 10:19:30 activate.go:88: get RspActivatedPP RES_SUCCESS 
[INFO]2022/02/04 10:19:30 activate.go:91: This PP node is now active
```
</details>

## `startmining`
Start the resource node as a daemon in background without interactivity
```shell
>startmining
Request Accepted
[INFO]2022/02/07 20:20:29 register_chain.go:94: start mining
[INFO]2022/02/07 20:20:32 ppinfo.go:97: ppList ==  [p2p_address:"stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z" network_address:"127.0.0.1:9083" p2p_address:"stsdsp2p1ttpyyh9p7udalhwcz7sh5f5zfzuhpm0hlxct6l" network_address:"127.0.0.1:9084"]
```

## `prepay`
prepay stos to get ozone

```shell
prepay <purchaseAmount> <feeAmount> <gasAmount>
```
> `purchaseAmount` is the amount of uSTOS you want to spend to purchase ozone.
>
> The other two parameters are the same as above.

<details>
  <summary><b>Example</b></summary>

```shell
>prepay 10000000000 10000 1000000
Request Accepted
>[INFO]2022/02/04 11:13:36 prepay.go:22: Sending prepay message to SP! st1pztt40kk7mr3jsfcpymz43fz44fc0nc5wtkeq7
[INFO]2022/02/04 11:13:36 prepay.go:35: get RspPrepay RES_SUCCESS 
[INFO]2022/02/04 11:13:36 rest.go:205: {"height":"0","txhash":"A6C3FBCE8CC645894947FA60DE9B81613183244A92DC53F5BF2BB0A8E320FE2F","raw_log":"[]"}
[INFO]2022/02/04 11:13:36 prepay.go:44: The prepay transaction was broadcast
```
</details> 

## `put`
upload a file. It will consume ozone

```shell
put FILE_PATH

```
> `FILE_PATH` is the absolute path of the file to be uploaded, or a relative path starting from the root directory of the resource node

<details>
  <summary><b>Example</b></summary>

```shell
put /home/hong/stratos/sds0113/sds/example/relayd2.yaml
[INFO]2022/02/04 12:11:54 requests.go:101: fileName~~~~~~~~~~~~~~~~~~~~~~~~ relayd2.yaml
[INFO]2022/02/04 12:11:54 requests.go:107: fileHash~~~~~~~~~~~~~~~~~~~~~~ v05ahm54tomvrfp7ip9fn8tmvolj4glbvqg54l7o
[INFO]2022/02/04 12:11:56 register_chain.go:93: start mining
[INFO]2022/02/04 12:11:59 register_chain.go:57: target.RspRegister stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6
[INFO]2022/02/04 12:11:59 register_chain.go:59: transfer RspRegister to:  stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6
[INFO]2022/02/04 12:11:59 sp_peers.go:85: transfer to netid =  11
[INFO]2022/02/04 12:11:59 client.go:71: connect success

[INFO]2022/02/04 12:12:00 start.go:41: SendMessage(conn, req, header.ReqRegister) to PP
[INFO]2022/02/04 12:12:00 client.go:71: connect success

[INFO]2022/02/04 12:12:00 client.go:71: connect success

[INFO]2022/02/04 12:12:00 start.go:41: SendMessage(conn, req, header.ReqRegister) to PP
[INFO]2022/02/04 12:12:00 upload_slice.go:168: fileHash： v05ahm54tomvrfp7ip9fn8tmvolj4glbvqg54l7o
[INFO]2022/02/04 12:12:00 upload_slice.go:169: uploaded：100.00 % 
[INFO]2022/02/04 12:12:00 print.go:18: ####################################################################################################
[INFO]2022/02/04 12:12:00 upload_slice.go:173: fileHash： v05ahm54tomvrfp7ip9fn8tmvolj4glbvqg54l7o
[INFO]2022/02/04 12:12:00 upload_slice.go:174: uploaded：100.00 % 
```
</details>

## `list`
List all uploaded files

```shell
list
```
> `FILE_PATH` is the absolute path of the file to be uploaded, or a relative path starting from the root directory of the resource node

<details>
  <summary><b>Example</b></summary>

```shell
>list
Request Accepted
[INFO]2022/02/04 12:12:24 find_file.go:57: _______________________________
[INFO]2022/02/04 12:12:24 find_file.go:62: File name: relayd2.yaml
[INFO]2022/02/04 12:12:24 find_file.go:63: File hash: v05ahm54tomvrfp7ip9fn8tmvolj4glbvqg54l7o
[INFO]2022/02/04 12:12:24 find_file.go:65: CreateTime : 1643994720
```
</details>

## `list FILE_NAME`
Query a specific uploaded file by name

```shell
list FILE_NAME
```

<details>
  <summary><b>Example</b></summary>

```shell
>list relayd2.yaml
Request Accepted
[INFO]2022/02/04 12:13:10 find_file.go:57: _______________________________
[INFO]2022/02/04 12:13:10 find_file.go:62: File name: relayd2.yaml
[INFO]2022/02/04 12:13:10 find_file.go:63: File hash: v05ahm54tomvrfp7ip9fn8tmvolj4glbvqg54l7o
[INFO]2022/02/04 12:13:10 find_file.go:65: CreateTime : 1643994720
```
</details>


## `get`
Download an uploaded file

```shell
get sdm://WALLET_ADDRESS/FILE_HASH
```
> Every file uploaded to SDS is attributed with a unique file hash.
>
> View the file hash for each of your files when your list your uploaded files.
>
> The downloaded file will be saved into `download` folder by default under the root directory of the SDS resource node, like
```shell
.
├── accounts
│   ├── st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg.json
│   └── stsdsp2p1gl9ywg6jdfdgcja70ffum4ectq4fmt26n6z7tt.json
├── configs
│   └── config.yaml
├── download
│   └── relayd2.yaml
├── peers
│   └── pp-list
└── tmp
    └── logs
        ├── stdout.log
        └── traffic_dump.log
```

<details>
  <summary><b>Example</b></summary>

```shell
>get sdm://st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg/v05ahm54tomvrfp7ip9fn8tmvolj4glbvqg54l7o
Request Accepted
[INFO]2022/02/04 12:28:52 query_file_info.go:137: get，RspFileStorageInfo
[INFO]2022/02/04 12:28:52 query_file_info.go:145: download starts: 

[INFO]2022/02/04 12:28:52 client.go:71: connect success

[INFO]2022/02/04 12:28:52 download_task.go:305: downloaded：100.00 % 

[INFO]2022/02/04 12:28:52 print.go:18: ####################################################################################################
[INFO]2022/02/04 12:28:52 register_chain.go:93: start mining

[INFO]2022/02/04 12:28:52 client.go:80: on close 127.0.0.1:9082
[INFO]2022/02/04 12:28:54 download_task.go:159: ————————————————————————————————————download finished————————————————————————————————————
```
</details>


## `delete`
Delete an uploaded file
```shell
delete FILE_HASH
```

<details>
  <summary><b>Example</b></summary>

```shell
>delete v05ahm51p91bf998i01k7o6u972t17uurhtnr2u8
Request Accepted

[INFO]2022/02/04 13:20:41 register_chain.go:93: start mining
[INFO]2022/02/04 13:20:41 delete_file.go:40: delete success 
```
</details>

## `sharefile`
Share(public) an uploaded file
```shell
sharefile FILE_HASH EXPIRY_TIME PRIVATE
```
> `EXPIRY_TIME` is the unix timestamp where the file share expires. Put `0` for unlimited time.
>
> `PRIVATE` is whether the file share should be protected by a password. Put `0` for no password, and `1` for a password.

<details>
  <summary><b>Example</b></summary>

```shell
>sharefile v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0 0 0
Request Accepted
[INFO]2022/02/07 19:28:51 share.go:92: ShareId e649fa6300920e58
[INFO]2022/02/07 19:28:51 share.go:93: ShareLink 2bQvnK_e649fa6300920e58
[INFO]2022/02/07 19:28:51 share.go:94: SharePassword 
```
</details>

## `allshare`
List All Shared Files
```shell
allshare
```

<details>
  <summary><b>Example</b></summary>

```shell
>allshare
Request Accepted
[INFO]2022/02/07 19:28:59 share.go:61: _______________________________
[INFO]2022/02/07 19:28:59 share.go:62: file_name: relayd1.yaml
[INFO]2022/02/07 19:28:59 share.go:63: file_hash: v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[INFO]2022/02/07 19:28:59 share.go:64: file_size: 422
[INFO]2022/02/07 19:28:59 share.go:65: link_time: 1644280129
[INFO]2022/02/07 19:28:59 share.go:66: link_time_exp: 0
[INFO]2022/02/07 19:28:59 share.go:67: ShareId: e649fa6300920e58
[INFO]2022/02/07 19:28:59 share.go:68: ShareLink: 2bQvnK_e649fa6300920e58
```
</details>

## `getsharefile`
Download a shared file
```shell
getsharefile SHARE_LINK PASSWORD
```
> Leave the `PASSWORD` blank if it's a public shared file.
>
> `SHARE_LINK` could be found when your use `allshare` to list all available shared files

<details>
  <summary><b>Example</b></summary>

```shell
>getsharefile 2bQvnK_e649fa6300920e58
Request Accepted

[INFO]2022/02/07 19:31:49 share.go:159: get RspGetShareFile RES_SUCCESS request success
[INFO]2022/02/07 19:31:49 share.go:164: FileInfo: [file_size:422 file_hash:"v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0" file_name:"relayd1.yaml" create_time:1644280092 owner_wallet_address:"st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a" share_link:"2bQvnK_e649fa6300920e58"]
[INFO]2022/02/07 19:31:51 query_file_info.go:137: get，RspFileStorageInfo
[INFO]2022/02/07 19:31:51 query_file_info.go:145: download starts: 

[INFO]2022/02/07 19:31:51 client.go:71: connect success
[INFO]2022/02/07 19:31:51 download_task.go:305: downloaded：100.00 % 
[INFO]2022/02/07 19:31:51 print.go:18: ####################################################################################################
```
</details>

## `cancelshare` 
Cancel file share
```shell
cancelshare SHARE_ID
```
> `SHARE_ID` could be found when your use `allshare` to list all available shared files

<details>
  <summary><b>Example</b></summary>

```shell
>cancelshare e649fa6300920e58
Request Accepted

[INFO]2022/02/07 19:35:50 share.go:117: cancel share success: e649fa6300920e58
```
</details>

## `monitor`
View resource utilization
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
>stopmonitor
Request Accepted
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

<details>
  <summary><b>Example</b></summary>

```shell
>updateStake 1000000000 10000 1000000 1
Request Accepted
[INFO]2022/02/07 19:44:57 update_stake.go:24: Sending update stake message to SP! stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z
[INFO]2022/02/07 19:44:57 update_stake.go:37: get RspUpdateStakePP RES_SUCCESS 
[INFO]2022/02/07 19:44:57 rest.go:205: {"height":"0","txhash":"74ACDBE033BB7BB1928D3DBA04CE2476CA112EB752CD329F1BD3ADFEACFD206C","raw_log":"[]"}
[INFO]2022/02/07 19:44:57 update_stake.go:51: The UpdateStake transaction was broadcast
```
The above command will increase 1000000000ustos to stake, use 10000ustos for tx fee and 1000000ustos for tx gas.
</details>

## `wallets`
acquire all wallets' addresses
```shell
>wallets

>[INFO]2022/02/07 19:46:21 account.go:110: st142ndkgqu2earnvp28ur09dg62sd39xqwyux46
```

## `ver`
show version
```shell
>ver
version:%!(EXTRA string=v0.4.0)
```

## `deactivate`
send transaction to Stratos-chain to stop being an active resource node
```shell
deactivate <fee> <gas>
```
<details>
  <summary><b>Example</b></summary>

```shell
>deactivate 10000 1000000
[INFO]2022/02/07 19:47:02 deactivate.go:24: Sending deactivate message to SP! stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z
Request Accepted

[INFO]2022/02/07 19:47:02 deactivate.go:37: get RspDeactivatePP RES_SUCCESS 
[INFO]2022/02/07 19:47:02 rest.go:205: {"height":"0","txhash":"16F62FD1CA4E6429715AE3B88E02BD2A26BFE44EEE502E8DDC65527B7BF5A90F","raw_log":"[]"}
[INFO]2022/02/07 19:47:02 deactivate.go:53: The deactivation transaction was broadcast
```
</details>

## `newwallet`
create new wallet, input password after prompt
```shell
newwallet <nodeName> <hdPath>
```


## `login`
unlock and log in wallet, input password in prompt
```shell
login <wallet-address>
```
<details>
  <summary><b>Example</b></summary>

```shell
>login st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg
input password
Passphrase: 
[INFO]2022/02/07 20:08:46 account.go:138: st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg.json
[INFO]2022/02/07 20:08:46 account.go:91: unlock wallet successfully  st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg
```
</details>