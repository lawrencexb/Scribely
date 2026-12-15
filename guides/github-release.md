# 在 GitHub 发布 Scribely

## Windows 与 macOS 联合发布

在源码根目录运行以下命令。第一条只生成本地副本并校验，第二条只检查发布目录。

```powershell
.\scripts\Merge-PlatformReleases.ps1 -WindowsDirectory D:\scribely\Release\Win_Release1.0.17 -MacDirectory D:\scribely\Release\Mac_Release1.0 -ReleaseVersion 1.0.17
.\scripts\Publish-GitHubRelease.ps1 -ReleaseDirectory .\artifacts\publication\Release -VerifyOnly
```

保持 Windows 发布根目录的文档与输入版本一致。Mac 目录应包含 DMG、两个 ZIP、三个同名 .sha256 和 macos_readme.md。合并时将校验值汇总到 SHA256SUMS.txt。更换版本时更新输入路径，已发布的标签使用新批次号。releaseVersion 是发布批次，version 和 macos.version 分别表示两个客户端版本。

确认后将 -VerifyOnly 换为 -Draft，会向 main 写入文档和发布工作流并上传草稿，需要工作流写入权限。核对草稿后再通过 Actions 发布。下方为单独发布 Windows 的流程。

## 单独发布 Windows

目标：让访问者在仓库右侧看到 Releases，点击版本后看到发布说明，并能下载基础绿色包。当前方案不需要合并脚本：基础 ZIP 独立运行，Hy-MT3 ZIP 按需下载。

## 1. 准备仓库文件

打开 https://github.com/lawrencexb/Scribely 。如果仓库仍为空，先在页面创建一个 README 并提交到 `main`，再上传本地发布目录中的文档。

`D:\scribely` 是准备好的发布目录。提交根目录 README、LICENSE、NOTICE、RELEASE_NOTES、release.json、SHA256SUMS、help.html，以及 `.github`、`images`、`guides`、`thirdpart-licenses` 和 `.gitignore`。

**不要把 `Release` 文件夹提交到 Git。** `.gitignore` 已忽略它；其中的大文件应上传为 Release 附件。也不要上传开发目录的 `.tools`、`artifacts`、模型源目录或个人 `setting.json`。

如果仓库保持 Private，只有有权限的人能访问。面向所有人分发时，在确认仓库只包含允许公开的内容后，到 Settings → General → Danger Zone → Change repository visibility 改为 Public。此步骤会公开仓库内容和历史，应由仓库所有者操作。

## 2. 开启右侧 Releases 展示

在仓库 Code 首页右侧找到 About，点击旁边的齿轮。若界面提供 “Include in the home page / Releases”，勾选 Releases 并保存。已有版本但不显示时也检查此设置。GitHub 界面可能因布局变化而略有不同；下方 `/releases` 地址始终可直接访问。

## 3. 创建版本并填写说明

1. 打开 https://github.com/lawrencexb/Scribely/releases ，点击 **Draft a new release / Create a new release**。
2. 点击 **Choose a tag**，输入与本地 `release.json` 一致的版本，例如 `v1.0.13`。首次使用此标签时选择 **Create new tag on publish**，Target 选择 `main`。
3. Release title 填写 `Scribely v1.0.13`，版本号以实际生成结果为准。
4. 用文本编辑器打开 `D:\scribely\RELEASE_NOTES.md`，把全文粘贴到 **Describe this release**。点击 Preview，确认标题、下载表、安装步骤正常。
5. 不要只上传 RELEASE_NOTES 文件而把正文留空；GitHub 不会自动将附件内容显示为正文。

## 4. 上传附件并正式发布

在附件区拖入 `D:\scribely\Release\Release<版本号>` 内 `release.json` 的 `githubAssets` 字段列出的文件：

- `Scribely-版本-win-x64-portable.zip`：普通用户必需，解压即用。
- `Scribely-版本-hymt3-model.zip`：可选大模型。
- `scribely-tutorial.mp4`：教程下载。
- `SHA256SUMS.txt`、`release.json`、`RELEASE_NOTES.md`：校验信息与说明。

所有附件必须小于 2 GiB。等待上传完成，确认附件名、版本号和本地文件一致。

这是稳定正式版时，不勾选 **Set as a pre-release**；选择 **Set as the latest release**（若显示），然后点击 **Publish release**。选择 Save draft 只保存草稿，普通用户看不到草稿。

发布后，用未登录浏览器打开仓库：检查右侧 Releases、版本正文、下载链接和图片；下载基础 ZIP，在新文件夹解压运行 `Start.cmd`。私有仓库无法通过未登录方式验收。

## 5. 更省事的本地命令

开发仓库提供 `scripts/Publish-GitHubRelease.ps1`。先安装并登录 GitHub CLI：`gh auth login`。在开发仓库执行：

```powershell
./scripts/Publish-GitHubRelease.ps1 -ReleaseDirectory D:\scribely\Release
```

脚本核验大小和 SHA256，通过 GitHub API 提交发布目录的文档到目标仓库 main，然后创建草稿、上传附件并校验 GitHub 返回的 SHA256，最后正式发布并设置为 Latest。默认目录为 `D:\scribely\Release`，所以可直接运行脚本。加 `-Draft` 可只上传草稿。上传失败可重新运行；已正式发布的版本拒绝覆盖，下次先打包生成新版本。脚本不会更改仓库公开/私有状态，也不会推送开发仓库的上游。

开发仓库内也提供手动 Actions 工作流 “Publish prepared release”：先上传草稿附件，再在 Actions 中输入标签运行。默认只验证并更新说明；明确勾选 publish 才正式发布。它不会尝试从云端访问你电脑的 D 盘。本地发布脚本跳过 `.github/workflows`；如需使用 Actions，可使用拥有 workflow 权限的凭据另行上传工作流，本地一键发布不需要此权限。

## 6. 图片和视频

README 的 PNG/JPG 使用仓库相对路径；上传 `images` 后可正常显示。支持页面二维码也使用真实 JPG 文件，不再依赖 Base64。

中英文 README 和帮助页提供 [YouTube 视频教程](https://youtu.be/bqUe28QWlN0)。包内打开 `help.html` 可离线观看。


可选网页版：Settings → Pages → Deploy from a branch → `main` / `(root)`。部署成功后以 GitHub 显示的实际站点地址加 `/help.html` 访问播放器，验证后再放进 README。私有仓库的 Pages 可用性和访问权限取决于账户方案，不应假定它已公开。

官方参考：[创建 Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)、[附件大小限制](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)、[视频附件](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files)。
