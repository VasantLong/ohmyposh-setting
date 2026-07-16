# ohmyposh-setting

commend , themes etc.

## [customize theme](https://ohmyposh.dev/docs/installation/customize)

```bash
oh-my-posh init pwsh --config 'https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/themes/emodipt-extend.omp.json' | Invoke-Expression
```

### recommend local (Win)

install json first

then edit `$PROFILE`：

```bash
oh-my-posh init pwsh --config "$env:USERPROFILE\emodipt-extend.omp.json" | Invoke-Expression
```

## wsl install

### 1. (如果curl失败)安装 unzip 和所需工具

```bash
sudo apt update
sudo apt install unzip curl -y
```

### 2. 安装 Oh My Posh

```bash
curl -s https://ohmyposh.dev/install.sh | bash -s
```

### 3. edit the end of bashrc (!!!)

```bash
eval "$(oh-my-posh init bash --config ~/.cache/oh-my-posh/themes/emodipt-extend.omp.json)"

source ~/.bashrc
```

### 同理可以配置在zsh上，毕竟zsh的自动补全和command提示插件比较方便

## Maple Mono Font

[download](https://github.com/subframe7536/maple-font/releases/tag/v7.9)

在各种terminal使用Maple-Mono-NF-CN字体

e.g. vscode settings.json font

```json
{
    "workbench.colorTheme": "Monokai Pro",
    "workbench.iconTheme": "Monokai Pro Icons",
    "terminal.integrated.fontFamily": "Maple Mono NF CN",
    "github.copilot.enable": {
        "*": true,
        "plaintext": false,
        "scminput": false
    },
    "git.autofetch": true,
    "[markdown]": {
        "editor.defaultFormatter": "DavidAnson.vscode-markdownlint"
    },
    "editor.fontFamily": "'Maple Mono NF CN', monospace",
    "editor.fontLigatures": true
}
```
