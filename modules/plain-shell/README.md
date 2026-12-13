# dsh-plain-shell

DSH 插件（bundle）：接管所有会向系统申请沙箱授权的执行路径——shell 工具、`run_code`、Agent 终端，以及 worktree 与 forge 的 git 调用——让它们以全新非交互进程、当前用户权限直接执行，从而不再由系统沙箱在工作区目录上写入常驻的低完整性标签与 ACL 授权项；另配一道与会话模式联动的逐条审批闸，替代原操作系统级强制作为运行边界。

沙箱后端标记的是工作区目录本身，改动在命令结束后依然存在，并作用于之后在该目录下新建的内容；因此只替换 shell 执行器并不能解决问题，其余路径仍会触发同一套标记。本 bundle 不清理此前受限运行已经留下的标记。

对应 kimi-code / zcode 的「无 OS 沙箱 + 审批式边界」路线，按 DSH 的组合方言与工具管线契约实现。

## 行为

- **shell 执行器替换**：组合补丁插入 dsh-pwsh-local / dsh-bash-local，接管主域 shell 服务；原受限执行器迁入隔离旁路域仅供模式切换器读取。bash/pwsh 工具自动对接直连执行器；工具描述中的 Windows 沙箱条款与 sandbox_permissions 升权字段随执行器身份自动消失，无需模型面干预。
- **其余沙箱调用点接管**：`run_code`、Agent 终端与 worktree / forge 的 git 调用都经 `ctx.sandbox.confine` 取授权。本 bundle 在开关打开时让该调用返回原 argv，因此这些路径同样不写标签；开关关闭时原样转交给真实 provider。约束强度如实报为 `partial`（契约没有「无约束」这一档），不会被误当成已受管。
- **审批闸**：插件监听 tools/pre-execute，按会话文件策略模式决定：
  - danger-full-access：直接放行；
  - read-only：每条命令先问；
    - workspace-write：命中危险模式（递归删除、格式化、磁盘与引导变更等）先问，其余直接执行。

  闸覆盖 `bash`、`pwsh` 与 `run_code`：这三者都会因本 bundle 而脱离沙箱，只覆盖前两者会留下一条不经审批的执行路径。
  「先问」返回 ask 决策，由 DSH 工具管线经 ctx.approval 弹出既有批准卡；用户拒绝或无可用应答通道即拒绝该调用（失败关闭）。
- **模式切换器无损**：permission 行（GUI 模式切换器的服务端）构造时要求 ctx.shell 为受限执行器。本 bundle 给 pwsh-sandbox、bash-sandbox、permission 三个基础行统一加上 shell: dsh-plain-shell-confining 的隔离标签：loader 的 provision 迁移逻辑把受限执行器的 shell 服务键原地迁入该旁路域，permission 服务在那里继续读到「会受限」的执行器身份；bash/pwsh 工具在主域对接新插入的直连执行器。不禁用任何基础行，增量应用时没有 dispose 竞态；受限执行器从不被执行调用，不产生任何 ACL 或完整性副作用。
- **文件工具不变**：write / edit 等继续按会话模式走进程内门禁（read-only 只读、workspace-write 限工作区）。
- **run_code 一并直连**：程序传输同样经 `ctx.sandbox.confine`，因此与 shell 工具一致地不再写入工作区标记，其审批与其他运行共用同一道闸。
- **提示词**：bash / pwsh / run_code 任一可见时追加一段引导（直连执行、遭拒后换路径、文件工具语义不变）；都不可见时不占上下文。

## 配置

在 profile 的 cordis.patch.yml（或插件页）覆盖本行即可：

```yaml
- id: plain-shell-gate
  name: dsh-plain-shell
  config:
    gate: auto          # auto | ask-all | off
    dangerousPatterns:  # 省略用内置默认；给出则整体替换
      - '\brm\s+(-[a-z]*r|-[a-z]*f)'
```

## 回滚

在插件页禁用或移除本 bundle，重启后恢复内置受限执行器。历史遗留的授权 ACE 可用 DSH 的沙箱诊断技能清理。

## 验证

```
node --check index.js
```

安装后开新会话：bash/pwsh 工具不再带 sandbox_permissions 字段；workspace-write 下普通命令直接执行、危险命令弹批准卡；`run_code` 与终端同样不经沙箱，且 `run_code` 在只读会话中须审批；模式切换器照常可用；命令执行后工作区目录不再出现新的低完整性标记。

## 已知边界

- 已有残留不清理（见上）：本 bundle 只阻止新的标记，历史标记需用 DSH 的沙箱诊断技能处理。
- 危险命令识别是静态正则，无法语义级判定；模式列表可整体替换。
- 审批策略为 never 的会话中 ask 会失败关闭；闸在 danger 模式本就放行，不受影响。

## 版本控制

随主包发布，远端见主仓 README。
