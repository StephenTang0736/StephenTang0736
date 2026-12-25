# AGENTS.md

## 仓库用途

本仓库是 `StephenTang0736` 的 GitHub 个人主页仓库，默认分支为 `main`。GitHub 会将根目录的 `README.md` 展示在 <https://github.com/StephenTang0736>。

仓库内容完全公开。主要交付物是个人主页，不是应用代码或通用文档站。

## 文件职责

- `README.md`：个人介绍、技术工具箱、精选项目、开发动态和联系方式。
- `AGENTS.md`：本仓库的维护与校验约定。

保持仓库轻量。除非用户明确要求，不引入构建系统、依赖目录、测试脚手架或生成文件。

## README 维护规范

### 内容真实性

- 以中文为主要说明语言，项目名、技术名和统计图标题可保留英文。
- 项目功能、技术栈、版本和阶段必须来自对应仓库的实际文档或可验证数据。
- 不编造开发百分比、star 数、提交数、部署状态或已完成能力。
- 当前展示的 6 个项目均为私有仓库。可以介绍其公开可分享的用途和技术栈，但不要添加对其他访客无效的仓库链接。
- 不写入源码、密钥、令牌、账号、私人配置、内部地址或其他敏感信息。
- 项目状态发生变化时，同步更新相关描述和徽章，避免保留过期版本。

### GitHub 渲染兼容性

- 使用 GitHub 支持的 Markdown 与内联 HTML，例如 `<div>`、`<table>`、`<picture>`、`<source>` 和 `<img>`。
- 不依赖 `<script>`、`<style>`、内联 JavaScript 或外部 CSS；GitHub 会清理这些内容。
- HTML 属性中的查询参数使用 `&amp;` 分隔。
- 每个图片都提供有意义的 `alt`；需要自适应主题时，同时提供 dark 和 light 两种 `source`。
- 动态内容通过 HTTPS SVG/图片服务实现。优先选择无需私有令牌即可公开访问的服务。
- 保留现有的主要结构：头图、关于我、技术工具箱、精选项目、开发进度、工作方式和页脚。
- 修改布局时兼顾桌面与移动端，避免固定宽度过大或复杂嵌套表格。

### 动态统计图

- GitHub 用户名保持为 `StephenTang0736`。
- 开发进度图应来自可自动更新的数据，不用静态截图冒充实时统计。
- 第三方统计服务通常只能读取公开活动；相关说明必须与其实际数据范围一致。
- 更换图源时同时更新 dark、light 和默认回退地址，不能只改其中一个。
- HTTP 200 也可能返回错误 SVG，因此校验时还要检查 `Something went wrong`、`Could not fetch`、`Invalid icon` 和 `Payment required` 等错误文本。

## 修改后的校验

所有修改至少执行：

```bash
git diff --check
```

每次修改 `README.md` 后，还要检查全部唯一动态图片地址。以下脚本只使用 Python 标准库：

```bash
python3 - <<'PY'
from concurrent.futures import ThreadPoolExecutor
from html.parser import HTMLParser
from pathlib import Path
from urllib.request import Request, urlopen

class Images(HTMLParser):
    def __init__(self):
        super().__init__()
        self.urls = []

    def handle_starttag(self, tag, attrs):
        attrs = dict(attrs)
        if tag == "img" and attrs.get("src", "").startswith("https://"):
            self.urls.append(attrs["src"])
        if tag == "source" and attrs.get("srcset", "").startswith("https://"):
            self.urls.append(attrs["srcset"])

parser = Images()
parser.feed(Path("README.md").read_text())
urls = list(dict.fromkeys(parser.urls))

def check(url):
    try:
        request = Request(url, headers={"User-Agent": "Mozilla/5.0"})
        with urlopen(request, timeout=45) as response:
            sample = response.read(8192).lower()
            errors = (
                b"something went wrong",
                b"could not fetch",
                b"invalid icon",
                b"payment required",
            )
            failed = response.status != 200 or any(item in sample for item in errors)
            return failed, response.status, url
    except Exception as exc:
        return True, str(exc), url

results = list(ThreadPoolExecutor(max_workers=6).map(check, urls))
for failed, status, url in results:
    print(f"{'FAIL' if failed else 'OK'} {status} {url}")

failures = sum(failed for failed, _, _ in results)
print(f"Checked {len(urls)} unique images; failures: {failures}")
raise SystemExit(bool(failures))
PY
```

校验失败时先修复对应内容，再提交。不要把失败的服务地址保留为主页中的可见图片。

## 提交与推送

- 只暂存与本次任务相关的文件，提交前检查 `git diff --cached --check` 和 `git status --short`。
- 提交信息采用 Conventional Commits；个人主页文档维护通常使用 `docs:`。
- 推送目标为 `origin main`。不要强制推送，不要改写已发布历史。
- 推送后确认远端提交、默认分支和公开可见性，并核对远端 `README.md` 与本地一致。
- 最终检查 `git status --short --branch`，确保没有遗漏的未提交修改。

远端内容可通过以下命令读取：

```bash
gh api repos/StephenTang0736/StephenTang0736/readme \
  -H "Accept: application/vnd.github.raw+json"
```
