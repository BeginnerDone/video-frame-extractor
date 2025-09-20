# 🎬 视频帧提取工具

从视频中提取任意帧作为高清图片的简单工具。

## 🚀 使用方法

1. 启动本地服务器（任选一种）：
   ```bash
   # Python（推荐，系统自带）
   python3 -m http.server 8000
   
   # Node.js - live-server（热重载，开发友好）
   npx live-server --port=8000
   
   # Node.js - http-server
   npx http-server -p 8000
   
   # Node.js - serve
   npx serve -l 8000
   ```
2. 打开浏览器访问 `http://localhost:8000`
3. 拖拽视频文件到页面
4. 定位到想要的画面，点击"捕获当前帧"
5. 下载图片

## ⌨️ 快捷键

- `←` `→` 逐帧控制
- `空格` 播放/暂停

## 📁 文件

- `index.html` - 主文件，包含所有代码