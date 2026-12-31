# Expressive interaction: return the pearl

Starting request: “给开发者写一份「把珍珠还给她」的网页滑块验证码原型提示词。用《戴珍珠耳环的少女》，从白色胶囊展开，拖动时厚涂笔触归位，成功时蓝金颜料破框。要有声音，能调手感。”

The missing earring gives the gesture a destination. A shrinking shadow shows how close the pearl is; the original painted earring must not give away the result. Opening upward keeps the first press useful. The timing, input policy, and styling below are design choices for this example, not measurements of an existing interaction.

## Example prompt

```text
交付可运行的本地网页原型「把珍珠还给她」。用户拖动一颗珍珠，把它送回维米尔画中少女的耳垂，同时让零散的颜料重新组成画面。「验证通过」只表示本轮演示完成，不接入真实人机验证。

静止画面
暖米白底上居中放一条白色胶囊。左端嵌一颗银白珍珠，表面有窄亮的高光和柔和的环境反射。中间写「拖动珍珠，完成验证」，右端散落宝蓝、米白和暖金色颜料。右上角保留静音按钮。

使用来源和使用许可可核实的高清画作。先修补底图原有耳环和相关亮斑，保留耳垂轮廓。将原耳环中心记为原图左上角起算、向右向下的归一化坐标，按实际画面缩放和裁切映射到屏幕。移动的珍珠最终留在这里。素材不可用时显示可操作的定位示意图，标明无法验收原画落点与融合效果。

按下即展开
按下珍珠就捕获指针，轻响一次短和弦。建议用 0.6 秒让胶囊向上长成白卡，下沿和滑轨行程保持不变；初始布局为上方画面留足空间。露出标题「把珍珠还给她」和画作，右端色点散开成为画面上的厚涂笔触。珍珠从指下升到画面左侧，原位露出白色圆形滑块和蓝箭头。

按住即可接着拖，不必等展开结束。展开只改变容器和珍珠的起飞位置，横向位移从首次按下算起。若拖动先于展开，按当前进度将起飞位置沿弧线映射到当前画面中的耳环中心；到终点时完成展开并落位。轻点松开则展开待命，滑轨显示「向右滑动」。

拖动与松手
滑块进度 p 为接手时的进度加上横向位移除以可用行程，限制在 0 到 1。滑块直接跟手。用同一个 p 让每笔颜料从固定的散乱位置转回原处，厚边高光随压平消退，露出清晰底图。珍珠沿弧线飞向耳垂，前段投影宽而淡，接近耳垂时收紧、加深。展开结束后，停手时这三处都停住，反拖时一起退回。

建议手动每跨过 5% 轻响一格，正反向都响；快速跨多格合并为一次，不补播。未到终点松手或指针被取消，保持卡片展开，让 p 弹回零，回弹不响。回弹途中按住滑块就停在当前值，从这里继续拖。

落位与再试
首次手动到达 100% 就锁定落点，标题换成绿色勾和「验证通过」，轨道填满宝蓝，箭头换成勾。用一声清脆的「叮」代替最后一格。先让人看清珍珠贴合，再让蓝金颜料从画作两侧越过卡片边缘，停在不挡脸和操作的位置轻微漂浮。画作仍裁在画框内。

建议保持 4.5 秒后收回胶囊，也可点「再试一次」立即收回。停止本轮计时和声效，重置进度。若焦点在收起的内容内，送回胶囊按钮。

输入与调校
支持鼠标和触摸。键盘激活胶囊后聚焦有可见焦点和可读进度的滑块，左右键每次调整 5%，松键保留进度；完成后宣告结果并聚焦「再试一次」。首次用户操作后才启用声音，静音不影响操作。减少动态效果时直接展开，以透明度表现复原和落位，省去飞散、漂浮和弹跳。若立体渲染不可用，保留同一进度控制的平面图层与落位反馈。

把图源、耳环坐标、回弹刚度与阻尼集中在代码里。换图后重新校准落点；调回弹时看它能否迅速停稳且随时可被接住。

不要做
不要让原画和移动图层同时出现两颗珍珠，不要用自动播放代替拖动，也不要让庆祝碎片挡住耳垂。

验收
按住就拖，展开途中松手，确认卡片展开且进度归零。再拖到一半停住，反拖后以不同速度回到一半，比较同一笔颜料、珍珠和投影。松手再接住，确认无跳位或补响。窄屏下检查唯一的珍珠是否仍落在耳垂。成功后立即重开，等过上一轮的收回时刻，新一轮应保持可操作。
```

## What to carry over

Follow one contact across the change of controls. Separate what depends on current position from what fires on crossing a boundary. Check both the original image and the moving layer at the moment they meet. The painting, sound, timed reset, and celebration belong to this request; the same reasoning can lead to a silent, immediate response elsewhere.
