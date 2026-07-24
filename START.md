# 🚀 一键启动指南

## 方法1: npm 命令启动（推荐）

### 第1步：打开终端
- **Windows**: 按 `Win + R`，输入 `cmd` 或 `powershell`
- **Mac**: 按 `Cmd + Space`，输入 `Terminal`
- **Linux**: Ctrl + Alt + T

### 第2步：进入项目目录
```bash
cd probable-umbrella
```

### 第3步：安装依赖（仅需一次）
```bash
npm install
```

### 第4步：启动游戏
```bash
npm start
```

✅ 游戏会自动在浏览器打开 `http://localhost:3000`

---

## 方法2: 使用 VS Code

### 第1步：打开 VS Code
- 点击文件 → 打开文件夹 → 选择 `probable-umbrella`

### 第2步：打开集成终端
- 按 `Ctrl + ~` 或 菜单 → 终端 → 新建终端

### 第3步：执行命令
```bash
npm install
npm start
```

---

## 方法3: 使用 WebStorm/PhpStorm IDE

### 第1步：打开项目
- File → Open → 选择 `probable-umbrella`

### 第2步：安装依赖
- Terminal 底部 → 输入：
```bash
npm install
```

### 第3步：运行
- 右上角 ▶ 按钮 → 选择 `npm: start`

---

## 如果没有 Node.js

### 检查是否已安装
```bash
node --version
npm --version
```

### 安装 Node.js
1. 访问 https://nodejs.org/
2. 下载 **LTS 版本**（长期支持版本）
3. 安装程序中一直点 "下一步" 即可
4. 安装完后重启电脑
5. 再次打开终端运行 `npm start`

---

## 常见问题

### Q: 显示 "npm: 未找到命令"
**A**: Node.js 没有安装或路径错误，需要重装 Node.js

### Q: 显示 "EACCES permission denied"
**A**: 权限问题，尝试：
```bash
sudo npm install
sudo npm start
```

### Q: 端口3000被占用
**A**: 自动使用其他端口，或者杀死占用进程：
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Mac/Linux
lsof -i :3000
kill -9 <PID>
```

### Q: 安装很慢
**A**: 使用国内 npm 镜像：
```bash
npm config set registry https://registry.npmmirror.com
npm install
```

### Q: 游戏加载很慢
**A**: 正常，首次加载会编译 TypeScript，等1-2分钟即可

---

## ✨ 成功标志

✅ 看到浏览器自动打开
✅ 显示 "Compiled successfully!"
✅ 左侧显示游戏控制面板
✅ 中央显示市场数据
✅ 可以点击暂停/继续按钮

## 🎮 开始游戏

1. 点击左侧 **"▶ 继续"** 开始模拟
2. 观察商品价格波动
3. 看工厂如何投资和破产
4. 注意人口的SoL和激进度变化
5. 使用 **"⏭⏭ 一年"** 快速推进

---

## 🆘 还是有问题？

1. 检查是否在项目根目录（能看到 `package.json`）
2. 尝试删除 `node_modules` 文件夹后重新 `npm install`
3. 清空浏览器缓存（Ctrl + Shift + Delete）
4. 更新 Node.js 到最新版本

祝您游戏愉快！⚙️ 维多利亚III 经济模拟器 🎮
