This page describes how to include the golem settings and keys into your regular backup.
The default folder locations will be used, if you use a custom data-dir the same steps apply from that folder.
We will only focus on the mainnet settings and keys, replace the `mainnet` folder with `rinkeby` to target the testnet settings.

The default data directory can be found in `<USER_DATA>/golem/`, the location of USER_DATA differs per OS:
- Windows = `%LOCALAPPDATA%\golem\golem\`
- Mac Os = `~/Library/Application\ Support/golem/`
- Linux in `~/.local/share/golem/`

On windows `%LOCALAPPDATA%` is by default: `C:\Users\<username>\AppData\Local\`

From this data directory you want to include in your backup:
- Ethereum keys: `default/mainnet/keys/keystore.json`
- GUI settings: `config.json`
- Golem settings: 
  - `default/mainnet/app_cfg.ini`
  - `default/mainnet/environments.ini`
  - `default/mainnet/golem.db`