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

Set config key value pairs in the file `configs/config.yaml`, separated by one space. 

```shell
>config <key> <value>
```
<details>
  <summary><b>Example</b></summary>

```shell
>config WalletPassword "stratos"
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

<details>
  <summary><b>Example</b></summary>

```shell
>putstream /mnt/hgfs/code/example_01.mp4
[INFO]2022/02/14 13:59:01 requests.go:106: fileName~~~~~~~~~~~~~~~~~~~~~~~~ example_01.mp4
[INFO]2022/02/14 13:59:01 requests.go:112: fileHash~~~~~~~~~~~~~~~~~~~~~~ v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
Request Accepted
>[INFO]2022/02/14 13:59:06 client.go:49: connect success
[INFO]2022/02/14 13:59:06 video.go:64: ffmpeg version 4.2.4-1ubuntu0.1 Copyright (c) 2000-2020 the FFmpeg developers
[INFO]2022/02/14 13:59:06 video.go:64:   built with gcc 9 (Ubuntu 9.3.0-10ubuntu2)
[INFO]2022/02/14 13:59:06 video.go:64:   configuration: --prefix=/usr --extra-version=1ubuntu0.1 --toolchain=hardened --libdir=/usr/lib/x86_64-linux-gnu --incdir=/usr/include/x86_64-linux-gnu --arch=amd64 --enable-gpl --disable-stripping --enable-avresample --disable-filter=resample --enable-avisynth --enable-gnutls --enable-ladspa --enable-libaom --enable-libass --enable-libbluray --enable-libbs2b --enable-libcaca --enable-libcdio --enable-libcodec2 --enable-libflite --enable-libfontconfig --enable-libfreetype --enable-libfribidi --enable-libgme --enable-libgsm --enable-libjack --enable-libmp3lame --enable-libmysofa --enable-libopenjpeg --enable-libopenmpt --enable-libopus --enable-libpulse --enable-librsvg --enable-librubberband --enable-libshine --enable-libsnappy --enable-libsoxr --enable-libspeex --enable-libssh --enable-libtheora --enable-libtwolame --enable-libvidstab --enable-libvorbis --enable-libvpx --enable-libwavpack --enable-libwebp --enable-libx265 --enable-libxml2 --enable-libxvid --enable-libzmq --enable-libzvbi --enable-lv2 --enable-omx --enable-openal --enable-opencl --enable-opengl --enable-sdl2 --enable-libdc1394 --enable-libdrm --enable-libiec61883 --enable-nvenc --enable-chromaprint --enable-frei0r --enable-libx264 --enable-shared
[INFO]2022/02/14 13:59:06 video.go:64:   libavutil      56. 31.100 / 56. 31.100
[INFO]2022/02/14 13:59:06 video.go:64:   libavcodec     58. 54.100 / 58. 54.100
[INFO]2022/02/14 13:59:06 video.go:64:   libavformat    58. 29.100 / 58. 29.100
[INFO]2022/02/14 13:59:06 video.go:64:   libavdevice    58.  8.100 / 58.  8.100
[INFO]2022/02/14 13:59:06 video.go:64:   libavfilter     7. 57.100 /  7. 57.100
[INFO]2022/02/14 13:59:06 video.go:64:   libavresample   4.  0.  0 /  4.  0.  0
[INFO]2022/02/14 13:59:06 video.go:64:   libswscale      5.  5.100 /  5.  5.100
[INFO]2022/02/14 13:59:06 video.go:64:   libswresample   3.  5.100 /  3.  5.100
[INFO]2022/02/14 13:59:06 video.go:64:   libpostproc    55.  5.100 / 55.  5.100
[INFO]2022/02/14 13:59:06 video.go:64: Input #0, mov,mp4,m4a,3gp,3g2,mj2, from '/mnt/hgfs/code/example_01.mp4':
[INFO]2022/02/14 13:59:06 video.go:64:   Metadata:
[INFO]2022/02/14 13:59:06 video.go:64:     major_brand     : M4V 
[INFO]2022/02/14 13:59:06 video.go:64:     minor_version   : 1
[INFO]2022/02/14 13:59:06 video.go:64:     compatible_brands: M4V mp42isom
[INFO]2022/02/14 13:59:06 video.go:64:     creation_time   : 2015-02-17T14:05:21.000000Z
[INFO]2022/02/14 13:59:06 video.go:64:   Duration: 00:00:20.23, start: 0.000000, bitrate: 3280 kb/s
[INFO]2022/02/14 13:59:06 video.go:64:     Stream #0:0(eng): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 87 kb/s (default)
[INFO]2022/02/14 13:59:06 video.go:64:     Metadata:
[INFO]2022/02/14 13:59:06 video.go:64:       creation_time   : 2015-02-17T14:05:21.000000Z
[INFO]2022/02/14 13:59:06 video.go:64:       handler_name    : Mainconcept MP4 Sound Media Handler
[INFO]2022/02/14 13:59:06 video.go:64:     Stream #0:1(eng): Video: h264 (Baseline) (avc1 / 0x31637661), yuv420p(tv), 1152x720 [SAR 1:1 DAR 8:5], 3186 kb/s, 30 fps, 30 tbr, 30k tbn, 60 tbc (default)
[INFO]2022/02/14 13:59:06 video.go:64:     Metadata:
[INFO]2022/02/14 13:59:06 video.go:64:       creation_time   : 2015-02-17T14:05:21.000000Z
[INFO]2022/02/14 13:59:06 video.go:64:       handler_name    : Mainconcept MP4 Video Media Handler
[INFO]2022/02/14 13:59:06 video.go:64:       encoder         : AVC Coding
[INFO]2022/02/14 13:59:06 video.go:64: [hls @ 0x5615ad0df5c0] Opening 'tmp/v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0/0.ts' for writing
[INFO]2022/02/14 13:59:06 video.go:64: Output #0, hls, to 'tmp/v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0/index.m3u8':
[INFO]2022/02/14 13:59:06 video.go:64:   Metadata:
[INFO]2022/02/14 13:59:06 video.go:64:     major_brand     : M4V 
[INFO]2022/02/14 13:59:06 video.go:64:     minor_version   : 1
[INFO]2022/02/14 13:59:06 video.go:64:     compatible_brands: M4V mp42isom
[INFO]2022/02/14 13:59:06 video.go:64:     encoder         : Lavf58.29.100
[INFO]2022/02/14 13:59:06 video.go:64:     Stream #0:0(eng): Video: h264 (Baseline) (avc1 / 0x31637661), yuv420p(tv), 1152x720 [SAR 1:1 DAR 8:5], q=2-31, 3186 kb/s, 30 fps, 30 tbr, 90k tbn, 30 tbc (default)
[INFO]2022/02/14 13:59:06 video.go:64:     Metadata:
[INFO]2022/02/14 13:59:06 video.go:64:       creation_time   : 2015-02-17T14:05:21.000000Z
[INFO]2022/02/14 13:59:06 video.go:64:       handler_name    : Mainconcept MP4 Video Media Handler
[INFO]2022/02/14 13:59:06 video.go:64:       encoder         : AVC Coding
[INFO]2022/02/14 13:59:06 video.go:64:     Stream #0:1(eng): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 87 kb/s (default)
[INFO]2022/02/14 13:59:06 video.go:64:     Metadata:
[INFO]2022/02/14 13:59:06 video.go:64:       creation_time   : 2015-02-17T14:05:21.000000Z
[INFO]2022/02/14 13:59:06 video.go:64:       handler_name    : Mainconcept MP4 Sound Media Handler
[INFO]2022/02/14 13:59:06 video.go:64: Stream mapping:
[INFO]2022/02/14 13:59:06 video.go:64:   Stream #0:1 -> #0:0 (copy)
[INFO]2022/02/14 13:59:06 video.go:64:   Stream #0:0 -> #0:1 (copy)
[INFO]2022/02/14 13:59:06 video.go:64: Press [q] to stop, [?] for help
[INFO]2022/02/14 13:59:06 video.go:64: [hls @ 0x5615ad0df5c0] Opening 'tmp/v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0/index.m3u8.tmp' for writing
[INFO]2022/02/14 13:59:06 video.go:64: [hls @ 0x5615ad0df5c0] Opening 'tmp/v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0/1.ts' for writing
[INFO]2022/02/14 13:59:06 video.go:64: [hls @ 0x5615ad0df5c0] Opening 'tmp/v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0/index.m3u8.tmp' for writing
[INFO]2022/02/14 13:59:06 video.go:64: [hls @ 0x5615ad0df5c0] Opening 'tmp/v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0/2.ts' for writing
[INFO]2022/02/14 13:59:06 video.go:64: [hls @ 0x5615ad0df5c0] Opening 'tmp/v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0/index.m3u8.tmp' for writing
[INFO]2022/02/14 13:59:06 video.go:64: frame=  607 fps=0.0 q=-1.0 Lsize=N/A time=00:00:20.23 bitrate=N/A speed= 145x    
[INFO]2022/02/14 13:59:06 video.go:64: video:7870kB audio:215kB subtitle:0kB other streams:0kB global headers:0kB muxing overhead: unknown
[INFO]2022/02/14 13:59:06 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:06 upload_slice.go:168: uploaded：0.00 % 
[INFO]2022/02/14 13:59:06 print.go:18: ---------------------------------------------------------------------------------------------------
[INFO]2022/02/14 13:59:06 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:06 upload_slice.go:168: uploaded：0.00 % 
[INFO]2022/02/14 13:59:06 print.go:18: ---------------------------------------------------------------------------------------------------
[INFO]2022/02/14 13:59:06 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:06 upload_slice.go:168: uploaded：0.00 % 
[INFO]2022/02/14 13:59:06 print.go:18: ---------------------------------------------------------------------------------------------------
[INFO]2022/02/14 13:59:06 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:06 upload_slice.go:168: uploaded：0.00 % 
[INFO]2022/02/14 13:59:06 print.go:18: ---------------------------------------------------------------------------------------------------
[INFO]2022/02/14 13:59:07 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:07 upload_slice.go:168: uploaded：36.78 % 
[INFO]2022/02/14 13:59:07 print.go:18: ####################################---------------------------------------------------------------
[INFO]2022/02/14 13:59:07 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:07 upload_slice.go:168: uploaded：61.30 % 
[INFO]2022/02/14 13:59:07 print.go:18: #############################################################--------------------------------------
[INFO]2022/02/14 13:59:07 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:07 upload_slice.go:168: uploaded：98.07 % 
[INFO]2022/02/14 13:59:07 print.go:18: ##################################################################################################-
[INFO]2022/02/14 13:59:07 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:07 upload_slice.go:168: uploaded：98.82 % 
[INFO]2022/02/14 13:59:07 print.go:18: ##################################################################################################-
[INFO]2022/02/14 13:59:07 upload_slice.go:167: fileHash： v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
[INFO]2022/02/14 13:59:07 upload_slice.go:168: uploaded：100.00 % 
```
</details>

## `put`
upload a file. It will consume ozone

```shell
put FILE_PATH
```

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
> View the file hash for each of your files when your `list` your uploaded files.
>
> The downloaded file will be saved into a specific folder `storage` by default under the root directory of your resource node, like

```shell
.
├── accounts
│   ├── st1jn9skjsnxv26mekd8eu8a8aquh34v0m4mwgahg.json
│   └── stsdsp2p1gl9ywg6jdfdgcja70ffum4ectq4fmt26n6z7tt.json
├── configs
│   └── config.yaml
├── peers
│   └── pp-list
├── storage
│   ├── v05ahm50
│   ├── v05ahm52
│   ├── v05ahm53
│   ├── v05ahm55
│   └── v05ahm57
└── tmp
    ├── logs
    └── v05ahm512kfdk6l4icdenaph8ha8nfki8nr4qml0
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
<details>
  <summary><b>Example</b></summary>

```shell
>newwallet ericNode m/44'/606'/0'/0/0
input password
Passphrase: 
Repeat passphrase: 
input bip39 mnemonic (leave blank to generate a new one)
Passphrase: 
[INFO]2022/02/07 20:12:13 setting.go:250: finished changing configuration file  WalletAddress:  19kqa09e8vw0tpwv4uz0syemwnsgytnmeckg525
[DEBUG]2022/02/07 20:12:13 account.go:90: publicKey [4 124 153 28 3 38 220 198 192 176 130 188 35 106 230 188 38 159 129 249 72 104 252 118 64 65 221 138 20 39 16 240 222 163 36 154 3 49 141 66 185 252 215 67 80 73 65 50 77 125 166 209 218 10 21 49 38 202 167 113 19 64 243 144 95]
[INFO]2022/02/07 20:12:13 account.go:91: unlock wallet successfully  19kqa09e8vw0tpwv4uz0syemwnsgytnmeckg525
[INFO]2022/02/07 20:12:13 account.go:40: Create account success , 19kqa09e8vw0tpwv4uz0syemwnsgytnmeckg525
the method sds_newWallet does not exist/is not available
>[WARN]2022/02/07 20:12:13 handler.go:285: Served sds_newWallet [reqid 2 t 29.101µs err the method sds_newWallet does not exist/is not available]
```
</details>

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
















### activate
```shell
activate <amount> <fee> <gas>
```
send transaction to Stratos-chain to become an active PP node

```shell
>activate 100000000 1 600000
[INFO]2022/01/11 15:18:17 activate.go:42: Sending activate message to SP! stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z
Request Accepted
>[DEBUG]2022/01/11 15:18:17 requests.go:932: msgBuf len =  835
[DEBUG]2022/01/11 15:18:17 requests.go:938: target =  result:{}  tx:"{\"tx\":{\"msg\":[{\"type\":\"register/CreateResourceNodeTx\",\"value\":{\"network_id\":\"snode:stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z@127.0.0.1:9083\",\"pubkey\":{\"type\":\"tendermint/PubKeyEd25519\",\"value\":\"JZhVcpSQU7rXzlaiqjpSW4u2n6lE/Q+xHG2GFaUkFkA=\"},\"value\":{\"denom\":\"ustos\",\"amount\":\"100000000\"},\"owner_address\":\"st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a\",\"description\":{\"moniker\":\"stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z\",\"identity\":\"\",\"website\":\"\",\"security_contact\":\"\",\"details\":\"\"},\"node_type\":\"storage\"}}],\"fee\":{\"amount\":[{\"denom\":\"ustos\",\"amount\":\"1\"}],\"gas\":\"600000\"},\"signatures\":[{\"pub_key\":{\"type\":\"tendermint/PubKeySecp256k1\",\"value\":\"A+ahYFukqiKdHcn+hpbJZiyOmdoRc/Ubz3rHGEJpffbh\"},\"signature\":\"GPNK8y5wsjAIKqG3c1Ee5KWsIasDAy+MAuwg/47A6z5gRaCnIohoMZFPI5R9ui+bDtx5I/ervKFFLSbXgM6Rug==\"}],\"memo\":\"\"},\"mode\":\"sync\"}"
[INFO]2022/01/11 15:18:17 activate.go:55: get RspActivatePP RES_SUCCESS 
[INFO]2022/01/11 15:18:17 rest.go:205: {"height":"0","txhash":"53F3DA850DC869C8D7786D6FFF816FEF8CF49BE4A1C091DCB1A349AA9A326FA7","raw_log":"[]"}
[INFO]2022/01/11 15:18:17 activate.go:70: The activation transaction was broadcast
[DEBUG]2022/01/11 15:18:20 requests.go:932: msgBuf len =  2
[DEBUG]2022/01/11 15:18:20 requests.go:938: target =  result:{}
[INFO]2022/01/11 15:18:20 activate.go:81: get RspActivatedPP RES_SUCCESS 
[INFO]2022/01/11 15:18:20 activate.go:84: This PP node is now active
```

### prepay
```shell
prepay <amount> <fee> <gas>
```
prepay stos to get ozone, amount in ustos
```shell
>prepay 1000000000 1 600000
Request Accepted
>[INFO]2022/01/11 15:19:33 prepay.go:22: Sending prepay message to SP! st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a
[DEBUG]2022/01/11 15:19:33 requests.go:932: msgBuf len =  470
[DEBUG]2022/01/11 15:19:33 requests.go:938: target =  result:{}  tx:"{\"tx\":{\"msg\":[{\"type\":\"sds/PrepayTx\",\"value\":{\"sender\":\"st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a\",\"coins\":[{\"denom\":\"ustos\",\"amount\":\"1000000000\"}]}}],\"fee\":{\"amount\":[{\"denom\":\"ustos\",\"amount\":\"1\"}],\"gas\":\"600000\"},\"signatures\":[{\"pub_key\":{\"type\":\"tendermint/PubKeySecp256k1\",\"value\":\"A+ahYFukqiKdHcn+hpbJZiyOmdoRc/Ubz3rHGEJpffbh\"},\"signature\":\"exjzmG/04Qhji+k5imbKRxsFC+ruDctC2z9bQ4MD+/Naqi6U7dwzXPkiAeAiPwJ/47OK/taTccyGqBQaj/ky7g==\"}],\"memo\":\"\"},\"mode\":\"sync\"}"
[INFO]2022/01/11 15:19:33 prepay.go:35: get RspPrepay RES_SUCCESS 
[INFO]2022/01/11 15:19:33 rest.go:205: {"height":"0","txhash":"7A83E5D2C67A0BE434B46F01C0C7FF1A4727EEF09FFF020E0F42D84E6CEEFFE6","raw_log":"[]"}
[INFO]2022/01/11 15:19:33 prepay.go:44: The prepay transaction was broadcast
```
### startmining
start mining
```sh
>startmining
[DEBUG]2022/01/11 15:21:30 start.go:49: Sending ReqMining message to SP
[DEBUG]2022/01/11 15:21:30 setting.go:176: GetSign ==  [187 150 188 126 34 70 207 156 254 28 107 201 99 126 73 164 220 186 107 178 168 100 182 239 138 202 14 79 149 70 23 236 167 199 200 103 78 11 205 124 209 91 227 184 3 44 193 239 211 207 104 98 147 248 60 73 242 217 50 36 56 117 96 10]
Request Accepted
>[DEBUG]2022/01/11 15:21:31 register_chain.go:89: get RspMining &{127.0.0.1:28888 {0xbf0440 0xbf0860 0xbf0540 0xbf04c0 100 false false true} 0 0xc000256008 0xc00041c6f0 0xc00041c700 0xc000c5c6c0 0xc000c5c780 {0 0} 127.0.0.1:28888 [] 0xc00013c300 0x50ad40 0xc000c94930 18 0 0xc00041c6b0 0xc00041c6b8 0 0xc00041c6c0 243 0xc00041c6c8 2273 0xc00041c6d0 8029 0xc00041c6d8 false}
[DEBUG]2022/01/11 15:21:31 requests.go:932: msgBuf len =  2
[DEBUG]2022/01/11 15:21:31 requests.go:938: target =  result:{}
[INFO]2022/01/11 15:21:31 register_chain.go:93: start mining
[DEBUG]2022/01/11 15:21:31 register_chain.go:108: Start reporting node status to SP
[DEBUG]2022/01/11 15:21:34 node_status.go:20: Sending RNS message to SP! p2p_address:"stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z"  cpu:{total_used_percent:27.22  num_cores:4}  memory:{mem_used:7795900416  mem_total:13562990592  swap_mem_used:3231744  swap_mem_total:968105984}  disk:{root_used:53236613120  root_total:147299938304}  bandwidth:{}
```

### put
```shell
put <filepath>
```
upload a file. It will consume ozone
```shell
>put /home/hong/stratos/sds_sp_test/sds/example/relayd1.yaml

[DEBUG]2022/01/11 15:32:24 heart.go:111: SP not yet connected, skip heartbeat
[DEBUG]2022/01/11 15:32:27 path.go:178: newStr /home/hong/stratos/sds_sp_test/sds/example/relayd1.yaml
[DEBUG]2022/01/11 15:32:27 path.go:185: path ======  /home/hong/stratos/sds_sp_test/sds/example/relayd1.yaml
[DEBUG]2022/01/11 15:32:27 upload_file.go:46: ______________path /home/hong/stratos/sds_sp_test/sds/example/relayd1.yaml
[INFO]2022/01/11 15:32:27 requests.go:100: fileName~~~~~~~~~~~~~~~~~~~~~~~~ relayd1.yaml
[DEBUG]2022/01/11 15:32:27 file.go:45: filehash v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[INFO]2022/01/11 15:32:27 requests.go:106: fileHash~~~~~~~~~~~~~~~~~~~~~~ v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[DEBUG]2022/01/11 15:32:27 setting.go:176: GetSign ==  [12 30 73 250 166 76 201 112 64 156 189 176 58 87 93 122 39 154 47 219 74 10 72 196 78 194 85 246 169 249 143 107 1 101 29 14 7 214 17 190 145 6 26 160 188 135 124 185 58 139 131 36 94 189 79 182 1 79 220 39 123 25 111 4]
[DEBUG]2022/01/11 15:32:27 requests.go:141: setting.WalletAddress + fileHash : [115 116 115 100 115 112 50 112 49 120 103 50 106 122 107 117 56 103 112 116 113 54 115 106 112 106 100 57 122 117 115 56 113 101 99 55 97 51 57 112 104 107 118 115 56 52 122 118 48 53 97 104 109 53 54 107 112 50 48 52 98 49 52 118 106 104 113 115 118 112 108 52 118 103 117 98 48 100 57 101 56 52 52 100 105 97 48]
[DEBUG]2022/01/11 15:32:27 requests.go:144: ECC verification ok
Request Accepted
>[DEBUG]2022/01/11 15:32:28 upload_file.go:101: get RspUploadFile
[DEBUG]2022/01/11 15:32:28 requests.go:932: msgBuf len =  235
[DEBUG]2022/01/11 15:32:28 requests.go:938: target =  pp_list:{slice_number:1  slice_offset:{slice_offset_end:422}  pp_info:{p2p_address:"stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6"  network_address:"127.0.0.1:9082"}}  file_hash:"v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0"  task_id:"25ad247e768bb7a7e826eb532ff92cd6bb45ad43a564bf856b7226da60086f5d"  total_slice:1  result:{msg:"ok"}  owner_wallet_address:"st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a"
[INFO]2022/01/11 15:32:28 client.go:70: connect success
[DEBUG]2022/01/11 15:32:28 conn.go:130: conn start 127.0.0.1:53648 -> 127.0.0.1:9082 

[DEBUG]2022/01/11 15:32:28 client.go:72: on connect
[DEBUG]2022/01/11 15:32:28 upload_file.go:147: task.UpConnMap.Store(target.FileHash, conn) v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[DEBUG]2022/01/11 15:32:28 upload_task.go:64: offsetStart = 0 offsetEnd 422
[DEBUG]2022/01/11 15:32:28 upload_task.go:65: sliceNumber 1
[DEBUG]2022/01/11 15:32:28 upload_slice.go:150: sendSlice(pb proto.Message, fileHash string) v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[DEBUG]2022/01/11 15:32:28 upload_slice.go:154: SendMessage(conn, pb, header.ReqUploadFileSlice) &{127.0.0.1:9082 {0xbf0440 0xbf0860 0xbf0540 0xbf04c0 100 false false true} 0 0xc000256140 0xc0001965c0 0xc0001966a0 0xc00044e0c0 0xc00044e120 {0 0} 127.0.0.1:9082 [] 0xc00025e780 0x50ad40 0xc000415650 0 0 0xc000196540 0xc000196548 0 0xc000196580 0 0xc000196588 0 0xc0001965a0 0 0xc0001965a8 false}
[DEBUG]2022/01/11 15:32:28 upload_file.go:227: all slices of the task have begun uploading
[DEBUG]2022/01/11 15:32:28 conn.go:130: read start
[DEBUG]2022/01/11 15:32:28 requests.go:932: msgBuf len =  45
[DEBUG]2022/01/11 15:32:28 requests.go:938: target =  file_hash:"v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0"  slice_size:422
[DEBUG]2022/01/11 15:32:28 upload_slice.go:165: ~~~~@@@@@@@@@@@@@@@@@@@@@@@@@@!!!!!!!!!!!!!!!!!!!!!! v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[INFO]2022/01/11 15:32:28 upload_slice.go:175: fileHash： v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[INFO]2022/01/11 15:32:28 upload_slice.go:176: uploaded：100.00 % 

[DEBUG]2022/01/11 15:32:28 upload_slice.go:66: get RspUploadFileSlice
[DEBUG]2022/01/11 15:32:28 requests.go:932: msgBuf len =  323
[DEBUG]2022/01/11 15:32:28 requests.go:938: target =  result:{}  slice_num_addr:{slice_number:1  slice_offset:{slice_offset_end:422}  pp_info:{p2p_address:"stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6"  network_address:"127.0.0.1:9082"}}  file_hash:"v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0"  slice_hash:"v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o"  p2p_address:"stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z"  wallet_address:"st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a"  slice_size:422  task_id:"25ad247e768bb7a7e826eb532ff92cd6bb45ad43a564bf856b7226da60086f5d"
[DEBUG]2022/01/11 15:32:28 upload_slice.go:75: P get resp upload slice success sliceNumber 1 target.FileHash v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[DEBUG]2022/01/11 15:32:28 upload_slice.go:76: target size = 422
[DEBUG]2022/01/11 15:32:28 upload_slice.go:77: ******************************************
[DEBUG]2022/01/11 15:32:28 upload_slice.go:79: reqReportUploadSliceResultData RspUploadFileSlice
[DEBUG]2022/01/11 15:32:28 requests.go:238: reqReportUploadSliceResultData____________________ 422
[DEBUG]2022/01/11 15:32:28 setting.go:176: GetSign ==  [12 30 73 250 166 76 201 112 64 156 189 176 58 87 93 122 39 154 47 219 74 10 72 196 78 194 85 246 169 249 143 107 1 101 29 14 7 214 17 190 145 6 26 160 188 135 124 185 58 139 131 36 94 189 79 182 1 79 220 39 123 25 111 4]
[DEBUG]2022/01/11 15:32:28 upload_slice.go:85: uploadKeep(target.FileHash, target.TaskId)
[DEBUG]2022/01/11 15:32:28 upload_file.go:237: uploadKeep v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0 25ad247e768bb7a7e826eb532ff92cd6bb45ad43a564bf856b7226da60086f5d
[DEBUG]2022/01/11 15:32:29 upload_slice.go:96: get RspReportUploadSliceResult
[DEBUG]2022/01/11 15:32:29 requests.go:932: msgBuf len =  73
[DEBUG]2022/01/11 15:32:29 requests.go:938: target =  result:{}  slice_num_addr:{slice_number:1  pp_info:{p2p_address:"stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6"  network_address:"127.0.0.1:9082"}}
[DEBUG]2022/01/11 15:32:29 upload_slice.go:100: ResultState_RES_SUCCESS, sliceNumber，storageAddress，walletAddress 1 127.0.0.1:9082 stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6
[DEBUG]2022/01/11 15:32:30 transfer_file.go:23: get ReqTransferNotice
[DEBUG]2022/01/11 15:32:30 requests.go:932: msgBuf len =  225
[DEBUG]2022/01/11 15:32:30 requests.go:938: target =  slice_storage_info:{slice_size:422  slice_hash:"v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o"}  transfer_cer:"8191472b5636250d0a4d66916fcce7b779fbb91c22ea211878753ba24a8657d4"  from_sp:true  storage_pp_info:{p2p_address:"stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6"  wallet_address:"st1ppcc7hmgwnr6e67ad4tcxxyskqpahuc2y4w7yq"  network_address:"127.0.0.1:9082"}
[DEBUG]2022/01/11 15:32:30 transfer_file.go:29: target =  {{{} [] [] 0xc000104ce0} 0 [] slice_size:422  slice_hash:"v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o" 8191472b5636250d0a4d66916fcce7b779fbb91c22ea211878753ba24a8657d4 true p2p_address:"stsdsp2p1faej5w4q6hgnt0ft598dlm408g4p747ymg5jq6"  wallet_address:"st1ppcc7hmgwnr6e67ad4tcxxyskqpahuc2y4w7yq"  network_address:"127.0.0.1:9082" false}
[DEBUG]2022/01/11 15:32:30 transfer_file.go:31: if msg from SP, then self is new storage PP
[DEBUG]2022/01/11 15:32:30 sp_peers.go:59: conn exist, transfer
[DEBUG]2022/01/11 15:32:30 transfer_file.go:43: rspTransferNotice sendTransferToPP 
[INFO]2022/01/11 15:32:30 transfer_file.go:66: get RspValidateTransferCer
[DEBUG]2022/01/11 15:32:30 requests.go:932: msgBuf len =  68
[DEBUG]2022/01/11 15:32:30 requests.go:938: target =  result:{}  transfer_cer:"8191472b5636250d0a4d66916fcce7b779fbb91c22ea211878753ba24a8657d4"
[DEBUG]2022/01/11 15:32:30 transfer_file.go:99: RspValidateTransferCer,TransferCer =  8191472b5636250d0a4d66916fcce7b779fbb91c22ea211878753ba24a8657d4
[DEBUG]2022/01/11 15:32:30 transfer_file.go:107: if transfer cert from SP, then self is the transfer target 
[INFO]2022/01/11 15:32:30 transfer_file.go:197: get RspTransferDownload
[DEBUG]2022/01/11 15:32:30 requests.go:932: msgBuf len =  494
[DEBUG]2022/01/11 15:32:30 requests.go:940: analyse target
[INFO]2022/01/11 15:32:30 transfer_file.go:155: get RspReportTransferResult
[DEBUG]2022/01/11 15:32:30 requests.go:932: msgBuf len =  68
[DEBUG]2022/01/11 15:32:30 requests.go:938: target =  result:{}  transfer_cer:"8191472b5636250d0a4d66916fcce7b779fbb91c22ea211878753ba24a8657d4"
[DEBUG]2022/01/11 15:32:30 transfer_file.go:163: transfer successfully！！！ 8191472b5636250d0a4d66916fcce7b779fbb91c22ea211878753ba24a8657d4
[DEBUG]2022/01/11 15:32:49 heart.go:111: SP not yet connected, skip heartbeat
```

### list <filename>
query a specific uploaded file by filename
```shell
>list

```

### get
```shell
get <sdm://account/filehash|filename>
```
```shell
Request Accepted
>[DEBUG]2022/01/11 15:43:40 query_file_info.go:90: path: sdm://st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a/v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[DEBUG]2022/01/11 15:43:40 setting.go:176: GetSign ==  [68 147 216 55 136 89 120 13 125 39 121 61 97 172 21 82 48 232 26 60 119 80 169 154 86 153 186 175 114 105 5 189 223 160 84 209 54 86 202 206 43 252 183 85 72 67 104 241 155 173 235 167 15 111 69 104 94 135 206 128 244 216 117 4]
[INFO]2022/01/11 15:43:40 query_file_info.go:204: get，RspFileStorageInfo
[DEBUG]2022/01/11 15:43:40 requests.go:932: msgBuf len =  409
[DEBUG]2022/01/11 15:43:40 requests.go:938: target =  p2p_address:"stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z"  wallet_address:"st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a"  slice_info:{slice_storage_info:{slice_size:422  slice_hash:"v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o"}  slice_number:1  visit_result:true  task_id:"259f04f20b17bb2fbfb6d4efe79dadf3146285c3c653f27e7248747e3ff32830"  slice_offset:{slice_offset_end:422}}  file_hash:"v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0"  file_name:"relayd1.yaml"  result:{}  file_size:422  rest_address:"127.0.0.1:18092"  sign:"\xe6\xb1f|\xad\x9e\xfe\xa9h\xfdBV\x03-\xe2+\xc9nj\xa9+\x89\xeb^\x82}$\xb4}7\x80s\x88f~\xa2J\x90\xa2Q\xae9\x94U\x8a{\xb1|\x1fu\x1eɻE\x1d-;W\x88\x90ɻ\xb2\x05"  sp_p2p_address:"stsdsp2p13yakj2xgzzdfcw7kd5gtfcfv2k6sn5egmj64pu"
[DEBUG]2022/01/11 15:43:40 query_file_info.go:208: file hash v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[INFO]2022/01/11 15:43:40 query_file_info.go:212: download starts: 
[DEBUG]2022/01/11 15:43:40 download_slice.go:263: file size: 422  raw file size: 422

[DEBUG]2022/01/11 15:43:40 file.go:211: CheckFileExisting: file Hash v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[DEBUG]2022/01/11 15:43:40 file.go:221: filePath relayd1.yaml
[DEBUG]2022/01/11 15:43:40 file.go:225: no directory specified, thus no file slices
[DEBUG]2022/01/11 15:43:40 download_slice.go:274: taskid =======  259f04f20b17bb2fbfb6d4efe79dadf3146285c3c653f27e7248747e3ff32830
[DEBUG]2022/01/11 15:43:40 file.go:241: CheckSliceExisting sliceHash v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o
[DEBUG]2022/01/11 15:43:40 download_slice.go:279: request download data
[DEBUG]2022/01/11 15:43:40 download_slice.go:290: req =  slice_info:{slice_hash:"v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o"  slice_offset:{slice_offset_end:422}}  p2p_address:"stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z"  wallet_address:"st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a"  file_hash:"v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0"  task_id:"259f04f20b17bb2fbfb6d4efe79dadf3146285c3c653f27e7248747e3ff32830"  req_id:"64682145-6de8-4926-a6f8-de9b28d8d29d"
[INFO]2022/01/11 15:43:40 client.go:70: connect success
[DEBUG]2022/01/11 15:43:40 conn.go:130: conn start 127.0.0.1:53768 -> 127.0.0.1:9082 

[DEBUG]2022/01/11 15:43:40 client.go:72: on connect
[DEBUG]2022/01/11 15:43:40 conn.go:130: read start
[DEBUG]2022/01/11 15:43:40 download_slice.go:301: WWWWWWWWWWWWWWWWWW &{127.0.0.1:9082 {0xbf0440 0xbf0860 0xbf0540 0xbf04c0 100 false true true} 0 0xc0002561f8 0xc000250a90 0xc000250aa0 0xc0004e7c80 0xc0004e7ce0 {0 0} 127.0.0.1:9082 [] 0xc00013cb40 0x50ad40 <nil> 0 0 0xc000250a60 0xc000250a68 303 0xc000250a70 0 0xc000250a78 0 0xc000250a80 0 0xc000250a88 false}
[DEBUG]2022/01/11 15:43:40 download_slice.go:302: ccccccccccccccc &{127.0.0.1:9082 {0xbf0440 0xbf0860 0xbf0540 0xbf04c0 100 false false true} 0 0xc0000102a8 0xc0002506f0 0xc000250700 0xc0004e6fc0 0xc0004e7080 {0 0} 127.0.0.1:9082 [] 0xc00013c2c0 0x50ad40 0xc00017ab60 425 0 0xc0002506c0 0xc0002506c8 267 0xc0002506d0 0 0xc0002506d8 732 0xc0002506e0 647 0xc0002506e8 false}
[DEBUG]2022/01/11 15:43:40 query_file_info.go:218: DownloadFileSlice(&target) {{{} [] [] 0xc000101ae8} 0 []  stsdsp2p1xg2jzku8gptq6sjpjd9zus8qec7a39phkvs84z st142ndkgqu2earnvp28ur09dg62sd39xqwyux46a [slice_storage_info:{slice_size:422  slice_hash:"v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o"}  slice_number:1  visit_result:true  task_id:"259f04f20b17bb2fbfb6d4efe79dadf3146285c3c653f27e7248747e3ff32830"  slice_offset:{slice_offset_end:422}] v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0 relayd1.yaml    422 false 127.0.0.1:18092 [230 177 102 124 173 158 254 169 104 253 66 86 3 45 226 43 201 110 106 169 43 137 235 94 130 125 36 180 125 55 128 115 136 102 126 162 74 144 162 81 174 57 148 85 138 123 177 124 31 117 30 201 187 69 29 45 59 87 136 144 201 187 178 5] stsdsp2p13yakj2xgzzdfcw7kd5gtfcfv2k6sn5egmj64pu }
[DEBUG]2022/01/11 15:43:40 download_slice.go:111: get RspDownloadSlice
[DEBUG]2022/01/11 15:43:40 requests.go:932: msgBuf len =  728
[DEBUG]2022/01/11 15:43:40 requests.go:940: analyse target
[DEBUG]2022/01/11 15:43:40 download_slice.go:139: get a slice -------
[DEBUG]2022/01/11 15:43:40 download_slice.go:140: SliceHash v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o
[DEBUG]2022/01/11 15:43:40 download_slice.go:141: SliceOffset slice_offset_end:422
[DEBUG]2022/01/11 15:43:40 download_slice.go:142: length 422
[DEBUG]2022/01/11 15:43:40 download_slice.go:143: sliceSize 422
[DEBUG]2022/01/11 15:43:40 download_task.go:142: sliceHash v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o
[DEBUG]2022/01/11 15:43:40 file.go:128: sliceHash v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o
[DEBUG]2022/01/11 15:43:40 download_slice.go:237: ReportDownloadResult report result target.FileHash =  v05ahm56kp204b14vjhqsvpl4vgub0d9e844dia0
[DEBUG]2022/01/11 15:43:40 requests.go:285: ################################################################# v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o
[DEBUG]2022/01/11 15:43:40 setting.go:176: GetSign ==  [12 30 73 250 166 76 201 112 64 156 189 176 58 87 93 122 39 154 47 219 74 10 72 196 78 194 85 246 169 249 143 107 1 101 29 14 7 214 17 190 145 6 26 160 188 135 124 185 58 139 131 36 94 189 79 182 1 79 220 39 123 25 111 4]
[DEBUG]2022/01/11 15:43:40 requests.go:449: ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~reqReportTaskBPDatareqReportTaskBPData  taskID == 259f04f20b17bb2fbfb6d4efe79dadf3146285c3c653f27e7248747e3ff32830 traffic ==  422
[DEBUG]2022/01/11 15:43:40 download_slice.go:242: reqReportTaskBPDatareqReportTaskBPDatareqReportTaskBPData
[DEBUG]2022/01/11 15:43:40 download_task.go:270: CheckDownloadOver
[DEBUG]2022/01/11 15:43:40 download_task.go:250: CheckFileOver
[DEBUG]2022/01/11 15:43:40 download_task.go:257: info 422
[DEBUG]2022/01/11 15:43:40 download_task.go:258: sp.RawSize 422
[DEBUG]2022/01/11 15:43:40 download_task.go:260: ok!
[DEBUG]2022/01/11 15:43:45 download_slice.go:308: get RspReportDownloadResult
[DEBUG]2022/01/11 15:43:45 requests.go:932: msgBuf len =  48
[DEBUG]2022/01/11 15:43:45 requests.go:938: target =  result:{}  slice_info:{slice_storage_info:{slice_hash:"v05ahm544d1rdv5khlahdh4ku7bhiub9081toe9o"}}
[DEBUG]2022/01/11 15:43:45 download_slice.go:311: result RES_SUCCESS 
```

