# vision_plugin

本仓库已纳入开源项目 [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)（主题/关键词 → 自动生成短视频）。

代码在目录：`MoneyPrinterTurbo/`  
上游版本见：`MoneyPrinterTurbo/UPSTREAM.txt`  
**完整交接文档（换仓库带走这一份）：** `MoneyPrinterTurbo-部署与Pexels申请.md`

---

## 1. 先申请 Pexels API Key（国外网站，免费）

**Pexels 是国外网站**（德国创立，现属 Canva），不是国内备案站点。

| 项目 | 说明 |
|------|------|
| 官网 | https://www.pexels.com |
| API 申请页 | https://www.pexels.com/api/ |
| 接口域名 | `https://api.pexels.com` |
| 费用 | 免费；默认有次数限制（约每小时 200 次） |
| 国内访问 | 多数时候能开，但走 Cloudflare，偶发验证码、偏慢；Google 登录在大陆常失败，**请用邮箱注册** |

### 申请步骤

1. 打开 https://www.pexels.com ，右上角 **Join / 注册**。
2. **用邮箱注册**（不要用 Google / Facebook，国内容易卡住）。
3. 去邮箱点验证链接。
4. 登录后打开 https://www.pexels.com/api/ 。
5. 点 **Your API Key** / **Get Started** / **Generate API Key**。
6. 填写：
   - Project name：例如 `MoneyPrinterTurbo`
   - Category：选 Personal / Education 即可
   - 用途说明：**至少约 50 个英文字符**，可参考：

```text
I use this API in a local open-source tool MoneyPrinterTurbo
to search free stock videos from Pexels and assemble short
educational clips on my own computer. Videos are not resold.
```

7. 勾选条款，生成后立刻显示 Key。**每个账号通常只有一把 Key**，复制保存，不要发到公开仓库。

### 填到本项目哪里

先复制一份配置（不要把带 Key 的 `config.toml` 提交 Git）：

```bash
cd MoneyPrinterTurbo
cp config.example.toml config.toml
```

打开 `config.toml`，找到：

```toml
video_source = "pexels"
pexels_api_keys = []
```

改成（注意英文双引号）：

```toml
video_source = "pexels"
pexels_api_keys = ["这里粘贴你的Pexels_API_Key"]
```

也可以启动 WebUI 后，在「基础设置」里填写，效果相同。

打不开官网时：换网络/节点，或改用 Pixabay（同样是国外免费素材库，https://pixabay.com/api/docs/），或把 `video_source` 设为 `"local"` 用本地视频。

---

## 2. 本地部署（Key 申请好后再做）

环境：Python 3.11+，Windows / macOS / Linux。GPU 非必须。

国内安装 Python 依赖时，可用阿里云镜像：

```bash
cd MoneyPrinterTurbo
python3.11 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt -i https://mirrors.aliyun.com/pypi/simple/
```

或官方推荐的 `uv`：

```bash
cd MoneyPrinterTurbo
uv python install 3.11
uv sync --frozen
```

启动 WebUI：

```bash
# macOS / Linux
sh webui.sh

# Windows
webui.bat
```

浏览器打开提示的地址（一般为 http://127.0.0.1:8501 ）。

还需要配置一个 **大模型 API Key**（写文案用，如 DeepSeek / 通义 / 智谱）。配音默认 **Edge TTS，免费、不用 Key**。

完整说明见 `MoneyPrinterTurbo/README.md`。
