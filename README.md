# 中老年艺术培训机构网站

一个温馨大气、适合中老年审美的艺术培训网站模板，支持舞蹈、声乐、走秀等课程展示，以及户外活动风采展示。

---

## 📁 文件结构

```
网站代码/
├── index.html       # 首页
├── courses.html     # 课程介绍页
├── activities.html  # 活动风采页
├── contact.html     # 联系我们页
├── style.css        # 样式表
└── README.md        # 本说明文件（本文件）
```

---

## 🚀 如何上传到 GitHub Pages

### 方法一：通过 GitHub 网页端上传（推荐新手）

**Step 1: 创建 GitHub 账号**
1. 访问 [GitHub官网](https://github.com)
2. 点击 "Sign up" 注册账号
3. 完成邮箱验证

**Step 2: 创建新的仓库（Repository）**
1. 登录后，点击右上角的 "+" → "New repository"
2. 填写仓库信息：
   - Repository name: `art-training-website`（或您喜欢的名称）
   - Description: `中老年艺术培训机构网站`
   - 选择 "Public"（公开仓库才能使用 GitHub Pages）
   - 勾选 "Add a README file"
3. 点击 "Create repository"

**Step 3: 上传网站文件**
1. 进入您刚创建的仓库
2. 点击 "Add file" → "Upload files"
3. 将 `网站代码` 文件夹中的所有文件拖拽到上传区域：
   - index.html
   - courses.html
   - activities.html
   - contact.html
   - style.css
4. 在 "Commit changes" 中填写简短说明，如 "上传网站文件"
5. 点击 "Commit changes"

**Step 4: 启用 GitHub Pages**
1. 进入仓库的 "Settings"（设置）
2. 滚动到 "GitHub Pages" 部分
3. 在 "Source" 下拉菜单中选择 "Deploy from a branch"
4. 在 "Branch" 下拉菜单中选择 "main"，文件夹选择 "root"
5. 点击 "Save"
6. 等待1-2分钟，页面会显示您的网站地址：
   - 格式：`https://[您的用户名].github.io/[仓库名]/`
   - 例如：`https://zhangsan.github.io/art-training-website/`

**恭喜！您的网站已经上线了！** 🎉

---

### 方法二：通过 Git 命令行上传

如果您已安装 Git，可使用命令行：

```bash
# 1. 进入网站代码目录
cd 网站代码

# 2. 初始化 Git 仓库
git init

# 3. 添加所有文件
git add .

# 4. 提交
git commit -m "Initial commit"

# 5. 在 GitHub 创建仓库后，关联远程仓库
git remote add origin https://github.com/您的用户名/仓库名.git

# 6. 推送到 GitHub
git push -u origin main
```

然后按照方法一的 Step 4 启用 GitHub Pages。

---

## ✏️ 如何修改网站内容

### 需要修改的占位符

在所有 HTML 文件中，搜索以下占位符并替换为您的实际信息：

| 占位符 | 说明 | 示例 |
|--------|------|------|
| `【您的公司名称】` | 您的机构名称 | 夕阳红艺术培训中心 |
| `【成立年份】` | 机构成立年份 | 2018年 |
| `【联系电话】` | 固定电话或手机 | 010-12345678 |
| `【手机号码】` | 手机号 | 13800138000 |
| `【微信咨询】` | 微信号 | wlm13800138000 |
| `【公众号名称】` | 微信公众号名称 | 夕阳红艺术 |
| `【详细地址】` | 机构详细地址 | 北京市朝阳区XX路88号 |
| `【电子邮箱】` | 邮箱地址 | info@example.com |
| `【营业时间】` | 营业时间 | 周一至周六 9:00-18:00 |
| `【日期】` | 活动具体日期 | 2024年5月1日 |
| `【地点】` | 活动地点 | 颐和园 |
| `【活动名称】` | 活动名称 | 春季踏青活动 |

### 修改图片

所有页面都预留了图片占位区域，显示为彩色渐变背景。

**添加图片的方法：**

1. 将您的图片文件放入 `images` 文件夹（需新建）
2. 修改 HTML 中对应的 `<img>` 标签：

```html
<!-- 修改前（占位符） -->
<div class="about-image">
    <span>📷 公司环境图片区域<br>建议尺寸：600×450px</span>
</div>

<!-- 修改后（添加实际图片） -->
<img src="images/about.jpg" alt="公司环境" style="width: 100%; height: 100%; object-fit: cover;">
```

**图片尺寸建议：**
- 首页公司介绍图片：600×450px
- 课程详情图片：500×500px
- 活动卡片图片：400×280px
- Logo图片：建议 200×60px 透明背景

### 修改配色方案

打开 `style.css`，找到"配色变量"区域（文件开头约第15行）：

```css
:root {
    /* ========== 请在这里修改配色方案 ========== */
    /* 主色调 - 温馨的暖色调 */
    --primary-color: #c75c5c;        /* 主色，可改为您喜欢的颜色 */
    --primary-dark: #a84848;        /* 主色深色 */
    --primary-light: #e8a0a0;       /* 主色浅色 */
    
    /* 辅助色 */
    --secondary-color: #5a8f7b;     /* 辅助色 */
    
    /* ... 其他颜色 */
}
```

### 修改课程安排

在 `courses.html` 中，找到对应的课程卡片，修改课程时间安排。

### 添加更多活动

在 `activities.html` 中，找到活动卡片示例，复制粘贴并修改内容。

### 添加地图

在 `contact.html` 中，找到地图占位区域，可以：

**方式一：嵌入百度地图**
1. 访问 [百度地图开放平台](https://lbsyun.baidu.com/)
2. 创建应用，获取 ak 密钥
3. 使用地图生成器创建代码并嵌入

**方式二：嵌入高德地图**
1. 访问 [高德开放平台](https://lbs.amap.com/)
2. 创建应用，获取 key
3. 使用地图组件

---

## 📱 功能特点

- ✅ **响应式设计**：完美适配手机、平板、电脑
- ✅ **移动端友好**：自动切换导航菜单
- ✅ **大字体设计**：适合中老年用户阅读
- ✅ **温馨配色**：暖色调，温馨大气
- ✅ **操作简便**：代码结构清晰，易于修改
- ✅ **无需后端**：纯静态网站，托管简单

---

## 🛠 技术支持

如有问题，请参考：
- [GitHub Pages 官方文档](https://docs.github.com/cn/pages)
- [HTML 入门教程](https://developer.mozilla.org/zh-CN/docs/Learn/HTML)
- [CSS 入门教程](https://developer.mozilla.org/zh-CN/docs/Learn/CSS)

---

## 📝 注意事项

1. **图片命名**：请使用英文或数字命名图片，避免中文名称
2. **文件编码**：所有文件已使用 UTF-8 编码，中文显示正常
3. **本地预览**：双击 `index.html` 即可在浏览器中预览
4. **定期更新**：请定期更新联系方式和活动信息

---

*祝您的艺术培训机构越办越好！* 🌟
