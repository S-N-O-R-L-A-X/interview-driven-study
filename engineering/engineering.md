# 前端实战

- [前端实战](#前端实战)
  - [对前端工程化的理解](#对前端工程化的理解)
    - [模块化](#模块化)
    - [组件化](#组件化)
    - [规范化](#规范化)
    - [自动化](#自动化)
  - [webpack 的基本概念](#webpack-的基本概念)
    - [构建流程](#构建流程)
      - [四个核心概念](#四个核心概念)
    - [webpack 常用插件](#webpack-常用插件)
  - [vite vs webpack](#vite-vs-webpack)
  - [vite 热更新原理](#vite-热更新原理)
    - [模块依赖图 ModuleGraph](#模块依赖图-modulegraph)
    - [工作流程](#工作流程)
  - [iframe跨域通信](#iframe跨域通信)
  - [前端分片上传](#前端分片上传)
    - [功能](#功能)
    - [流程](#流程)
  - [强缓存与协商缓存](#强缓存与协商缓存)
    - [强缓存](#强缓存)
      - [`Cache-Control`](#cache-control)
      - [`Expires`](#expires)
    - [协商缓存](#协商缓存)
    - [应用场景](#应用场景)
  - [web 性能指标](#web-性能指标)
  - [性能优化方案](#性能优化方案)
    - [做 SSE 渲染性能优化](#做-sse-渲染性能优化)
    - [优化LCP](#优化lcp)
      - [优化方式](#优化方式)
    - [优化 INP](#优化-inp)
      - [优化方式](#优化方式-1)
  - [SSR vs CSR](#ssr-vs-csr)
  - [登录过程中的token](#登录过程中的token)
    - [流程](#流程-1)
    - [机制](#机制)
  - [设计模式](#设计模式)
    - [单例模式 Singleton](#单例模式-singleton)
      - [应用场景](#应用场景-1)
      - [实现](#实现)
    - [策略模式 Strategy](#策略模式-strategy)
      - [应用场景](#应用场景-2)
      - [实现](#实现-1)
    - [观察者模式 Observer](#观察者模式-observer)
      - [应用场景](#应用场景-3)
      - [实现](#实现-2)
      - [与发布-订阅模式的区别](#与发布-订阅模式的区别)
    - [发布-订阅模式](#发布-订阅模式)
      - [应用场景](#应用场景-4)
      - [实现](#实现-3)

## 对前端工程化的理解

前端工程化是为了提高开发过程中的开发效率，减少不必要的重复工作时间，具体可以从四方面去讨论，模块化，组件化，规范化和自动化。

### 模块化
将大的文件拆分成互相依赖的小文件，再进行统一的拼装和加载。
- js 的模块化：利用 webpack+babel 的模式将所有模块系统进行打包，同步加载，也可以搭乘多个 chunk 异步加载。
- css 模块化：之前的 sass less 等预处理器虽然实现了 css 的拆分，但是并没有解决模块化很重要的一个问题，即选择器的全局污染问题。有三种解决办法，第一种是利用 webcomponents 的技术实现，这个技术虽然解决了全局污染问题，但是由于兼容性问题，目前用的不多，第二种是 css in js 将 css 的技术全部摒，利用 js 或者 json 格式去加载 css，这种方式简单粗暴，并且不容易处理伪类选择器的问题，被大众所认可的是第三种解决方案，即 css modules ，所有的 css 文件由 js 来管理，这种技术最大程度利用了 css 的生态和模块化的原则，其中 vue 中的 scoped 就是这种技术的提现。利用浏览器的 script 标签，type 类型选 modules 类型即可。
- 资源的模块化：webpack 的成功不仅仅是因为将 js 系统进行模块化处理，而是它的模块化原理，即任何资源都可以模块化且应该模块化处理，优点有以下三点，1：目录结构清晰化，2：资源处理集成化，3：项目依赖单一化。

### 组件化
将 UI 页面拆分正有模板+样式+逻辑组成的功能单元
模块化是在资源和代码方面对文件的拆分，而组件化是在 UI 层面进行的拆分。传统前端框架的思想是以 dom 优先，先操作 dom，再写出可复用的逻辑单元来操作 dom，而组件化框架是组件优先，将 dom 和与之一起的逻辑组成一个组件，再进行引用。我们封装了组件后，还需要对组件间的关系进行判定，例如继承，扩展，嵌套，包含等，这些关系统称为依赖

### 规范化
项目前期规范制定的好坏，直接决定后期的开发质量，分为项目目录规范化，编码规范化，前后端接口规范化，git分支管理，commit 描述规范，组件管理等编码规范化分为 htmlcss js img 命名规范这几类 接口规范，目的是规则先行，以减少联调中不必要的问题和麻烦，自责划分 前端，渲染逻辑和交互逻辑，后台，处理业务逻辑，各种格式的规定，例如 json 尽量简洁轻量，日期尽量字符串等等。

### 自动化
让简单重复的工作交给机器完成，例如自动化测试，自动化部署，自动化构建，持续继承等。

## webpack 的基本概念

### 构建流程
1. 根据 package.json 里的命令行和配置文件中收集参数
2. 传入参数，创建 compiler 实例；
3. 根据使用的 plugins，compiler 实例开启各种钩子，注册各种事件，并将相应钩子事件进行收集；
4. 根据入口文件来递归模块查找，并根据配置文件使用对应的 loader 对模块进行编译处理；
5. 编译完成后输出 chunk，触发挂载钩子上的plugin事件做相应处理，最后输出 bundle；

reference: https://zhuanlan.zhihu.com/p/611527476

#### 四个核心概念
- Entry（入口） 是 webpack 的入口起点，指示 webpack 应该以哪个文件作为其构建内部依赖图的开始。
- Output（输出） 属性告诉 webpack 输出创建的打包文件的位置，也可指定打包文件的名称，默认位置为 ./dist。
- Loader（加载器） 可以理解为 webpack 的编译器，它使得 webpack 可以处理一些非 JavaScript 文件。在对 loader 进行配置的时候，test 属性标志有哪些后缀的文件应该被处理，是一个正则表达式，use 属性指定 test 类型的文件应该使用哪个 loader 进行预处理。
- Plugins（插件）可以用于执行范围更广的任务，包括打包、优化、压缩、搭建服务器等等，要使用一个插件，一般是先使用 npm 包管理器进行安装，然后在配置文件中引入，最后将其实例化后传递给 plugins 数组属性。

### webpack 常用插件
- html-webpack-plugin 用于生成一个 html 文件，并将最终生成的 js，css 以及一些静态资源文件以 script 和 link 的形式动态插入其中
- webpack-dev-server 用于实时的打包编译，打包好的 main.js 是托管到了内存中，所以在项目根目录中看不到，但是我们可以认为在项目的根目录中，有一个看不见的 main.js
- CommonsChunkPlugin 用来提取第三方库（如 jQuery）和公共模块，常用于为多页面应用程序生成公共 chunk，避免重复引用。

## vite vs webpack
<table>
	<thead>
		<th></th>
		<th>vite</th>
		<th>webpack</th>
	</thead>
  <tr>
		<td>开发服务器</td>
		<td>开箱即用</td>
		<td>通过webpack-dev-server</td>
	</tr>
	<tr>
		<td>生态</td>
		<td>略弱</td>
		<td>完整</td>
	</tr>
	<tr>
		<td>打包方式</td>
		<td>开发时利用本地 ES 模块提供源代码（生产模式用rollup），源代码转换和服务在浏览器请求时进行</td>
		<td>需要额外配置来高效实现代码拆分，预先打包源代码和依赖项</td>
	</tr>
  <tr>
		<td>ts支持</td>
		<td>开箱即用</td>
		<td>需要额外配置和插件来支持</td>
	</tr>
  <tr>
		<td>缓存处理</td>
		<td>无缝处理</td>
		<td>需要配置</td>
	</tr>
  <tr>
		<td>优势</td>
		<td>快速的冷启动速度和高效的 HMR</td>
		<td>预先打包数据，浏览器导航速度快</td>
	</tr>
</table>

## vite 热更新原理
Vite 在开发模式下不打包源代码，而是直接利用浏览器原生支持的 ES Modules，在文件变更时，仅替换受影响的模块链。

### 模块依赖图 ModuleGraph

Vite Dev Server 会维护一张模块依赖图（ModuleGraph）。其中，每个文件都是一个模块。

- 记录每个模块被哪些模块引用（importers）
- 记录每个模块引用了哪些模块（importedModules）
  
每个模块节点包含：文件路径、转换后的代码、时间戳、HMR 边界等信息

### 工作流程

1. Vite 开发模式会自动向页面注入客户端运行时代码（/@vite/client），负责建立 WebSocket 连接，监听Vite Dev Server服务端消息，并使用 `chokidar` 监听文件系统变化。
2. 文件变化时在依赖图中向上查找，直到找到能接受（accept）热更新的模块，即 HMR 边界，以此最小化替换内容。
3. Vite Dev Server 通过 WebSocket 推送更新，发送 update消息到浏览器
4. 浏览器端运行的 Vite 客户端脚本收到消息后，根据 import.meta.hot API 的定义动态地重新请求并执行更新后的模块

## iframe跨域通信
1. 父页面通过子页面url的query参数传参
  iframe.src=`https://examples.com?id=1`
2. 父页面通过子页面url的锚点传参
  iframe.src=`https://examples.com#1`
3. cookie
* 同源时可直接读写 document.cookie
* 非同源时要求父子窗口共享顶级域名，设置 Cookie 的 `domain` 属性为域名，`SameSite=None` 和 `Secure` 属性

发送方
`document.cookie = "token=abc123; domain=.example.com; path=/; SameSite=None; Secure"`

接收方
`const token = document.cookie.split('; ').find(row => row.startsWith('token='))?.split('=')[1];`
4. `postMessage`

发送方
`otherWindow.postMessage(message, targetOrigin, [transfer]);`

接收方
```js
window.addEventListener("message", messageHandler);
function messageHandler(event) {
    // 必须验证消息来源
    const allowedOrigins = ['https://trusted.example'];
    if (!allowedOrigins.includes(event.origin)) return;
    
    // 处理有效消息
    console.log('Received:', event.data);
}
```

## 前端分片上传
### 功能
* 检查是否已上传
* 断点续传
* 分片上传，减小请求大小

### 流程
用户选择文件 → 计算文件哈希 → 文件分片 → 上传分片 → 合并分片

```js
async function upload() {
	// get file
  const file = document.getElementById('fileInput').files[0];
  if (!file) return;

  // calculate hash
  const fileHash = await calculateHash(file);
  
  // call api to check whether the file has existed
  const { data: existData } = await checkExistedFile(fileHash);
  if (existData.exist) {
    // file has existed
    return;
  }

  const chunkSize = 5 * 1024 * 1024; // 5MB chunk
  const chunkCount = Math.ceil(file.size / chunkSize);
  const uploadedChunks = existData.uploadedChunks || [];

  for (let i = 0; i < chunkCount; i++) {
    // skip the uploaded chunks
    if (uploadedChunks.includes(i)) continue;

		// get the chunk
    const start = i * chunkSize;
    const end = Math.min(start + chunkSize, file.size);
    const chunk = file.slice(start, end);

    await uploadChunk({chunk, idx:i});
  }

  // call api to merge chunks
  await mergeChunks();
}
```

## 强缓存与协商缓存
浏览器缓存主要分为两种：强缓存（也称为本地缓存）和 协商缓存（也称为弱缓存）。

当浏览器请求资源时，首先检查本地缓存是否过期。如果没过期，则直接从缓存中读取资源，无需向服务器发送任何请求。（强缓存）
如果过期了，则会发送请求到服务器询问服务器资源是否发生变化。如果服务器告知资源未改变，则浏览器从缓存中读取资源；如果服务器告知资源已改变，则浏览器会下载新资源并更新缓存。（协商缓存）

### 强缓存
强缓存通过 HTTP 响应头中的 `Cache-Control` 或 `Expires` 字段来控制。
#### `Cache-Control`
`Cache-Control` 支持多种指令，常见的包括：
* `max-age=seconds`: 指定资源被缓存的最大时间，单位为秒。例如，Cache-Control: max-age=3600 表示资源可以被缓存 1 小时。
* `private`: 表示资源只能被用户私有的浏览器缓存，不允许被共享缓存。
* `public`: 表示资源可以被任何缓存（包括私有缓存和共享缓存）缓存。
* `no-cache`: 强制浏览器进行协商缓存，即每次使用缓存资源前都需要向服务器确认资源是否过期。 虽然名字叫 no-cache，但实际上仍然允许浏览器缓存资源。
* `no-store`: 禁止浏览器和所有中间缓存存储任何版本的响应。 资源不进行缓存。

#### `Expires`
`Expires` 是 HTTP/1.0 的遗留物，优先级较低。它指定一个绝对的过期时间（GMT格式）。例如 Expires: Wed, 21 Oct 2023 07:28:00 GMT。但它依赖服务器和客户端的时间严格同步，如果时间不同步，会导致缓存混乱。

### 协商缓存
浏览器在请求中会带上它之前保存的、关于这个缓存的“标识”（如`ETag`, `Last-Modified`, `If-Modified-Since`, `If-None-Match`）。
服务器收到请求和这个标识后，会进行验证：
如果资源没有更新（和标识一致），服务器返回 304 Not Modified 状态码，响应体为空。则请求方可继续使用该资源。
如果资源已经更新（和标识不一致），服务器返回 200 OK 状态码，并在响应体中带上全新的资源内容。

### 应用场景
* 对于哈希命名的静态资源（如 app.4f8f8a.js）使用强缓存，设置一个很长的 `max-age`（例如一年）。因为文件名哈希变了，就是一个全新的文件，可以放心缓存。
* 对于HTML入口文件使用 `no-cache` 或较短的 `max-age` 配合协商缓存。确保用户总能尽快获取到最新的页面。
* 对于频繁更新的API接口数据使用协商缓存（ETag），减少不必要的数据传输，同时保证数据的实时性。

## web 性能指标

<table>
  <thead>
    <tr>
      <th></th>
      <th>指标名称</th>
      <th>衡量内容</th>
      <th>具体含义</th>
      <th>优化方式</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>FCP — First Contentful Paint（首次内容绘制）</td>
      <td>衡量“用户看到第一个内容”的速度</td>
      <td>浏览器首次渲染出任何文本、图片、非空白 Canvas 或 SVG 的时间点。在此之前，屏幕可能一直是一片空白。</td>
      <td>减少关键资源阻塞、使用字体显示策略、优化服务器响应时间等</td>
    </tr>
    <tr>
      <td>TTI — Time to Interactive（可交互时间）</td>
      <td>衡量“页面什么时候能真正被用户操作”的时间</td>
      <td>指页面已经稳定地可交互的时刻，要求主线程没有长时间任务（超过 50ms），且网络基本静默。</td>
      <td>合理拆分代码、延迟加载非首屏 JavaScript、减少长任务、优化主线程空闲时间</td>
    </tr>
    <tr>
      <td>TTFB — Time to First Byte（首字节时间）</td>
      <td>衡量服务器初始响应速度</td>
      <td>从浏览器发起导航请求，到接收到服务器返回的第一个字节所经过的时间。包含了网络延迟、DNS 查询、后端处理时间。</td>
      <td>使用 CDN、优化服务端处理逻辑、启用缓存、减少重定向、选择更快的主机</td>
    </tr>
    <tr>
      <td>LCP — Largest Contentful Paint（最大内容绘制）</td>
      <td>衡量页面主要内容加载速度</td>
      <td>记录视口内最大可见内容元素（如大图、视频封面、大段文本） 完成渲染的时间点。</td>
      <td></td>
    </tr>
    <tr>
      <td>INP — Interaction to Next Paint（交互到下次绘制）</td>
      <td>衡量页面对用户交互的整体响应速度（2024年3月正式取代 FID）</td>
      <td>记录用户一次交互（点击、触摸、按键）后，到浏览器绘制出下一帧画面的延迟时间。它会选取访问期间最慢的交互之一作为最终值。</td>
      <td></td>
    </tr>
    <tr>
      <td>CLS — Cumulative Layout Shift（累积布局偏移）</td>
      <td>衡量页面的视觉稳定性</td>
      <td>统计页面生命周期内所有非预期布局偏移的得分总和。比如文字突然下移、按钮突然跳走、广告突然撑开内容。</td>
      <td>为图片/视频/广告预留固定尺寸空间、避免在现有内容上方插入动态内容。</td>
    </tr>
  </tbody>
</table>


##  性能优化方案

### 做 SSE 渲染性能优化

降低渲染频率、减少 DOM 操作量、避免主线程阻塞。

- 缓冲message，统一渲染。可以用![rAF](/html/html.md#requestanimationframe-raf)实现。
- 增量更新，而非全量替换。优先用 `textContent`、`element.insertAdjacentText('beforeend', newChunk)` 或在末尾追加节点：若是 React/Vue，保证只更新差异部分，比如追加新 token 而非重新生成整个列表。
- 虚拟滚动 / 视窗化渲染。当 SSE 返回的是一个超长列表（如日志流、评论列表）时，只渲染可视区域附近的元素：
- CSS Containment 隔离渲染。对频繁更新的容器添加 `contain: strict` 或 `content-visibility: auto`，告诉浏览器该区域内部的变化不会影响外部布局：
- React用 `useRef` 存 `buffer`，用 `useState` 控制可渲染的分片，考虑 `useDeferredValue` 延迟非关键更新，将频繁变化的部分封装为单独组件并用 `React.memo` 避免兄弟组件重渲染。Vue使用 `shallowRef` 存放大文本；对列表用 `v-memo` 缓存 `v-for`；必要时手动操作 DOM 替代响应式更新以提升性能。


### 优化LCP

LCP 瓶颈主要在于加载阶段，即页面主要内容（如大图、标题）在屏幕上渲染出来的速度，要优化，就要确保构成页面主要内容的资源能够以最快的速度被加载和渲染。

#### 优化方式

1. 优化资源加载：确保关键资源“优先通行”
- 使用 preload 和 fetchpriority：对于LCP元素（如主图），在HTML的 `<head>` 中添加 `<link rel="preload">` 标签，并配合 `fetchpriority="high"` 属性，告知浏览器这是需要优先加载的资源。
- 放弃懒加载：避免对首屏的LCP元素使用 `loading="lazy"` 属性，这会延迟加载，严重拖慢LCP时间。
- 使用现代图片格式：使用 WebP 或 AVIF 等格式压缩图片，相比 PNG/JPEG 能大幅减小体积，加快传输速度。
- 减少关键请求链：确保 LCP 元素在初始 HTML 中就是可见的 `<img>` 标签，而不是在 CSS 背景图或 JavaScript 中加载，避免浏览器必须先下载并解析其他资源后才能发现它。

2. 优化关键渲染路径（Critical Rendering Path, CRP）
- 内联关键 CSS (Critical CSS)：将渲染首屏内容所必需的CSS直接内联在HTML的 `<style>` 标签中，其余的CSS则异步加载，以减少渲染阻塞时间。
- 延迟非关键 JavaScript：将非首屏必需的JS脚本使用 defer 或 async 属性标记，或放在页面底部加载，防止其阻塞HTML解析和页面渲染。

3. 提升网络与服务器端性能

- 减少首字节时间 (TTFB)：TTFB 是 LCP 的上限，如果服务器响应慢，前端优化将事倍功半。目标是将其降至 800ms 以下，最好在 200ms 以内。
- 善用资源提示：使用 `<link rel="preconnect">` 提前与跨域资源（如CDN、图片源、第三方API）建立连接，可以节省 100-300ms 的 DNS、TCP 和 TLS 握手时间。
- 配置高效的缓存策略：为静态资源（如图片、CSS、JS）设置强缓存（如 max-age 和 immutable），并配合内容哈希（Content Hash）实现缓存更新，可减少60%以上的重复请求。
- 使用内容分发网络 (CDN)：将资源部署到离用户更近的CDN节点，能显著减少物理延迟。
- 升级网络协议：使用 HTTP/2 或 HTTP/3 协议，利用多路复用等功能，减少队头阻塞，提高传输效率。   

### 优化 INP

优化INP的方式是避免主线程（Main Thread）在执行耗时任务时，让用户等待输入。

#### 优化方式

1. 将长任务拆解为多个小任务，让出主线程控制权：
- scheduler.yield()：这是一个现代API，能更精确地让出控制权。
- setTimeout：一个兼容性良好的经典回退方案。
- requestIdleCallback：适合执行非关键的后台任务（如发送分析数据）。
- 将密集计算交给 Web Workers：对于图表绘制、数据加密、大型数组排序等CPU密集型操作，应放在Web Worker中执行，避免阻塞主线程。

2. 优化事件处理

- 防抖 (Debounce) 和节流 (Throttle)：对于滚动、输入等高频触发的事件，使用防抖和节流技术来限制事件处理函数的执行频率。
- 推迟非关键更新：在事件处理函数中，将非关键的副作用逻辑（如埋点统计）推迟到主线程空闲时再执行。
- 在交互发生的JS事件中，用一个独立的 setTimeout 包裹这些非关键任务，能确保浏览器优先绘制。
- 在React中，可使用 `useTransition` Hook将耗时状态更新标记为非紧急，确保UI在交互时保持响应。
- 避免布局抖动 (Layout Thrashing)：高效的DOM操作应该是批量读取再批量写入，避免在循环中交叉执行读写操作，从而避免强制同步布局。


## SSR vs CSR

<table>
  <thead>
    <tr>
      <th></th>
      <th>客户端渲染 (Client Side Rendering)</th>
      <th>服务器端渲染 (Server Side Rendering)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>渲染发生位置</td>
      <td>完全在浏览器中执行 JS 生成 DOM</td>
      <td>先在服务器生成完整 HTML，浏览器再进行“水合”</td>
    </tr>
    <tr>
      <td>初始 HTML</td>
      <td>几乎为空：<code>&lt;div id="root"&gt;&lt;/div&gt;</code></td>
      <td>包含页面所有可见内容的完整 HTML</td>
    </tr>
    <tr>
      <td>首屏可见速度</td>
      <td>慢，需等待 JS 下载、解析、执行后才能看到内容（白屏时间长）</td>
      <td>快，HTML 到达即显示内容（白屏时间极短）</td>
    </tr>
    <tr>
      <td>搜索引擎优化 (SEO)</td>
      <td>差，爬虫可能只抓到空壳，需额外处理</td>
      <td>好，爬虫直接获得完整的可索引内容</td>
    </tr>
    <tr>
      <td>社交分享预览</td>
      <td>容易失败，抓取不到动态内容</td>
      <td>稳定，meta 标签和内容都在初始 HTML 中</td>
    </tr>
    <tr>
      <td>服务器负载</td>
      <td>低，只提供静态文件</td>
      <td>较高，每次请求都可能需要在服务器端渲染页面</td>
    </tr>
    <tr>
      <td>首字节时间 (TTFB)</td>
      <td>通常很快（返回小 HTML 或静态文件）</td>
      <td>可能更慢，如果服务器需要等待数据才能渲染</td>
    </tr>
    <tr>
      <td>交互就绪时间 (TTI)</td>
      <td>首次加载长，但一旦加载完成，后续交互飞快</td>
      <td>内容先可见，但需等待 JS 加载和水合完成才能交互</td>
    </tr>
    <tr>
      <td>页面切换体验</td>
      <td>快，类似原生 App，通常无整页刷新</td>
      <td>传统模式下整页刷新（现代框架支持客户端导航混合）</td>
    </tr>
    <tr>
      <td>开发复杂度</td>
      <td>纯前端思维，无需担心服务端环境</td>
      <td>需处理同构代码、服务端/客户端环境差异、水合匹配</td>
    </tr>
  </tbody>
</table>

## 登录过程中的token

### 流程

1. 用户提交凭证：用户在登录页输入用户名/密码，前端通过 HTTPS POST 请求发送至后端登录接口。
2. 后端验证：后端校验凭证合法性，若正确则生成一个 Token（如 JWT），并将其返回给前端。
3. 前端存储 Token：前端收到 Token 后，通常存储在 localStorage、sessionStorage 或 Cookie中。
4. 携带 Token 请求：用户后续访问需要认证的接口时，前端在 HTTP 请求头 `Authorization: Bearer <token>` 中携带 Token。
5. 后端验证 Token：后端解析并验证 Token 的有效性（签名、过期时间等），通过则返回数据，否则要求重新登录。
6. 登出：前端清除本地存储的 Token，并通知后端将该 Token 加入黑名单。

### 机制
- 无状态：服务端通常不保存 Token，只负责签发和验证（JWT 自包含用户信息、过期时间等）
- 防止 XSS：不将 Token 存于 localStorage 可改用 HttpOnly Cookie
- 防止 CSRF：若用 Cookie 存 Token，需启用 SameSite=Strict/Lax 或使用 CSRF Token

## 设计模式
### 单例模式 Singleton
确保全局唯一实例，避免重复创建消耗资源

#### 应用场景
- 全局状态管理（如Vuex/Redux的Store实现原理）
- 浏览器环境中的window对象

#### 实现
```ts
class Singleton {
	instance: Singleton;
  constructor() {
    if (!Singleton.instance) {
      this.logs = [];
      Singleton.instance = this;
    }
    return Singleton.instance;
  }
  
}
```

### 策略模式 Strategy
封装算法族，支持运行时动态切换。

#### 应用场景
- 表单多规则校验系统
- 电商促销活动中优惠券计算策略

#### 实现
```ts
const strategies = {
  strategy1: (value) => /* do something */,
  strategy2: (value) => /* do something */
};

function useStrategy(input, strategy) {
  return strategies[strategy](input);
}
```

### 观察者模式 Observer
定义了对象之间一对多的依赖关系，当一个对象状态发生改变时，所有依赖它的对象都会自动收到通知并更新。
使得主题和观察者之间松耦合，主题不需要知道观察者的具体类，只需要知道观察者接口。并且可以随时增加和删除观察者，符合开闭原则。

#### 应用场景
- DOM事件系统, 浏览器的事件监听机制
- Vue响应式系统通过`Object.defineProperty`实现数据监听
- React Context API的Provider-Consumer机制

#### 实现
- Subject（主题/被观察者）：维护观察者列表，提供添加、删除和通知观察者的方法
- Observer（观察者）：定义更新接口，当主题状态变化时接收通知
- ConcreteSubject（具体主题）：实现主题接口，存储状态，状态改变时通知观察者
- ConcreteObserver（具体观察者）：实现观察者接口，保持与主题状态的一致性

```ts
// 观察者接口
interface Observer<T = any> {
    update(data: T): void;
}

// 主题接口
interface Subject<T = any> {
    attach(observer: Observer<T>): void;
    detach(observer: Observer<T>): void;
    notify(data?: T): void;
}

// 具体主题实现
class ConcreteSubject<T> implements Subject<T> {
    private observers: Observer<T>[] = [];
    private state: T;
    
    constructor(initialState: T) {
        this.state = initialState;
    }
    
    attach(observer: Observer<T>): void {
        const exists = this.observers.includes(observer);
        if (!exists) {
            this.observers.push(observer);
        }
    }
    
    detach(observer: Observer<T>): void {
        const index = this.observers.indexOf(observer);
        if (index !== -1) {
            this.observers.splice(index, 1);
        }
    }
    
    notify(data?: T): void {
        if (data !== undefined) {
            this.state = data;
        }
        this.observers.forEach(observer => observer.update(this.state));
    }
    
    setState(newState: T): void {
        this.state = newState;
        this.notify();
    }
    
    getState(): T {
        return this.state;
    }
}

// 具体观察者实现
class ConcreteObserver<T> implements Observer<T> {
    private name: string;
    
    constructor(name: string) {
        this.name = name;
    }
    
    update(data: T): void {
        console.log(`${this.name} 收到更新:`, data);
        // 执行相应的业务逻辑
    }
}

// 使用示例
const subject = new ConcreteSubject<string>('初始状态');
const observer1 = new ConcreteObserver<string>('观察者1');
const observer2 = new ConcreteObserver<string>('观察者2');

subject.attach(observer1);
subject.attach(observer2);

subject.setState('新状态'); // 两个观察者都会收到通知
```

#### 与发布-订阅模式的区别
- 在观察者模式中，主题和观察者是直接关联的，主题维护了一个观察者列表，并直接向观察者发送通知。
- 在发布-订阅模式中，发布者和订阅者之间通过一个消息通道（事件总线）进行通信，发布者将消息发布到通道，订阅者从通道订阅消息。发布者和订阅者不知道对方的存在。

### 发布-订阅模式
对象间一对多的依赖关系，当一个对象的状态发送改变时，所有依赖于它的对象都将得到状态改变的通知。
订阅者（Subscriber）把自己想订阅的事件注册（Subscribe）到调度中心（Event Channel），当发布者（Publisher）发布该事件（Publish Event）到调度中心，也就是该事件触发时，由调度中心统一调度（Fire Event）订阅者注册到调度中心的处理代码。

#### 应用场景
- 应用程序需要「向大量消费者广播信息」。例如微信订阅号就是一个消费者量庞大的广播平台。
- 应用程序需要与一个或多个独立开发的应用程序或服务「通信」，这些应用程序或服务可能使用不同的平台、编程语言和通信协议。
- 应用程序可以向消费者发送信息，而不需要消费者的实时响应。
- Node.js `EventEmitter` 中的 `on` 和 `emit` 方法； Vue 中的 `$on` 和 `$emit` 方法

#### 实现
创建一个对象并在该对象上创建一个缓存列表（调度中心）
`on` 方法用来把函数 `fn` 加到缓存列表中（订阅者注册事件到调度中心）
`emit` 方法取到 arguments 里第一个当做 event，根据 event 值去执行对应缓存列表中的函数（发布者发布事件到调度中心，调度中心处理代码）
`off` 方法可以根据 event 值取消订阅（取消订阅）
`once` 方法只监听一次，调用完毕后删除缓存函数（订阅一次，不一定存在）

```ts
interface Publisher {
  subscriber: string;
  data: any;
}

interface EventChannel {
  on  : (subscriber: string, callback: () => void) => void;
  off : (subscriber: string, callback: () => void) => void;
  emit: (subscriber: string, data: any) => void;
}

interface Subscriber {
  subscriber: string;
  callback: () => void;
}

class ConcreteEventChannel implements EventChannel {
  // 初始化订阅者对象
  private subjects: { [key: string]: Function[] } = {};

  // 实现添加订阅事件
  public on(subscriber: string, callback: () => void): void {
    console.log(`收到订阅信息，订阅事件：${subscriber}`);
    if (!this.subjects[subscriber]) {
      this.subjects[subscriber] = [];
    }
    this.subjects[subscriber].push(callback);
  };

  // 实现取消订阅事件
  public off(subscriber: string, callback: () => void): void {
    console.log(`收到取消订阅请求，需要取消的订阅事件：${subscriber}`);
    if (callback === null) {
      this.subjects[subscriber] = [];
    } else {
      const index: number = this.subjects[subscriber].indexOf(callback);
      ~index && this.subjects[subscriber].splice(index, 1);
    }
  };
  
  // 实现发布订阅事件
  public emit (subscriber: string, data = null): void {
    console.log(`收到发布者信息，执行订阅事件：${subscriber}`);
    this.subjects[subscriber].forEach(item => item(data));
  };
}

class ConcretePublisher implements Publisher {
  public subscriber: string = "";
  public data: any; 
  constructor(subscriber: string, data: any) {
    this.subscriber = subscriber;
    this.data = data;
  }
}

class ConcreteSubscriber implements Subscriber {
  public subscriber: string = "";
  constructor(subscriber: string, callback: () => void) {
    this.subscriber = subscriber;
    this.callback = callback;
  }
  public callback(): void { };
}


/* 运行示例 */
const sub1 = new ConcreteSubscriber(
  "running",
  () => { 
    console.log("订阅者 sub1 订阅事件成功！执行回调~");
  }
);

const sub2 = new ConcreteSubscriber(
  "swimming",
  () => { 
    console.log("订阅者 sub2 订阅事件成功！执行回调~");
  }
);

const sub3 = new ConcreteSubscriber(
  "swimming",
  () => { 
    console.log("订阅者 sub3 订阅事件成功！执行回调~");
  }
);

const pub = new ConcretePublisher(
  "swimming",
  {message: "pub 发布消息~"}
);

const eventBus = new ConcreteEventChannel();
eventBus.on(sub1.subscriber, sub1.callback);
eventBus.on(sub2.subscriber, sub2.callback);
eventBus.on(sub3.subscriber, sub3.callback);

// 发布者 pub 发布 "swimming"相关的事件
eventBus.emit(pub.subscriber, pub.data); 
eventBus.off (sub3.subscriber, sub3.callback);
eventBus.emit(pub.subscriber, pub.data);

/*
输出结果：
[LOG]: 收到订阅信息，订阅事件：running
[LOG]: 收到订阅信息，订阅事件：swimming
[LOG]: 收到订阅信息，订阅事件：swimming
[LOG]: 收到发布者信息，执行订阅事件：swimming 
[LOG]: 订阅者 sub2 订阅事件成功！执行回调~ 
[LOG]: 订阅者 sub3 订阅事件成功！执行回调~ 
[LOG]: 收到取消订阅请求，需要取消的订阅事件：swimming 
[LOG]: 收到发布者信息，执行订阅事件：swimming 
[LOG]: 订阅者 sub2 订阅事件成功！执行回调~ 
*/
```
