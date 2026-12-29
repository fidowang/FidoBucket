# ScoopConfig

个人 Scoop bucket，收录未进入官方 bucket 的 Windows 软件。

## 收录的软件

| 名称 | 版本 | 说明 |
| --- | --- | --- |
| `daozai` | 0.6.81 | [岛仔 Daozai](https://github.com/Renly1994/xiaotang-daozai)，免费开源的 Windows 桌面灵动岛 |
| `sollin-v3` | 3.2.0+30 | [Sollin Music PC V3](https://github.com/Ryderwe/Sollin-Music-PC-V3)（Lyra），桌面音乐播放器 |

## 使用

```powershell
scoop bucket add scoopconfig https://github.com/<你的GitHub用户名>/ScoopConfig
scoop install scoopconfig/daozai
scoop install scoopconfig/sollin-v3
```

更新软件：

```powershell
scoop update
scoop update daozai sollin-v3
```

卸载：

```powershell
scoop uninstall daozai sollin-v3
scoop bucket rm scoopconfig
```

## 维护

```powershell
# 检查上游是否有新版本
.\bin\checkver.ps1

# 检查版本并更新 manifest 中的 url / hash / extract_dir
.\bin\checkver.ps1 -Update

# 校对哈希
.\bin\checkhashes.ps1

# 检查下载地址
.\bin\checkurls.ps1

# 格式化 JSON
.\bin\formatjson.ps1

# 运行 Pester 测试（需要 BuildHelpers、Pester 模块）
.\bin\test.ps1
```

仓库包含 GitHub Actions 工作流：`ci.yml` 在 push/PR 时运行 lint 测试，`excavator.yml` 每 4 小时检查一次新版本并自动提交更新。

## 备注

- `daozai` 使用官方便携包（ZIP），数据保存在 `%APPDATA%\Daozai`。
- `sollin-v3` 官方仅发布 NSIS 安装包，manifest 通过 `#/dl.7z` 交给 7-Zip 解包后再解出 `$PLUGINSDIR\app-64.7z`。该软件未附带开源许可，`license` 字段暂按 `Proprietary` 标注。
