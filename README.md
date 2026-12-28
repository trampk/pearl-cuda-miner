PCM miner

Dev Fee 1%

Supported algorithms Nvidia:

1. Pearl (default) -a pearl or --algo pearl or pearlhash in HiveOs 
2. Quantus -a quantus or --algo quantus or quantus in HiveOs
3. Neb -a neb or --algo neb or nebhash in HiveOs

https://t.me/+hu2FqT-zz2ExODA6



<details>
<summary><strong>HiveOs Flight Sheet</strong></summary>

<div align="left">
<img src="https://github.com/user-attachments/assets/78356d9a-edf4-4ec0-834a-6227304884f5" alt="PCM miner HiveOS flight sheet" width="50%" />
</div>

```json
{
  "name": "PCM miner 0.0.3j",
  "isFavorite": false,
  "items": [
    {
      "coin": "PEARL",
      "pool_ssl": false,
      "wal_id": 11040229,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "pcm-miner",
      "miner_config": {
        "url": "stratum+tcp://prl-eu.kryptex.network:7048",
        "algo": "pearlhash",
        "miner": "pcm-miner",
        "template": "%WAL%.%WORKER_NAME%",
        "install_url": "https://github.com/trampk/pearl-cuda-miner/releases/download/v0.0.3k/pcm-miner-0.0.3k.tar.gz"
      },
      "pool_geo": []
    }
  ]
}
```

</details>

press S to switch to extended statistics

OC:

--cclk --coff --mclk --moff --pl --fan

example --cclk 1430 --coff 255 --mclk 810 --moff 0 --pl 120 --fan 60

GPU SELECTION:

--gpus 0,1,2,3,4,5 etc.

AUTOTUNE:

--uv (standart tune ~30-60 min)

--uv-hard (hard tune ~30-90 min average)

--uv-reset (tune reset)


--uv 0,2,3 for selected gpu

--uv-hard 0,2,3 for selected gpu

--uv-reset 0,2,3 (tune reset for selected gpu)

VOLTAGE (EXPERIMENTALLY):

--vddc (set the voltage mV)

--vddoff (voltage offset mV)

Example: 

--uv-hard --vddoff -10

--vddoff -30

--vddc 855

RESERVE POOL:

-o stratum+tcp://prl-eu.kryptex.network:7048 -u wallet.worker -o stratum+tcp://prl-us.kryptex.network:7048

OR

-o stratum+tcp://prl-eu.kryptex.network:7048 -u wallet1.worker -p x -o stratum+tcp://prl-us.kryptex.network:7048 -u wallet2.worker -p x

MMPOS (Thanks Mind163)

MMPOS Arguments*

pcm-miner --algo pearl -o stratum+tcp://%pool_server%:%pool_port% -u %user%

Linux

./pcm-miner --algo pearl -o stratum+tcp://prl-eu.kryptex.network:7048 -u wallet.worker

SSL

./pcm-miner --algo pearl -o stratum+ssl://prl-eu.kryptex.network:8048 -u wallet.worker
