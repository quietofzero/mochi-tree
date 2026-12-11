# 奶家冬日树 · MochiFamily 3D Soft-Body Tree

3D 软体圣诞树互动网页：17 款奶娃角色组成圣树 / 心阵 / 镜湖 / 星图 / 星轨五种阵型，含圣诞挂饰、飘雪、召唤、弹跳波、散落、拍立得留影等交互。

## 在 VSCode 中本地运行

> 注意：页面会通过 fetch 加载 `.glb` 模型和音频，**不能直接双击 `index.html` 用 file:// 打开**（浏览器会拦截本地请求），需要起一个本地静态服务器。

### 方式一：Live Server 插件（推荐）
1. 在 VSCode 扩展市场安装 **Live Server**（作者 Ritwick Dey）。
2. 用 VSCode 打开本文件夹（`File → Open Folder`）。
3. 右键 `index.html` → **Open with Live Server**，浏览器自动打开 `http://127.0.0.1:5500`。

### 方式二：命令行静态服务器
在本文件夹下任选其一：

```bash
# Node（本仓库已自带零依赖脚本 server.js）
node server.js
# Python 3
python3 -m http.server 8080
```

然后浏览器访问 `http://localhost:8080`。

## 目录结构

```
index.html              页面入口（业务脚本已内联，无需构建）
styles/                 样式（tokens.css 变量 / main.css 主样式）
vendor/three/           three.js UMD 核心 + 经典 GLTFLoader
assets/models/          17 个 .glb 角色模型
assets/audio/           奶娃原声采样
assets/favicon.svg      站点图标
```

## 交互说明

- **换角色**：左上角下拉切换单角色专场或全族 17 款混排。
- **召唤+3 / 弹跳波 / 散落**：左上按钮控制角色数量、律动与散落。
- **底部阵型栏**：圣树、心阵、镜湖、星图、星轨、浅笑、全景、围炉。
- **麦吹 / 手势**：右上角按钮，需授权麦克风、摄像头；手势识别模型在首次使用时按需加载。

## 许可与出处

- 角色 3D 模型改编自 [sheepbooy/naiwa-models](https://github.com/sheepbooy/naiwa-models)，采用 **CC BY-NC 4.0**（知识共享署名-非商业性使用），仅用于个人学习、非商业展示。
- 3D 引擎 [Three.js](https://threejs.org/)，MIT License。
- 本仓库为对公开教学作品的学习复刻，请勿用于商业用途。
