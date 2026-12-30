# TodoForce 交互动效 · 给 Trae 的实现提示词

整段复制下方代码框发给 Trae，无需上传附件。

```text
# 角色与目标
你是精通 Jetpack Compose 交互动效的 Android 工程师。请在 TodoForce 现有代码上实现三段转场动效和三个控件微动效。本提示词即完整规格，不依赖任何附件；下方参考仓库为可选补充。

【参考仓库（如 Trae 可访问外链，请优先读取）】
https://github.com/WFY-1-BYO/TodoForce-motion-reference
- PROMPT_FOR_TRAE.md：本提示词的副本
- motion-lab.html：可交互原型，唯一事实源，含完整弹簧引擎、状态机、手势与降级逻辑
- motion-demo.gif：三段转场连续演示
- frames/tf-0…tf-8.png：9 张关键帧
- 转场与工作台规格.md：实测参数与验收口径（平板工作台章节与本轮无关，忽略）
- reference-video/Screenrecording_20261230_215237.mp4：原始录屏，仅核对节奏
若无法访问该仓库，下方正文已包含全部参数、渲染公式与验收标准，直接按正文实现即可。

【最重要的边界】
1. 「不背单词」只是动效手法参考，绝对不要复制它的界面、配色、Tab 结构、词书页或个人主页。
2. 保持 TodoForce 现有 UI 与布局完全不变：用现有 Color.kt（Cream #F7F5F1 / CardWhite #FFFFFF / Ink #2B2B2B / InkSoft #8A8A8A / Teal #6E8B8C / Coral #D98C7A / LineSoft #E7E3DC / ChipBg #F1EEE8）、SoftCard 16dp 圆角 + 1dp 边框、WeekStrip 周条、底部 4 Tab（今日/日历/倒计时/设置）、全屏导入页、深色倒计时页、倒数日圆形徽章。只增加交互动效，不做视觉改版、不做平板工作台改版。
3. 先可靠性、后视觉。动效不得影响 Alarm/PendingIntent 注册、强提醒触发、前台服务、Room 写入。动效参数不得进入闹钟注册与数据库写入路径。
4. 本轮只实现动效层，不新增业务功能、不调整页面结构。

【项目事实】
Kotlin 2.0 + Jetpack Compose + Room + DataStore，minSdk 29，targetSdk 34，包名 com.todoforce.app，重点适配 Lenovo Y900 13 寸平板、vivo S7 手机。现有 163 项单测通过，必须保持全绿。

【统一弹簧模型】
与 iOS spring 同一物理模型，可直接迁移到 androidx.compose.animation.core.spring(dampingRatio, stiffness)：
    c = 2 * z * sqrt(k)
    v += (-k * (x - target) - c * v) * dt
    x += v * dt
三段转场共用一个 Animatable<Float> 状态机，进度语义统一：1 = 未展开，0 = 完全铺满。中途改目标时只改 target 与初速度 v，绝不重置 x，保证可中断、不重播。

═══════════════════════════════
【转场 1 · 底部 4 Tab = 抽纸上推】
入口：AppRoot.kt 的 Tab.TODAY / CALENDAR / FOCUS / SETTINGS 选择；手机底部 NavigationBar、平板 NavRail。
参数：spring(dampingRatio=1.0f, stiffness=560f)，实测 ≈348ms。
渲染（p = 进度，H = 屏高）：
    newPage.transform = translate3d(0, p * H, 0)     // 顶部 22dp 圆角 + 向上柔和投影
    scrim.opacity     = 0.12 * (1 - p)               // 旧页纵向位移严格为 0，只压暗 12%
手势：任意位置下拉跟手；松手判定 p > 0.26 或 速度 > 0.35/s 则关闭，否则弹回；松手速度作为弹簧初速度（快甩与慢放手感不同源）。
中断：动画中途点别的 Tab，只改目标值与初速度，内容做 110ms 交叉淡化；不重播、不叠层、不黑屏。
注意：提交后必须同步「当前已提交 Tab」，否则从「日历」点回「今日」会退化为下拉收回而不是上推。

═══════════════════════════════
【转场 2 · 倒数日圆徽章 = 翻转放大】
入口：TodayScreen.kt 倒数日卡片左侧圆形徽章「生 / 念 / 倒」→ 倒数日详情页。
参数：spring(dampingRatio=0.8f, stiffness=320f)，实测 ≈411ms。
渲染（m = 进度，A0 = 起点圆心/左上角，A1 = 详情页大圆位置，W/H = 屏宽屏高）：
    x = A0.x + (A1.x - A0.x) * m
    y = A0.y + (A1.y - A0.y) * m
    scale    = 1 + (96/34 - 1) * m                    // 34dp → 96dp 连续放大
    rotationY = 180 + 180 * m                          // 背面 → 正面
    flipPage.opacity = clamp((m - 0.08) / 0.55, 0, 1) // 背景页淡入
    dim.opacity      = 0.16 * clamp(m, 0, 1)          // 背景轻微压暗
    srcCircle.alpha  = m > 0.04 ? 0 : 1               // 起点隐藏，飞行层接管
    dstCircle.alpha  = m > 0.97 ? 1 : 0               // 落位后交还大圆
返回：反向 spring 收回，可逆。
实现：共享元素 / 飞行层，只动 translationX/Y、scale、rotationY、alpha；起终点坐标由布局坐标实时计算，不在动画路径上改布局尺寸。
请把起点抽象成可配置的圆形节点参数：现有 TodoForce 没有头像和个人主页，所以起点是倒数日徽章；后续若加个人中心头像，只换起点，动画代码不改。

═══════════════════════════════
【转场 3 · 导入页 = 右侧推入】
入口：TodayScreen.kt 右上角「导入」→ AppRoot.kt 现有 showImport 全屏批量导入页。
参数：spring(dampingRatio=1.0f, stiffness=650f)，实测 ≈330ms（≈ cubic-bezier(0.32, 0.72, 0, 1)）。
渲染（q = 进度，W = 屏宽）：
    importPage.transform = translate3d(q * W, 0, 0)
    basePage.transform   = translate3d(-0.083 * W * (1 - q), 0, 0)  // 旧页左移 8.3% 屏宽
    scrim.opacity        = 0.12 * (1 - q)
手势：左缘 26dp 热区右滑跟手返回；松手判定 q > 0.34 或 速度 > 0.35/s 则关闭，否则弹回；「← 返回」反向右滑退出。

═══════════════════════════════
【三个现有控件微动效】
- 勾选完成：150ms，勾选框填充 + 标题置灰 + 计数更新
- 删除待办：180ms 右滑淡出后再从数据源移除
- 「展开日历 / 收起日历」：180ms 高度展开/收起，按钮文案同步切换

【性能与实现红线】
- 只动画 transform 与 opacity：Modifier.graphicsLayer { translationX / translationY / scaleX / scaleY / rotationY / alpha }；禁止 width/height/padding/offset 布局动画，禁止 blur 与着色器背景，保证 60fps。
- 转场容器保持单层 graphicsLayer，内容只在提交那一刻切换，避免重组风暴。
- 禁止长 stagger 入场、粒子、视差滚动、无限呼吸动效。

【降级策略 · 必须实现，只能降不能删】
判定条件取或：PowerManager.isPowerSaveMode、ActivityManager.isLowRamDevice、Settings.Global.ANIMATOR_DURATION_SCALE == 0、应用内「减少动效」开关。
命中后统一走 LocalMotionSpec 降级：约 150ms 纯淡入（spring(1.0f, 4200f) 实测 163ms），取消 3D 翻转（rotationY = 0）、取消旧页位移与压暗、禁用手势跟手、改为点击返回。状态变化仍清晰可见。

【建议的工程结构】
- 新增 LocalMotionSpec（CompositionLocal）统一提供标准/降级两套参数与开关判定
- 新增统一转场状态机（Animatable<Float> + spring + 初速度传递），复用抽纸与右推两套 SpringSpec，避免各页面各写一套
- 手势用 pointerInput + detectVerticalDragGestures / detectHorizontalDragGestures + VelocityTracker
- 共享圆转场封装为可复用组件，起点圆形节点作为参数传入
- 不要改 AlarmScheduler / BootReceiver / 数据库层

【验收标准 · 逐条自测并给出结果】
1. 三段转场时长落在 300–420ms 区间；只动 transform/opacity，无布局抖动
2. 底部 4 Tab 任意互切均为抽纸上推；中途快速连点不重播、不叠层、不黑屏
3. 下拉收回与左缘右滑返回可跟手，快甩与慢放手感不同，松手可弹回或关闭
4. 倒数日徽章翻转放大无跳变，返回可逆
5. 省电模式 / isLowRamDevice / 系统动画缩放 0 / 应用内开关四种情况均走 150ms 纯淡入
6. 现有 UI 配色、卡片、周条、4 Tab、导入页、倒计时页结构与改动前逐屏一致
7. 现有 163 项单测全部通过；新增转场单测；强提醒到点正常响，无漏响

【输出要求】
先列出你打算改动/新增的文件清单与状态机设计，再实现；完成后按上面 7 条验收标准逐条给出实测结果与截图/GIF。若某项无法验证，明确说明原因，不要假定通过。
```
