# 上款助手 SKU · Windows x64

[下载 1.1.0 完整安装包](https://github.com/liu099403-commits/doudian-sku-helper/raw/refs/heads/main/SKUHelper-1.1.0-win64.zip) · 约 19.6 MB · 无需另装 Python 或 Excel

每款生成九列 SKU规格表.xlsx 和一张尺码表.png。Excel 包含颜色、尺码、售卖价、库存、商家编码和身高、体重的上下限。支持预览、改规则和备份后更新单款编码。仅处理本地素材，不登录店铺，不上传、不发布。

## 发给能执行本地命令的桌面助手

> 请按 https://github.com/liu099403-commits/doudian-sku-helper 的 README 在我的 Windows 电脑安装上款助手和 DeepSeek Harness 技能，先核对安装包 SHA256，再安装并运行自检，报告结果。不要修改我的商品素材。

需要本机文件和命令执行权限。普通聊天窗口可参考下面的手动方式。没有为豆包安装专用插件。

## 从 1.0.0 升级

关闭旧版，从新目录解压并按下方步骤安装。安装器核对原版文件后备份变动项，保留自定义商家编码规则。自定义技能冲突时停止，请先备份并核对。旧版安装包仍在仓库中。

## 手动安装

完整解压 ZIP 后双击 Install.cmd。完成后从桌面打开「上款助手 SKU」。使用 DeepSeek Harness 时，重启客户端并新建对话。若未发现技能，可让助手读取下方 SKILL.md 文件。程序没有数字签名，请核对来源和校验值，遇到安全拦截请停止并检查。

## 桌面助手安装步骤

1. 下载上面的 ZIP 到新建的临时目录。用 PowerShell Get-FileHash 核对 SHA256，必须等于 `F9A5FE75B41910E3C77BE9D3188D06F4A86FA4DE30C2CFA7F9E79548D5DBB747`。不一致请停止。
2. 使用 Expand-Archive 完整解压到空目录。进入解压目录，运行 `.\SKUHelper.exe --install`。不需要管理员权限。若同名文件内容冲突，请保留并报告。
3. 运行 `& "$env:LOCALAPPDATA\DoudianSKU\SKUHelper.exe" --check`，确认显示 SKUHelper 1.1.0 OK。检查桌面快捷方式和 `$HOME\.dsh\skills\doudian-sku-helper\SKILL.md`。仅在这些检查通过后报告安装成功。技能是否已加载需在客户端确认。

## 使用示例

> 用上款助手做一下 D:\商品素材 下 a 开头的文件夹，生成 SKU 规格表。

示例目录如下，批量模式只处理直属的小写 a 开头款式。

    D:\商品素材\a示例-101 价格185\
        SKU图\SKU图_1_蓝色.jpg
        SKU图\SKU图_2_红色.jpg
        尺码.txt

尺码.txt 用 UTF-8 保存，例如 XL,2XL,3XL。也能读取同款已有标准表。每个组合默认 100 件，输出到各款目录。原五列与本次规格一致时会自动备份旧表并补四列。缺少尺码时先确认。生成时保留冲突的旧表。

## 上传顺序

1. 首屏「更多资料」上传 SKU规格表.xlsx。
2. 进入编辑页后，在「尺码表 → AI 解析尺码图」手动上传 尺码表.png。每个尺码只出现一次，核对识别结果后再继续。

上衣按实际尺码由小到大取前 N 档体重（斤），依次为 105 以下、105–120、120–135、135–150、150–165、165–180、180–200、200–220。第一档下限留空。最大码身高 140–180 cm，其余 135–175 cm。请确认适用于本款后使用。无法匹配或超过八档时保留基础规格表并提示待处理，不推算尺码图。已有同名图片内容不同时保留并提示核对。

## 命令行

桌面助手也可以直接执行以下 PowerShell 命令。

    & "$env:LOCALAPPDATA\DoudianSKU\SKUHelper.exe" "D:\商品素材"

规则默认为 {货号}-{颜色}-{尺码}。在桌面保存规则后，命令行下次运行会读取本机设置。不同电脑独立保存，不联网同步。更新已有表需在窗口中查看差异并单独确认。

卸载前备份自定义规则。关闭程序后移除本工具的桌面快捷方式、%LOCALAPPDATA%\DoudianSKU 和 %USERPROFILE%\.dsh\skills\doudian-sku-helper 即可。保留自己的素材目录。
