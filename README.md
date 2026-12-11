# cloudcmputer

按需启动、用完即弃的 **Windows 桌面** —— GitHub Actions + Tailscale,零服务器零成本。

需要一台 Windows 机器时手动点一下,十几秒后就有一台干净的 Windows 可以 RDP 进去;干完活机器随 runner 一起销毁,不留下任何数据。

## 工作原理

| 步骤 | 动作 |
| --- | --- |
| 1 | 在 `windows-latest` runner 上开启远程桌面并放行防火墙 |
| 2 | 创建本地管理员账号 `NvdAdmin` |
| 3 | 安装 Tailscale,用 `TAILSCALE_AUTHKEY` 加入你的 tailnet,拿到 Tailscale IP |
| 4 | 保活循环,最长 48 小时(可调),到期机器销毁 |

GitHub 托管 runner 不接受公网入站连接,所以只能通过 Tailscale 这层私有网络访问。

## 能拿来做什么

Windows 专属、又不值得为它专门买台机器的活:

- Excel / PowerPoint 的 COM 自动化,批量出报表
- 注册表、系统策略、只能在 Windows 上装的软件包
- .NET Framework 老程序、Windows 版工具链(Visio、AutoCAD 之类)
- 需要真实 Windows 环境的编译、打包、兼容性验证
- 临时跳板机

## 准备

### 1. workflow 文件

GitHub 只识别 `.github/workflows/` 目录下的 workflow。这个文件需要手动添加一次,放在:

```
.github/workflows/windows-rdp.yml
```

内容要点:密码从 `RDP_PASSWORD` secret 读取,日志里不打印密码,保活时长通过 `keepalive_minutes` 输入项调整(默认 2880 分钟 = 48 小时)。

### 2. 两个 Actions Secret

Settings → Secrets and variables → Actions → New repository secret:

| Secret | 用途 |
| --- | --- |
| `TAILSCALE_AUTHKEY` | Tailscale authkey,机器靠它加入你的 tailnet |
| `RDP_PASSWORD` | `NvdAdmin` 的登录密码,只从 secret 读取 |

### 3. 你自己的机器

装好 Tailscale,并加入同一个 tailnet。

## 用法

1. 仓库 → Actions → 左侧选 **Windows Cloud RDP** → 右上角 **Run workflow**
2. `keepalive_minutes` 填挂机时长,默认 `2880`(48 小时)
3. 跑起来后,日志会打印 Tailscale IP
4. 本机 `mstsc` → 填那个 IP → 用 `NvdAdmin` 和 `RDP_PASSWORD` 的值登录
5. 干完直接在 Actions 页面 cancel 掉这次 run,机器立刻释放

## 成本

公开仓库跑标准 GitHub-hosted runner **完全免费**:Actions 分钟无限,不涉及配额,不需要付费方案,不需要绑支付方式。

## 边界:它不是服务器

**技术上它当不了服务器:**

- GitHub 托管 runner 不接受公网入站连接,没有对外的 IP 端口 —— 这也是必须走 Tailscale 的原因,不是设计洁癖
- 每次触发都是全新机器,上一次的文件、配置、装的软件全部消失
- 机器最多存活 `keepalive_minutes` 指定的时长,到期随 runner 一起销毁
- 托管 runner 单个 job 上限 5 天,本 workflow 远低于这个上限

**条款上也不建议这么用:** GitHub 对托管 runner 的附加条款明确写着,不得从事「与该仓库所属软件项目的生产、测试、部署、发布无关的活动」,也不得把 Actions 当成 CDN 或 serverless 应用的一部分、给 GitHub 的服务器造成不成比例的负担。违规后果从终止 job、限制 Actions,到禁用仓库、封停账号。

**实际风险评估:低。** 这个用法是手动触发、频率低、负载轻、不对外提供服务,不构成「不成比例的负担」,而且这个仓库只服务这一个项目。但如果要彻底避开争议,唯一合规的免费方案是 **self-hosted runner** —— 在你自己的 Windows 机器上注册一个 runner,Actions 分钟同样完全免费(自托管 runner 不消耗任何额度),也不受托管 runner 那条限制。代价是那台 Windows 机器得是你自己的。

## 限制

- **状态不保留** —— 每次触发都是全新机器,上次的东西不会留下,要留的自己同步出来
- **一次性会话** —— 最多 48 小时后销毁,适合临时任务,不适合当长期服务器
- **只走 Tailscale** —— 没有公网端口,托管 runner 不允许公网入站
- **Windows 分钟按 2 倍计** —— 公开仓库不消耗额度所以无所谓;真要转私有的话,`keepalive_minutes` 得调小

## 安全提醒

本仓库早期版本曾在 `windows-rdp.yml` 里硬编码过 RDP 管理员密码,并且当时仓库是公开的。如果你看到过旧版本:

- 把那个密码当作**已泄露**,务必轮换,并检查是否复用在其他服务上
- 旧 commit 里的明文需要重写历史才能彻底清除(`git filter-repo --replace-text`,需要 PAT;或者直接删除仓库一次性了结)
- 当前版本不再往日志里打印密码
