# ip

```
-Version, -V, -human-readable, -human, -h, -4, -6, -family, -f, -batch, -b, -stats, -s, -details, -d, -oneline, -o, -json, -j, -pretty, -p, -brief, -br, -color, -c, -timestamp, -t, -resolve, -r, -netns, -n, -loops, -l, -all, -a, addr, link, route, neigh, rule, netns, monitor, tunnel, tuntap
```

## -Version / -V

**功能：** 打印 ip 工具的版本信息后立即退出。

**基本语法：**
```bash
ip -V
```

**说明：**
- 输出的是 ip 工具自身的版本号，可用于确认 iproute2 的版本，例如 `ip utility, iproute2-6.1.0`。
- 等价的长写法为 `-Version`。
- 打印完版本后直接退出，命令行上位于其后的对象与子命令不会再被处理。
- 只读取编译期信息，不访问内核，也不需要 root 权限。

---

## -human-readable / -human / -h

**功能：** 以带单位后缀的易读形式输出统计数值。

**基本语法：**
```bash
ip -h -s link show eth0
```

**说明：**
- 只改变统计类数值的显示，例如字节数、包数会带上合适的单位后缀。
- 等价写法为 `-human` 与 `-human-readable`。
- 只影响数值显示，不改变命令选择的对象或执行的动作。
- 需要精确原始数值时应使用默认输出。

---

## -4

**功能：** 把后续命令的协议族限定为 IPv4。

**基本语法：**
```bash
ip -4 addr show dev eth0
```

**说明：**
- 是 `-family inet` 的简写。
- 必须写在对象名之前，例如 `ip -4 addr show`。
- 省略协议族时 ip 会从命令其余参数推断，推断不出则回落到默认族，通常是 inet 或 any。
- 只作用于本次命令，不改变系统的其他设置。

---

## -6

**功能：** 把后续命令的协议族限定为 IPv6。

**基本语法：**
```bash
ip -6 route show
```

**说明：**
- 是 `-family inet6` 的简写。
- 与 `-4` 一样属于全局选项，必须出现在对象之前。
- 只影响本次命令选择与显示的对象，不改变内核中的地址或路由。
- 查询 IPv6 邻居、IPv6 路由或 IPv6 地址时配合相应的对象使用。

---

## -family / -f

**功能：** 显式指定命令所使用的协议族。

**基本语法：**
```bash
ip -f inet6 neigh show
```

**说明：**
- 取值可以是 inet、inet6、bridge、mpls 或 link，其中 link 表示命令不涉及任何网络协议。
- 未给出时 ip 从其余参数推断协议族；信息不足时回落到默认族，通常是 inet 或 any。
- `-4`、`-6`、`-B`、`-M`、`-0` 分别是 inet、inet6、bridge、mpls、link 的简写形式。
- 属于全局选项，必须写在对象名之前才能生效。

---

## -batch / -b

**功能：** 从文件读取多条命令并按顺序批量执行。

**基本语法：**
```bash
ip -b /etc/network/routes.txt
```

**说明：**
- 文件中的每一行按一条完整命令解析，等效于逐条手工执行。
- 默认在第一条失败的命令处终止；配合 `-force` 可以跳过错误继续执行。
- 即使使用 `-force`，只要过程中出现过错误，最终返回码仍为非零。
- 批量中的写操作同样需要 root 或 CAP_NET_ADMIN 权限。

---

## -stats / -s

**功能：** 输出更详细的统计信息。

**基本语法：**
```bash
ip -s link show eth0
```

**说明：**
- 出现一次增加一层信息，重复给出会继续增加输出量，例如 `ip -s -s link show eth0` 比单次 `-s` 更详细。
- 等价写法为 `-statistics`。
- 用在 flush 子命令上时，会报告删除的条目数与刷新轮次；给两次还会列出被删除条目的明细。
- 统计值通常是包数、字节数或时间值，按设备与对象类型有所不同。

---

## -details / -d

**功能：** 输出对象的更多细节字段。

**基本语法：**
```bash
ip -d link show eth0
```

**说明：**
- 对 link 会额外显示设备类型相关的参数，例如 vlan、vxlan、bridge 的配置项。
- 对 `ip tuntap show` 会列出打开该设备的进程信息。
- 只影响显示内容，不改变命令实际执行的动作。
- 与 `-s` 关注点不同，前者扩展字段、后者扩展统计，两者可以同时使用。

---

## -oneline / -o

**功能：** 把每条记录压缩到一行，用反斜杠替换换行。

**基本语法：**
```bash
ip -o addr show
```

**说明：**
- 记录之间的换行被替换成 `\` 字符，记录因此首尾相接。
- 便于用 `wc -l` 统计条目数量，也便于用 `grep` 逐条过滤。
- 与 `-br` 都属于压缩输出，但 `-br` 会重排为表格列，`-o` 只处理换行。

---

## -json / -j

**功能：** 以 JSON 格式输出结果。

**基本语法：**
```bash
ip -j addr show
```

**说明：**
- 默认是紧凑 JSON，字段之间没有多余空白，便于机器解析。
- 配合 `-p` 会增加缩进与换行，便于人工查看。
- 指定该选项后 `-c` 的颜色控制被忽略。
- 不同对象输出的 JSON 结构不同，脚本应以实际字段为准。

---

## -pretty / -p

**功能：** 为 JSON 输出增加缩进，使其便于阅读。

**基本语法：**
```bash
ip -j -p link show eth0
```

**说明：**
- 本身不切换输出格式，通常与 `-j` 一起使用才有意义。
- 只改变排版，不改变字段内容与取值。
- 紧凑格式解析效率更高，只在调试或查看时使用缩进格式。

---

## -brief / -br

**功能：** 以简化的表格形式只输出基本信息。

**基本语法：**
```bash
ip -br addr show
```

**说明：**
- 目前只有 `ip addr show`、`ip link show` 与 `ip neigh show` 支持该选项，其他命令会忽略它。
- 每行一个对象，按固定列输出接口名、状态与地址或邻居信息，便于快速扫读。
- 输出经过裁剪，字段不如完整输出齐全，不适合需要全部属性的解析场景。

---

## -color / -c

**功能：** 控制输出是否使用彩色。

**基本语法：**
```bash
ip -c addr show
```

**说明：**
- 省略参数或写 `always` 时无条件着色，`auto` 只在标准输出是终端时着色，`never` 关闭着色。
- 重复给出时以最后一个为准。
- 与 `-json` 同时使用时该选项被忽略。
- 背景明暗可以通过 COLORFGBG 环境变量影响配色，例如 `COLORFGBG=";0" ip -c a`。

---

## -timestamp / -t

**功能：** 在 monitor 输出的事件前显示时间戳。

**基本语法：**
```bash
ip -t monitor
```

**说明：**
- 时间戳单独占一行，格式为 Timestamp: Day Month DD hh:mm:ss YYYY usecs usec。
- 只对 `ip monitor` 有意义，其他对象与子命令不使用它。
- 需要单行短格式时使用 `-ts`（`-tshort`）。

---

## -resolve / -r

**功能：** 用系统名称解析把地址显示为 DNS 名称。

**基本语法：**
```bash
ip -r route show
```

**说明：**
- 只改变输出显示，内核中保存的地址与路由不会变化。
- 依赖系统的 resolver 配置，反解不到名称的地址仍以数字形式显示。
- 需要可用的名称解析环境，离线或解析异常时输出可能与数字形式一致。

---

## -netns / -n

**功能：** 切换到指定网络命名空间后执行命令。

**基本语法：**
```bash
ip -n red addr show
```

**说明：**
- 等价于执行 `ip netns exec red ip ...`，只是省去了再调用一次 ip 的过程。
- 名字对应 `/run/netns/` 下的命名网络命名空间，需先由 `ip netns add` 创建。
- 属于全局选项，必须写在对象与子命令之前。
- 进入其他命名空间操作设备通常需要 root 权限。

---

## -loops / -l

**功能：** 限制 `ip address flush` 的最大循环轮数。

**基本语法：**
```bash
ip -l 20 addr flush dev eth0
```

**说明：**
- 只影响 `ip address flush`，默认最多循环 10 轮。
- 取值为 0 时表示一直循环，直到所有地址都被删除。
- 当地址被其他进程不断重新添加时，轮数上限可避免命令长时间无法结束。

---

## -all / -a

**功能：** 把命令作用于全部对象。

**基本语法：**
```bash
ip -a netns del
```

**说明：**
- 是否生效取决于子命令是否支持该选项，目前 `netns del` 与 `netns exec` 可用。
- 用在 `netns del` 上会删除全部命名网络命名空间。
- 用在 `netns exec` 上会在每个命名空间中同步执行命令，并在执行前打印命名空间名。
- 该选项不能替代具体的设备名或地址，只在支持它的子命令中有意义。

---

## addr

**功能：** 管理网络设备上绑定的 IPv4 与 IPv6 协议地址。

**基本语法：**
```bash
ip addr add 192.168.1.10/24 dev eth0
```

**说明：**
- 子命令有 add、change、replace、del、show（list）、flush、save、restore 与 showdump，省略子命令时默认执行 show。
- add、change、replace、del 需要 root 或 CAP_NET_ADMIN，show 普通用户即可运行。
- 地址的 valid_lft 与 preferred_lft 默认都是 forever，输出中据此显示为 permanent，内核自动配置的地址则显示为 dynamic。
- add 的常用参数有 dev、local、peer、broadcast（可用 `+` 与 `-` 由前缀推导）、label（最长 15 字符）、scope（global、site、link、host）与 metric，另有 home、mngtmpaddr、nodad、optimistic、noprefixroute、autojoin 等标志。
- show 支持 dev、scope、to、label、master、type、vrf、up、nomaster 以及 permanent、dynamic、tentative、deprecated、dadfailed 等过滤条件；flush 不接受 type 与 master，且不带参数时不会执行。

---

## link

**功能：** 配置网络设备本身，包括启停、MTU、链路地址与主从关系。

**基本语法：**
```bash
ip link set eth0 up
```

**说明：**
- 子命令有 add、delete、set（change 等价）、show（list）、xstats、afstats 与 property，省略子命令时默认执行 show。
- 修改设备属性的操作需要 root 或 CAP_NET_ADMIN。
- add 用于创建虚拟设备，需要用 type 指定类型，例如 veth、bridge、vlan、vxlan、bond、dummy，部分类型还带有各自的附加参数。
- set 可以修改 up 与 down、mtu、address、broadcast、txqueuelen、name、master 与 nomaster、netns、alias 等；一次请求多项修改时，任一失败会立即中止。
- show 支持 dev、group、up、master、type、vrf 与 nomaster 过滤，`-br` 可输出精简表格。

---

## route

**功能：** 管理内核路由表中的路由条目。

**基本语法：**
```bash
ip route add default via 192.168.1.1 dev eth0
```

**说明：**
- 子命令有 add、del、change、append、replace、show、flush、get、save 与 restore，省略子命令时默认执行 show。
- show 默认只显示 main 表，table all 列出全部表，table cache 转储路由缓存。
- proto 未指定时按 boot 处理；内核自动生成的路由显示为 proto kernel，管理员静态添加的通常标记为 static。
- scope 省略时按类型推导：网关型 unicast 为 global，直连 unicast 与 broadcast 为 link，local 为 host；metric 数值越小越优先。
- 写操作需要 root 或 CAP_NET_ADMIN；flush 不带选择条件时只打印帮助页，加 `-s` 会报告删除数量与轮次。

---

## neigh

**功能：** 管理邻居表中协议地址与链路层地址的绑定关系。

**基本语法：**
```bash
ip neigh show dev eth0
```

**说明：**
- 子命令有 add、del、change、replace、show、flush 与 get；IPv4 的邻居表即 ARP 表，IPv6 对应 NDISC 表。
- show 不带条件时列出除 none 与 noarp 之外的全部条目；flush 不带参数时不执行，且默认不清除 permanent 与 noarp 条目。
- nud 状态可取 permanent、noarp、reachable、stale、delay、probe、incomplete、failed 与 none，输出中显示为 REACHABLE、STALE 等大写形式。
- 条目可附带 proxy、router、use、managed、extern_learn 属性，lladdr 也可以写成 null。
- 修改或删除内核创建的 noarp 条目可能导致不可预期的行为；写操作需要 root 或 CAP_NET_ADMIN。

---

## rule

**功能：** 管理策略路由数据库中的规则。

**基本语法：**
```bash
ip rule add from 192.168.1.0/24 table 100
```

**说明：**
- 子命令有 add、del、show（list 与 lst 同义）、flush、save 与 restore。
- 规则按 pref 从小到大依次匹配，数值越小优先级越高，每条规则应使用唯一的 pref。
- 内核启动时建立三条默认规则：优先级 0 查 local 表、32766 查 main 表、32767 查 default 表。
- 选择条件包括 from、to、tos、fwmark、iif、oif、uidrange、ipproto、sport、dport 与 tun_id，动作包括 table（lookup 同义）、goto、nat、realms、suppress_prefixlength 与 suppress_ifgroup。
- 修改不会立即对已有路径生效，脚本结束时应执行 `ip route flush cache`；写操作需要 root 或 CAP_NET_ADMIN。

---

## netns

**功能：** 管理网络命名空间，并在其中执行命令。

**基本语法：**
```bash
ip netns add red
```

**说明：**
- 子命令有 list、add、attach、del、set、identify、pids、exec、monitor 与 list-id，省略子命令时默认执行 list。
- 命名命名空间对应 `/run/netns/` 下的一个可打开文件，持有该文件描述符期间命名空间保持存活。
- exec 会创建挂载命名空间，并把 `/etc/netns/NAME/` 下的配置文件绑定到 `/etc` 的常规位置，供不感知命名空间的程序使用。
- del 只删除名字，若仍有进程在使用该命名空间则会保留，其中的物理设备要等这些进程退出后才回到默认命名空间。
- add、del、set 等改动命名空间的操作需要 root 权限，读取类子命令普通用户即可运行。

---

## monitor

**功能：** 持续监听并打印网络对象的状态变化。

**基本语法：**
```bash
ip monitor link
```

**说明：**
- 对象列表可包含 link、address、route、mroute、prefix、neigh、netconf、rule、stats、nsid 与 nexthop，写 all 表示全部对象。
- 没有 file 参数时打开 RTNETLINK 监听；给出 file 时改为读取 rtmon 保存的二进制消息，而不是实时监听。
- label 会在每条消息前加上 `[NEIGH]`、`[LINK]` 之类的族前缀，all-nsid 还会监听已分配 nsid 的其他命名空间并标注来源。
- dev 只打印指定设备相关的事件。
- `-t` 把时间戳放在事件上一行，`-ts` 使用更短的单行格式。

---

## tunnel

**功能：** 配置 IP 封装隧道设备。

**基本语法：**
```bash
ip tunnel add tun0 mode gre remote 203.0.113.1 local 203.0.113.2
```

**说明：**
- 子命令有 add、change、del、show，以及 ISATAP 专用的 prl 与 6rd。
- 外层地址族由 `-f` 指定，默认 IPv4；IPv4 封装可用 ipip、sit、isatap、vti、gre，IPv6 封装可用 ip6ip6、ipip6、ip6gre、vti6 与 any。
- remote 与 local 分别是隧道对端地址与固定源地址，local 必须是本机另一个接口上的地址。
- ttl 或 hoplimit 取值 1 到 255，0 表示继承内层报文；IPv4 隧道默认 inherit，IPv6 隧道默认 64，pmtudisc 默认开启且与固定 ttl 不兼容。
- GRE 隧道还支持 key、ikey、okey 与 csum、icsum、ocsum；IPv6 隧道支持 encaplimit（默认 4）、flowlabel 与 allow-localremote。

---

## tuntap

**功能：** 创建、删除与查看 TUN、TAP 虚拟网络设备。

**基本语法：**
```bash
ip tuntap add dev tun0 mode tun
```

**说明：**
- 子命令有 add、del、show（list 与 lst 同义）与 help，省略子命令时默认执行 show，且只列出 kind 为 tun 的设备。
- add 必须给出 `mode tun` 或 `mode tap`，设备名可以用 dev 或 name 指定，两者等价。
- add 通过 `/dev/net/tun` 创建设备并立即设为持久设备，进程退出后设备仍然保留；del 清除持久标志，需要 root 或 CAP_NET_ADMIN。
- user 与 group 可写名称或数字 ID，分别决定设备的所有者与所属组。
- 默认带 no_pi，只有给出 pi 才会在报文前附加 4 字节协议信息；one_queue、vnet_hdr、multi_queue 分别对应单队列、virtio 头部与多队列模式，show 配合 `-d` 还会列出打开该设备的进程。
