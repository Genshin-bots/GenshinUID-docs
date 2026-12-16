# 为GsCore安装插件<Badge type="tip" text="简单" />

::: tip

本文默认装插件时你**没有**安装任何插件，

即你**【没有】**执行[安装GsCore](../Started/InstallCore)一节中的*最后一步【安装所需插件】*。

即使是安装了也没有关系，只需要把安装的插件名字换成其他，依旧是一样的安装方式。

:::

### 命令安装<Badge type="tip" text="简单" />

已经启动Bot、GsCore，则只需要确保自己有`master`权限。

<ChatPanel title="聊天界面">
<ChatMessage nickname="Wuyi无疑">core安装插件GenshinUID</ChatMessage>
<ChatMessage nickname="GsCore">🚀 开始安装...请稍等一段时间...</ChatMessage>
<ChatMessage nickname="GsCore">🎉 安装成功！请发送`core重启`以应用插件！.</ChatMessage>
</ChatPanel>

::: tip 依赖插件与推荐插件

若插件在 `pyproject.toml` 中声明了必需依赖（例如 `GenshinUID` 依赖元插件 `core_mihoyo`），通过网页控制台插件商城或 `core安装插件` 安装时，Core 会先自动安装或升级必需依赖再加载主插件；如声明了推荐插件（例如 `GsMail`），可按需勾选安装或跳过。

:::

### 手动安装<Badge type="warning" text="普通" />

```sh
cd gsuid_core
cd plugins

# 本文以安装GenshinUID / StarRailUID插件为范例

# 安装v4 GenshinUID（首次启动时 Core 会自动补装商店内的必需依赖如 core_mihoyo）
git clone -b v4 https://github.com/KimigaiiWuyi/GenshinUID.git --depth=1 --single-branch

# 安装StarRailUID
git clone https://github.com/baiqwerdvd/StarRailUID.git --depth=1 --single-branch

# 返回主目录
cd ../

# 启动Bot（如此时GsCore正在运行，请先使用Ctrl+C快捷键关闭GsCore，无需重启Bot（如NoneBot2））
uv run core
```
