# ⚠️ 构建APK需要安装Java

## 问题说明

构建Android项目需要Java Development Kit (JDK)，但您的系统尚未安装。

## 解决方案

### 方案1：安装JDK（推荐）

#### 下载JDK 17
1. 访问以下任一网站下载JDK 17：
   - **Oracle JDK**: https://www.oracle.com/java/technologies/downloads/#java17
   - **Microsoft OpenJDK**: https://learn.microsoft.com/zh-cn/java/openjdk/download
   - **Adoptium (推荐)**: https://adoptium.net/zh-CN/temurin/releases/?version=17

2. 选择Windows版本下载（约180MB）

3. 安装JDK
   - 双击安装包
   - 按默认选项安装
   - 记住安装路径（通常是 `C:\Program Files\Java\jdk-17`）

#### 配置环境变量
1. 右键"此电脑" → 属性 → 高级系统设置 → 环境变量
2. 在"系统变量"中点击"新建"：
   - 变量名：`JAVA_HOME`
   - 变量值：`C:\Program Files\Java\jdk-17`（您的实际安装路径）
3. 编辑"Path"变量，添加：
   - `%JAVA_HOME%\bin`
4. 点击"确定"保存

#### 验证安装
打开新的命令提示符窗口，运行：
```cmd
java -version
```

应该看到类似输出：
```
java version "17.0.x"
```

#### 然后构建APK
```cmd
cd android-note-todo-app
gradlew.bat assembleDebug
```

---

### 方案2：使用Android Studio（最简单⭐）

Android Studio自带JDK，无需单独安装：

1. **下载Android Studio**
   - 访问：https://developer.android.com/studio
   - 下载Windows版本（约1GB）
   - 安装时会自动配置JDK

2. **打开项目**
   - 启动Android Studio
   - File → Open
   - 选择 `android-note-todo-app` 文件夹

3. **构建APK**
   - Build → Build Bundle(s) / APK(s) → Build APK(s)
   - 等待完成
   - APK位置：`app/build/outputs/apk/debug/app-debug.apk`

**优势**：
- ✅ 自动安装和配置JDK
- ✅ 自动下载Android SDK
- ✅ 可视化界面，更容易操作
- ✅ 一站式解决所有依赖

---

### 方案3：在线构建（无需本地环境）

如果不想安装任何软件，可以使用在线构建服务：

#### 使用GitHub Actions
1. 在GitHub创建仓库
2. 上传 `android-note-todo-app` 项目
3. GitHub会自动构建APK
4. 在Actions页面下载构建好的APK

项目已包含 `.github/workflows/android.yml` 配置文件。

---

## 推荐方案对比

| 方案 | 难度 | 时间 | 优点 |
|------|------|------|------|
| 安装JDK | ⭐⭐ | 30分钟 | 轻量级，命令行构建 |
| Android Studio | ⭐ | 1小时 | 最简单，功能完整 |
| 在线构建 | ⭐ | 10分钟 | 无需本地环境 |

---

## 快速决策

### 如果您想快速构建APK
→ **使用Android Studio**（方案2）

### 如果您是开发者，需要命令行工具
→ **安装JDK**（方案1）

### 如果您不想安装任何软件
→ **使用GitHub Actions**（方案3）

---

## 下载链接汇总

- **JDK 17 (Adoptium)**: https://adoptium.net/zh-CN/temurin/releases/?version=17
- **Android Studio**: https://developer.android.com/studio
- **GitHub**: https://github.com

---

## 需要帮助？

详细步骤请参考：
- [`BUILD_GUIDE.md`](BUILD_GUIDE.md) - 完整构建指南
- [`直接构建APK指南.md`](直接构建APK指南.md) - 最简单的方法

---

**建议**：如果您是第一次构建Android项目，强烈推荐使用Android Studio（方案2），它会自动处理所有依赖和配置。
