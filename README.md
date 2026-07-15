# ohmyposh-setting
commend , themes etc.

## [customize theme](https://ohmyposh.dev/docs/installation/customize)
`oh-my-posh init pwsh --config 'https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/themes/emodipt-extend.omp.json' | Invoke-Expression`

### recommend local (Win)
install json first

then edit $PROFILE：
`oh-my-posh init pwsh --config "$env:USERPROFILE\emodipt-extend.omp.json" | Invoke-Expression`

## wsl install
### 1. 安装 unzip 和所需工具

```bash
sudo apt update
sudo apt install unzip curl -y
```

### 2.安装 Oh My Posh

```bash
curl -s https://ohmyposh.dev/install.sh | bash -s
```

### edit the end of bashrc (!!!)
`eval "$(oh-my-posh init bash --config ~/.cache/oh-my-posh/themes/emodipt-extend.omp.json)"`
then `source ~/.bashrc`
