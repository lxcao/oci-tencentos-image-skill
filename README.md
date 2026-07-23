# oci-tencentos-image

将 **TencentOS Server ISO** 转换为 **Oracle Cloud Infrastructure (OCI)** 兼容的 qcow2 自定义镜像的 Skill。

适用于在 **Apple Silicon Mac** 上使用 QEMU 进行 BIOS + MBR 安装，并完成云镜像标准化配置与常见问题排查。

---

## 功能概述

- 提供标准的 QEMU BIOS 模式安装命令
- 一键云镜像准备脚本（串口、SSH、DHCP、cloud-init、清理）
- 覆盖导入 OCI 后的常见故障排查：
  - Console Connection 无登录提示
  - 只有 loopback / 无 eth0
  - eth0 起来但拿不到 IPv4
  - iptables 幽灵规则（firewalld 未运行但仍阻挡流量）
  - DNS 解析失败
  - sshd 启动失败（exit code 255）
  - growpart 返回 NOCHANGE
- 明确的触发词，方便 Agent 自动调用

---

## 目录结构

```text
oci-tencentos-image-skill/
├── SKILL.md      # Skill 主体（核心命令 + 排查模板）
└── README.md     # 本说明文件
```

---

## 安装方法

1. 将整个目录复制到你的 Skills 目录，例如：

```bash
# 示例路径（根据你的实际环境调整）
cp -r oci-tencentos-image-skill ~/.grok/skills/
# 或者项目级 skills 目录
cp -r oci-tencentos-image-skill /path/to/your/project/skills/
```

2. 重新加载 / 重启 Agent。

3. 之后在对话中提到相关关键词时，Agent 会优先使用本 Skill。

---

## 触发词示例

- TencentOS OCI
- TencentOS qcow2
- ISO 转 qcow2
- OCI 自定义镜像 / BYOI
- 串口登录失败
- iptables 幽灵规则
- growpart NOCHANGE
- sshd exit 255
- OCI console no login

---

## 使用建议

1. **完整详细文档**请配合使用：
   - `TencentOS_to_OCI_qcow2_Guide.docx`（包含完整背景、分区建议、LVM 对比等）

2. 本 Skill 侧重**可执行命令模板**和**快速排查**，适合在实际操作时直接复制命令。

3. 推荐在独立的 Grok Project 中使用本 Skill，方便保留对话历史和生成的文件。

---

## 版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| v0.1.0 | 2026-07-22 | 初始版本。覆盖 BIOS 安装、云镜像标准化、主要故障排查（iptables / DNS / SSH / growpart） |

---

## 注意事项

- 本 Skill 主要在用户本地 Mac（Apple Silicon）执行 QEMU 操作，Agent 无法在云端直接完成整个镜像制作流程。
- 生产环境建议关闭密码登录，改用 SSH 密钥。
- 扩展根分区（sda1）时需谨慎，删除后续分区会导致数据丢失。

---

## License

MIT
