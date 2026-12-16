---
name: internet-access
description: 本机联网指南与代理白名单。当需要访问互联网（pip/conda/npm 安装、下载模型或数据集、curl 测试代理、克隆 GitHub 仓库等）时使用，提供可用代理与已放行域名清单。
---

# 互联网访问指南

本机无直连外网，需通过代理访问。请逐个用 `curl -x <代理> -m 5 https://pypi.org` 测试以下代理，选用可连通者：

- `http://127.0.0.1:13128`
- `http://172.19.92.23:13128`
- `http://172.19.92.25:13128`

代理采用**域名白名单**，按精确域名匹配（不做后缀通配）。已确认可访问：

- **镜像**：清华 `mirrors.tuna.tsinghua.edu.cn`、中科大 `mirrors.ustc.edu.cn`、上交 `mirror.sjtu.edu.cn`、阿里 `mirrors.aliyun.com`（均可用于 pypi/anaconda）
- **GitHub**：`github.com`、`api.github.com`、`codeload.github.com`、`docs.github.com`、`githubstatus.com`、`*.githubusercontent.com`
- **模型与数据集**：HuggingFace 镜像 `hf-mirror.com`（`HF_ENDPOINT=https://hf-mirror.com`）、魔搭 `www.modelscope.cn`（须带 www）
- **PyTorch**：`download.pytorch.org`、`download-r2.pytorch.org`
- **PyPI**：`pypi.org`、`files.pythonhosted.org`
- **npm**：`registry.npmjs.org`

**不支持联网搜索**（Google、Bing、arxiv 等均未放行），如需外部资料请直接向用户索取。若请求返回 `000`，说明域名不在白名单，请勿重复重试，改用其他可达来源或向用户求助。
