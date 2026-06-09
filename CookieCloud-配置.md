<p align="center">
  <a href="https://github.com/Harmless-Turtle/LingHuiBot"><img src="https://q.qlogo.cn/headimg_dl?dst_uin=3806419216&spec=640&img_type=jpg" width="200" height="200" alt="LingHuiBot"></a>
</p>

<h1 align="center">凌辉Bot CookieCloud 配置指南</h1>

返回主页：[[Home]]

<p>凌辉Bot 使用的 <code>nonebot_plugin_bilichat</code> 插件支持通过 CookieCloud 方式获取用户 Cookie 以登录哔哩哔哩。这可以有效降低因登录状态异常导致的订阅获取失败问题（<strong>解决例如 ERROR 412 或 ERROR 429 问题</strong>）。</p>

<blockquote>
  <p><strong>⚠️ 警告：实验性功能！</strong><br>
  应用此功能时，请注意可能的环境损坏风险。此功能会在本地运行一个 Uvicorn 服务器，相关代码位于 <code>src/plugins/cookiecloud</code> 目录。<br>
  <strong>本教程默认您已经成功将凌辉Bot运行于您的服务器中。</strong></p>
</blockquote>

<hr>

<h2>前置要求</h2>
<p>您需要在一个已经登录过哔哩哔哩的浏览器中安装 CookieCloud 插件，并在插件中设置好您的<strong>密码</strong>和<strong>UUID</strong>。</p>
<ul>
  <li>Chrome 商店：<a href="https://chromewebstore.google.com/detail/cookiecloud/ffjiejobkoibkjlhjnlgmcnnigeelbdl">CookieCloud for Chrome</a></li>
  <li>Edge 商店：<a href="https://microsoftedge.microsoft.com/addons/detail/cookiecloud/bffenpfpjikaeocaihdonmgnjjdpjkeo">CookieCloud for Edge</a></li>
  <li>Firefox 商店：<a href="https://addons.mozilla.org/zh-CN/firefox/addon/cookiecloud2/">CookieCloud for Firefox</a></li>
</ul>

<hr>

<h2>配置步骤</h2>

<h3>1. 修改 BiliBili 插件配置</h3>
<p>打开项目中的 <code>config/nonebot_plugin_config/config.yaml</code> 文件，找到 <code>local_api_config</code> 配置项，在其下方添加如下内容：</p>

<pre><code>cookie_clouds:
  - password: 你的CookieCloud密码
    url: http://127.0.0.1:23333
    uuid: 你的CookieCloud的UUID
</code></pre>

<blockquote>
  <p><strong>⚠️ 缩进警告：</strong>由于 YAML 语法对缩进极为敏感，请务必保证 <code>password</code>、<code>url</code>、<code>uuid</code> 前面的缩进空格数与示例完全一致。</p>
</blockquote>

<h3>2. 启动 CookieCloud 本地服务</h3>
<p>在终端中定位到 <code>src/plugins/cookiecloud</code> 目录下，根据您的操作系统执行对应命令启动 Uvicorn 服务器：</p>

<p><strong>Linux 系统（推荐后台运行）：</strong></p>
<pre><code>nohup .venv/bin/uvicorn main:app --host 127.0.0.1 --port 23333 > cc.log 2>&1 &</code></pre>
<p><em>提示：若您的虚拟环境路径不同，请将 <code>.venv/bin/uvicorn</code> 替换为您实际的路径。</em></p>

<p><strong>Windows 系统（前台运行）：</strong></p>
<pre><code>.venv\Scripts\uvicorn.exe main:app --host 127.0.0.1 --port 23333</code></pre>
<p><em>提示：Windows 下请使用反斜杠 <code>\</code>，且运行期间请勿关闭此终端窗口。</em></p>

<h3>3. 浏览器同步测试</h3>
<p>在浏览器的 CookieCloud 插件中，单击 <strong>测试</strong> 或 <strong>手动同步</strong> 按钮。然后观察刚刚运行 Uvicorn 的终端，如果出现如下信息，说明本地服务接收成功：</p>
<pre><code>INFO:     127.0.0.1:42378 - "GET /get/你的UUID HTTP/1.1" 200 OK</code></pre>

<h3>4. 重启凌辉Bot并验证</h3>
<p>重启凌辉Bot实例，观察终端输出。如果出现以下日志，表示 CookieCloud 已成功与 bilichat 插件绑定：</p>
<pre><code>[INFO] nonebot_plugin_bilichat | 本地 API 已启用, 地址: http://127.0.0.1:port/bilichat_local_request_api/bilichatapi 配置: </code></pre>

<p>随后终端会输出一长串 JSON 配置信息，请重点检查末尾的 <code>cookie_clouds</code> 字段是否包含您刚才填写的账密信息：</p>
<pre><code>{
  ... (省略其他配置) ...
  "cookie_clouds": [{
    "url": "http://127.0.0.1:23333",
    "uuid": "你的UUID",
    "password": "你的Password"
  }]
}</code></pre>

<hr>
<p>如果以上信息核对无误，即意味着您已经成功配置了 CookieCloud！现在凌辉Bot的bilichat插件已经可以使用 CookieCloud 稳定获取用户 Cookie 了。</p>
<p>如遇更详细的问题或疑难解答，请联系开发者解决。</p>
<p>或者可以前往[[常见问题与排错-(FAQ)#插件-nonebot_plugin_bilichat提示获取token失败]]尝试获取你的问题。

<h2>为什么要配置CookieCloud，配置它有什么好处？</h2>
<h3> 1. 了解 <code>CookieCloud</code> 与 <code>nonebot_plugin_bilichat 插件</code></h3>
<p>凌辉 Bot 的<code>Bilibili订阅</code>依赖于<code>nonebot_plugin_bilichat</code>插件，其支持的<code>通过 CookieCloud 获取Cookie</code>功能，本质上是让凌辉 Bot <strong>获取到真实用户的 Cookie</strong>。</p>
<h3> 2. 插件允许扫码登录，为什么我仍要花时间去部署CookieCloud？</h3>
<p>扫码登录产生的 Cookie 缺乏完整的浏览器环境特征，极易被服务器判定为异常请求，导致短时间内触发 HTTP 412 (Precondition Failed) 或 429 (Too Many Requests) 错误。而 CookieCloud 的作用是直接将您浏览器中真实、活跃的 Cookie 同步给 Bot。由于这些 Cookie 伴随着真实的浏览行为和完整的环境上下文，其存活时间和请求合法性远高于扫码获取的 Cookie。这个表格详细展示了两者之间的区别以及Cookie存活时间对比：</p>
<table>
  <thead>
    <tr>
      <th>对比维度</th>
      <th>使用扫码登录获取的Cookie</th>
      <th>使用CookieCloud获取的Cookie</th>
  </thead>
  <tbody>
    <tr>
      <td>Cookie存活时间</td>
      <td>极短（约 1~1.5 小时后即易触发 HTTP 412 失效）</td>
      <td>极长（可达 30 天以上，且期间请求均保持 HTTP 200 正常状态）</td>
    </tr>
    <tr>
      <td>部署时间</td>
      <td>每次失效均需在群内发送指令并扫码，单次约 30 秒</td>
      <td>仅首次配置需约 5 分钟，后续由浏览器插件自动同步，耗时近乎 0 秒</td>
    </tr>
  </tbody>
</table>
<blockquote>以上参数均在海龟的电脑上进行测试，具体过期时长可能由于具体的计算机系统或bilibili账户权重不同而导致Cookie有效期不一致。</blockquote>
<h3> 3.总结</h3>
<p>综合来看，配置 CookieCloud 是对保障凌辉 Bot <code>Bilibili 订阅功能</code>稳定、长效运行的必要操作，它保障了该功能可以稳定、长效地运行于系统中。</p>