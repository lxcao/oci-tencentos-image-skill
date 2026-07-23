# oci-tencentos-image Skill

精简版 Skill：将 TencentOS Server ISO 转换为 OCI 兼容 qcow2 镜像的核心流程 + 常见故障排查。

## 包含内容

- `SKILL.md`：Skill 定义与完整命令模板
- 触发词覆盖：TencentOS OCI、ISO 转 qcow2、串口失败、iptables 幽灵规则、growpart 等

## 使用方法

1. 将整个 `oci-tencentos-image-skill` 目录复制到你的 skills 目录（例如 `~/.grok/skills/` 或项目 skills 目录）
2. 重启或重新加载 Agent
3. 之后提到相关关键词时，Agent 会自动调用此 Skill

## 完整文档

详细步骤与背景说明请参考：

`TencentOS_to_OCI_qcow2_Guide.docx`（与本 Skill 同目录的上一级 artifacts 中）

## 版本

- 2026-07-22：初始版本，覆盖 BIOS 安装、云镜像标准化、iptables/DNS/SSH/growpart 排查
