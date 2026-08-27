<p align="center">
  <a href="https://github.com/Harmless-Turtle/LingHuiBot">
    <img src="https://q.qlogo.cn/headimg_dl?dst_uin=3806419216&spec=640&img_type=jpg" width="200" height="200" alt="LingHuiBot">
  </a>
</p>

<h1 align="center">常见问题与排错 (FAQ)</h1>

<p>欢迎使用凌辉 Bot 常见问题排查页面。在提交 Issue 或联系开发者之前，请先查阅本页，你的问题可能已经在这里得到解答。</p>
返回主页：[[Home]]
<hr>

<h2>问题分类导航</h2>
<ul>
  <li><a href="#section-startup">启动与环境问题</a></li>
  <li><a href="#section-connection">连接与协议端问题</a></li>
  <li><a href="#section-function">功能运行异常</a></li>
  <!-- 如需新增分类，在此添加对应的锚点链接 -->
</ul>

<hr>

<!-- ==================== 分类模板开始 ==================== -->

<h2 id="section-startup">启动与环境问题</h2>

<!-- 单个问题模板 (开始) -->
<h3>启动时报错 ModuleNotFoundError</h3>
<p><strong>出现原因：</strong><code>uv sync</code>运行过程中可能出现问题，可能是某个依赖库未被正确安装。</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>进入项目的虚拟环境。</li>
  <li>执行命令：
    <pre><code>uv sync</code></pre>
  </li>
  <li>重新运行：</li>
    <pre><code>nb run --reload</code></pre>
  <li>验证是否正确安装，如果还是没有正确安装，请使用命令将缺失的库加入uv管理：</li>
    <pre><code>uv add pip install <缺失的ModuleName></code></pre>
</ol>
<hr>

<h3>启动时报错 数据库未迁移到最新版</h3>
<p><strong>出现原因：</strong>linghui.db数据库未迁移到最新版本</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>进入项目的虚拟环境。</li>
  <li>执行命令，这将为凌辉的数据库创建一个新的版本号：
    <pre><code>nb orm revision</code></pre>
  </li>
  <li>执行命令，这将为凌辉的数据库执行迁移动作：</li>
    <pre><code>nb orm upgrade</code></pre>
  <li>执行命令，这将启动凌辉Bot：
    <pre><code>nb run --reload</code></pre>
  </li>
  <li>如果还是报错，请使用例如Navicat for SQLite等SQLite工具删除表alembic_version，并重复上述操作。
  </li>
</ol>
<hr>

<h3>启动时出现问题（仅在Linux成功复现） Playwright一直在尝试下载浏览器插件，但是一直出现sudo:需要密码</h3>
<p><strong>出现原因：</strong>Playwright未能正确找到系统的浏览器。</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>此问题在[[部署指南#常见排错-faq]]Wiki中已解答。</li>
</ol>
<hr>

<h2 id="section-connection">连接与协议端问题</h2>


<h3>终端只停留在uvicron正确启动，而没有Bot connected</h3>
<p><strong>出现原因：</strong> 协议端（如 NapCat）与 NoneBot2 的 WebSocket 连接未正确通信</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>检查 <code>.env</code>文件中的 <code>PORT</code> 是否与协议端配置的反向 WS 端口一致。</li>
  <li>确保协议端的 WS 客户端地址填写为 <code>ws://localhost:port/onebot/v11/ws</code>。</li>
</ol>

<h3>终端只停留在uvicron正确启动，Bot进程打印404</h3>
<p><strong>出现原因：</strong>在浏览器中访问了localhost:port/onebot/v11/ws</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>你为什么要这么做？</li>
</ol>

<h3>终端只停留在uvicron正确启动，Bot进程打印403 Forbidden</h3>
<p><strong>出现原因：</strong>错误地将协议端的 WS 客户端配置为ws:localhost:port/onebot</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>修改WS客户端为正确的地址：ws:localhost:port/onebot/v11/ws</li>
</ol>

<h3>凌辉Bot在运行中途，无人工操作，出现WebSocket for Bot <Bot的QQ号> closed by peer</h3>
<p><strong>出现原因：</strong>QQ从协议端下线</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>登录协议端并重新登录你的Bot，可能被某讯封号。</li>
</ol>

<hr>


<h2 id="section-function">功能运行异常</h2>

<!-- 复制上面的单个问题模板到这里填写 -->
<h3>表情包制作功能无响应或报错</h3>
<p><strong>出现原因：</strong> 未正确安装或启动 <code>meme-generator-rs</code> 本地服务。</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>请参考<a href="https://github.com/Harmless-Turtle/LingHuiBot/releases/tag/LingHuiBot" target="_blank">Releases</a>页面，确保已下载并运行了 meme-generator-rs。</li>
  <li>检查其默认 API 端口是否被占用。</li>
</ol>
<hr>

<h3>插件 <code>nonebot_plugin_bilichat</code>提示获取token失败</h3>
<p><strong>出现原因：</strong><code>uvicorn</code>进程未正确启动或正确启动但没有从浏览器更新token</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>确保<code>uvicorn</code>进程存活</li>
  <li>打开<strong><code>登陆过bilibili且安装了cookiecloud</code></strong>的浏览器</li>
  <li>确保cookiecloud上传到服务器地址指定为localhost:port，其中port为你设定的端口，若没有个性化设置，则端口号默认为23333</li>
  <li>单击<code>cookiecloud插件</code>的<code>手动同步</code>或者<code>测试</code>，此时插件可能会提示<code>测试失败，请检查填写的信息是否正确</code>，请无视它。并打开<code>uvicorn</code>确认是否打印了一条<code>200 OK</code>的日志。</li>
  <li>打开路径<code>.\LingHuiBot\src\plugins\cookiecloud</code>，确保其中存在文件夹<code>data</code>，并且其中存在一个json文件，这个json文件的名称应是你在<code>cookicloud插件配置的token</code>。里面的内容是你的<code>浏览器cookie</code>。</li>
</ol>
<blockquote>警告！这个文件包含了你<strong>浏览器内所有的cookie</strong>。为了确保你的账号与数据安全，请<strong>确保你不会把这个文件上传到任何地方。</strong>
</blockquote>
<p>快速返回：[[CookieCloud-配置#4-重启凌辉bot并验证]]</p>
<hr>

<h3>表情包制作功能在运行时直接推出了NoneBot进程，即无报错退出</h3>
<p>注意：此问题仅在Windows操作系统下成功复现。如果在Linux下复现，请从网上查阅有关资料。</p>
<p><strong>出现原因：</strong>VC++版本落伍于<code>meme-generator-rs</code>所需要的DLL版本</p>
<p><strong>解决方案：</strong></p>
<ol>
  <li>更新您的VC++版本至VC++ 16.0，如果已安装，请重新下载一次安装包，并选择<code>修复</code>功能以重新下载所需DLL</li>
</ol>
<p>下载链接：<a href="https://download.visualstudio.microsoft.com/download/pr/ebdab8e5-1d7b-4d9f-a11b-cbb1720c3b12/843068991DAAA1F73AD9F6239BCE4D0F6A07A51F18C37EA2A867E9BECA71295C/VC_redist.x64.exe" target="_blank">VC++ 16.0</a>
<br>
或者从<a href="https://github.com/Harmless-Turtle/LingHuiBot/releases/tag/LingHuiBot" target="_blank">Releases</a>下载。
<strong>
<br>注意：Releases中只提供x64架构系统的安装包，如需要其他系统架构的安装包，请使用链接进入Microsoft官方网站下载</strong>
</p>

<h2>仍未解决？</h2>
<p>如果你在本页未能找到你的问题，或者按照方案尝试后仍未解决，请前往 <a href="https://github.com/Harmless-Turtle/LingHuiBot/issues">GitHub Issues</a> 提交你的问题。</p>
<blockquote>
  <p><strong>提交 Issue 建议：</strong>请务必附上完整的报错日志截图、你的操作系统信息以及你已尝试过的排错步骤，这将极大加快问题解决的速度。</p>
</blockquote>