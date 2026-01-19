# macOS IPv6 连接问题诊断与解决方案

## 问题分析

根据系统诊断结果,您的macOS系统存在以下IPv6连接问题:

### 1. **症状**
```bash
ping6: UDP connect: No route to host
```

### 2. **根本原因**
通过诊断发现:
- ✅ **IPv6地址已正确分配**: 系统获得了公网IPv6地址 `2401:e8c0:fe20:1000:*`
- ✅ **IPv6网关可达**: 网关 `fe80::9aa9:2dff:fe17:c001%en0` 可以ping通
- ✅ **DNS解析正常**: 可以正确解析IPv6地址 `240e:305:67ad:7400::5c2`
- ❌ **默认路由未生效**: `route -n get -inet6 default` 返回 "not in table"

### 3. **问题本质**
路由表中存在多个默认路由,且可能utun接口的路由优先级高于en0:
```bash
default    fe80::9aa9:2dff:fe17:c001%en0    UGcIg    en0       
default    fe80::%utun0                      UGcIg    utun0     
default    fe80::%utun1                      UGcIg    utun1
```

utun接口(VPN/虚拟隧道)的默认路由可能阻止了正常的IPv6流量。

## 解决方案

### ✅ 方案1: 一键修复脚本(推荐)

**已验证有效!** 使用优化后的修复脚本:

```bash
sudo ./fix-ipv6-route-final.sh
```

脚本会自动执行:
1. 删除所有utun接口的IPv6默认路由(utun0~utun9)
2. 保留en0接口的正确默认路由
3. 清理邻居发现缓存
4. 测试连通性验证

### 方案2: 手动修复(已验证有效)

**核心命令** - 删除utun接口的路由(关键步骤):

```bash
# 删除utun接口的IPv6默认路由
sudo route -n delete -inet6 default -ifscope utun0
sudo route -n delete -inet6 default -ifscope utun1
sudo route -n delete -inet6 default -ifscope utun2
sudo route -n delete -inet6 default -ifscope utun3
```

**验证修复结果**:
```bash
# 确认只有en0的默认路由
netstat -rn -f inet6 | grep default

# 应该只显示:
# default    fe80::9aa9:2dff:fe17:c001%en0    UGcIg    en0

# 测试连通性
ping6 win-v6.hamr.top
```

### 修复结果(已验证)

修复后测试结果:
- ✅ **win-v6.hamr.top**: 成功 (0% packet loss)
- ✅ **www.baidu.com**: 成功 (0% packet loss)
- ⚠️ **google.com**: 可能被GFW拦截(国内网络正常现象)

### 方案3: 重启IPv6服务

如果上述方法无效:

```bash
# 关闭IPv6
sudo networksetup -setv6off "Wi-Fi"

# 等待2秒
sleep 2

# 启用IPv6自动配置
sudo networksetup -setv6automatic "Wi-Fi"

# 等待获取配置
sleep 5

# 测试
ping6 win-v6.hamr.top
```

## 验证修复结果

修复后执行以下命令验证:

```bash
# 检查默认路由
route -n get -inet6 default

# 查看路由表
netstat -rn -f inet6

# 测试连通性
ping6 -c 4 win-v6.hamr.top
ping6 -c 4 google.com
ping6 -c 4 2001:4860:4860::8888  # Google IPv6 DNS

# 追踪路由
traceroute6 win-v6.hamr.top
```

## 常见问题排查

### Q1: 修复后仍无法连接
**可能原因**:
- VPN软件干扰(如Clash、Surge、Shadowrocket)
- 防火墙阻止ICMPv6
- 路由器未正确配置IPv6

**解决方法**:
1. 临时关闭VPN软件
2. 检查系统防火墙设置
3. 重启路由器

### Q2: utun路由反复出现
**原因**: VPN或虚拟网络软件自动创建

**解决方法**:
1. 识别创建utun接口的应用
2. 在该应用中禁用IPv6路由
3. 或设置路由优先级

### Q3: IPv6地址消失
**原因**: DHCP租约过期或路由器RA停止

**解决方法**:
```bash
# 重新请求IPv6地址
sudo ipconfig set en0 AUTOMATIC-V6
```

## 预防措施

1. **固定路由优先级**: 如果经常使用VPN,建议配置路由策略
2. **定期检查**: 定期运行 `netstat -rn -f inet6` 检查路由表
3. **自动化脚本**: 将修复脚本加入登录启动项(如遇到问题)

## 技术说明

- **en0**: macOS Wi-Fi网络接口
- **utun**: VPN/隧道虚拟接口
- **fe80::**: 链路本地地址(Link-Local Address)
- **2401:**: 公网IPv6地址(中国电信段)
- **UGcIg**: 路由标志(Up, Gateway, cloning, ifscope, gateway)

## 附加工具

查看IPv6连接详情:
```bash
# 查看网络服务
networksetup -listallnetworkservices

# 查看Wi-Fi IPv6配置
networksetup -getinfo "Wi-Fi"

# 查看邻居发现表
ndp -n -a

# 查看网络接口详情
ifconfig en0
```

---

**注意**: 执行脚本需要管理员权限(sudo),请确保您有权限执行系统级网络配置。
