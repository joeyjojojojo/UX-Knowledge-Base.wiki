## 一、UI界面原子元素 

| 分类 | 元素 | 英文 | 用途 / 示例 |
|------|------|------|-------------|
| **1. 布局与结构（Layout & Structure）** | 栅格系统 | Grid System | 页面整体排版，保证对齐和响应式布局 |
|  | 容器 / 区块 | Container / Section | 用于分组内容，形成视觉层级 |
|  | 面板 / 折叠面板 | Panel / Accordion | 折叠或展开内容，节省空间 |
|  | 分隔线 / 空白 / 间距 | Divider / Spacer | 在内容之间提供清晰分割，保持呼吸感 |
| **2. 导航（Navigation）** | 顶部导航栏 | Top Navigation Bar | 页面主导航入口 |
|  | 侧边栏 | Sidebar | 提供全局或分组导航 |
|  | 标签页 | Tabs | 在同一层级内容间切换 |
|  | 文字链 | Text Link / Hyperlink | 跳转页面或锚点导航，轻量级导航方式 |
|  | 面包屑导航 | Breadcrumbs | 显示层级路径，方便返回 |
|  | 分页器 | Pagination | 控制长列表或数据分页 |
| **3. 信息展示（Information Display）** | 卡片 | Card | 展示信息的独立模块 |
|  | 列表 / 表格 | List / Table | 批量展示结构化数据 |
|  | 标签 / 徽章 | Tag / Badge | 显示状态或分类（如“新”/“待处理”） |
|  | 头像 | Avatar | 用户身份或形象表示 |
|  | 图标 | Icon | 辅助理解操作或状态 |
|  | 进度条 / 加载动画 | Progress Bar / Spinner | 显示加载或任务进度 |
| **4. 媒体与数据可视化（Media & Visualization）** | 图片 | Image | 传达视觉信息 |
|  | 视频 / 音频播放器 | Video / Audio Player | 展示或播放多媒体 |
|  | 图表 | Charts / Graphs | 数据可视化（折线图 / 饼图 / 柱状图） |
|  | 插画 / 装饰图形 | Illustration | 增强氛围或品牌风格 |
| **5. 排版与样式（Typography & Style）** | 标题 / 段落 | Heading / Paragraph | 组织文本内容 |
|  | 字体样式 | Typography | 控制字体层级与可读性 |
|  | 颜色 / 阴影 / 圆角 | Colors / Shadows / Border Radius | 突出视觉层级与氛围 |
|  | 背景 | Background | 增强视觉层次或区分区域 |
| **6. 输入与交互（Input & Interaction）** | 按钮 | Button | 触发操作（提交 / 下一步） |
|  | 输入框 | Text Field / Textarea | 输入文本或多行内容 |
|  | 下拉选择 | Dropdown / Select | 在多个选项中选择 |
|  | 单选 / 多选 | Radio / Checkbox | 选择单项或多项 |
|  | 开关 | Switch / Toggle | 启用或禁用某功能 |
|  | 滑块 | Slider | 设置数值范围或音量等 |
|  | 上传控件 | File Upload | 上传文件或图片 |
| **7. 反馈与提示（Feedback & Status）** | 弹窗 | Modal / Dialog | 强调信息或操作确认 |
|  | 提示气泡 | Tooltip / Popover | 悬停或点击时提供补充说明 |
|  | 通知 / 横幅 / 公告 | Toast / Snackbar / Push / Banner | 系统消息提醒（如保存成功） |
|  | 表单校验提示 | Validation Message | 显示输入是否正确 |
|  | 空状态 | Empty State | 没有数据时给用户指引 |




## 二、组合型界面元素 

| 分类 | 元素 | 英文 | 典型组成 | 用途 / 示例 |
|------|------|------|----------|-------------|
| **1. 数据采集与输入（Data Entry）** | 表单 | Form | 输入框 + 单选/多选 + 按钮 + 校验提示 | 信息采集（注册、反馈） |
|  | 登录框 / 注册框 | Login / Signup Form | 输入框（账号、密码）+ 按钮 + 校验提示 | 身份认证入口 |
|  | 步骤条 / 向导表单 | Stepper / Wizard Form | 多步骤表单 + 进度条 + 导航按钮 | 分步骤完成复杂操作（支付流程） |
|  | 对话框表单 | Modal Form | 弹窗 + 表单控件 | 在弹窗中提交数据（修改资料） |
| **2. 信息检索与筛选（Search & Filter）** | 搜索栏 | Search Bar | 输入框 + 搜索按钮/图标 + 建议下拉 | 搜索功能入口 |
|  | 过滤器 / 筛选面板 | Filter Panel | 复选框 / 下拉选择 + 确认按钮 | 数据筛选（电商、后台管理） |
| **3. 内容展示与推荐（Content Display & Recommendation）** | 轮播图 / 轮播Banner | Banner Carousel | 图片/卡片 + 自动切换 + 导航箭头 + 指示点 | 首页顶部广告或活动推广 |
|  | 轮播卡片 | Card Carousel | 卡片列表 + 自动/手动切换 + 指示点 | 推荐内容展示（商品、文章、视频） |
|  | 横滑卡片 | Horizontal Scroll Cards | 横向滑动的卡片集合 | 推荐项、专题入口 |
|  | 瓷片区 | Tile Area / Tile Grid | 矩形/正方形卡片网格 + 图标/图片/文字/按钮 | 快速导航（功能入口）、信息概览（新闻/商品列表） |
| **4. 数据管理与操作（Data Management & Operation）** | 可编辑表格 | Editable Table / Data Grid | 表格 + 输入控件（单元格内可编辑） | 数据批量录入与修改 |
|  | 树形数据表格 | Tree Table / Hierarchical Grid | 可展开/折叠的层级表格 + 行操作按钮 | 展示和管理层级数据（文件系统、组织架构） |
|  | 批量操作面板 | Bulk Action Panel | 多选框 + 操作按钮组 + 结果反馈 | 批量处理数据（删除、标记、导出） |
| **5. 功能面板（Functional Panels）** | 消息通知中心 | Notification Center | 通知列表 + Tab分类 + 操作按钮 | 管理消息与提醒 |
|  | 侧边抽屉面板 | Drawer Panel | 抽屉组件 + 列表/表单 | 辅助功能入口（购物车、筛选条件） |


## 