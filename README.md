# christmas-tree-v17.6

可交互的 3D 粒子圣诞树，单文件 HTML，零依赖，双击即可离线打开。

## 在线预览

开启 GitHub Pages 后访问：`https://<你的用户名>.github.io/christmas-tree-v17.6/`

## 特性

- 约 6 万粒子构成螺旋树体，光点自树底向上爬升逐段点亮，到顶后点亮五角星并循环
- 粒子点阵文字 `Merry Christmas` 与署名
- 交互：拖拽旋转（带惯性）、滚轮 / 双指缩放、双击暂停、5 套配色切换、飘雪开关、重置视角
- 宽屏与窄屏自适应，移动端按钮 2×2 排布

## 使用

```text
直接用浏览器打开 index.html
```

或本地起一个静态服务：

```powershell
python -m http.server 8000
```

## 说明

`index.html` 为构建产物，全部代码与粒子数据内嵌，无需联网。
