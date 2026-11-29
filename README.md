# pairwise-lattice-window

## 领域

游戏、图形与多媒体

## 主题

窗棂镂空的阴影裁剪与覆盖率保持

## 说明

阴影按同一 alpha 裁剪、深度按 alpha 分离队列、mip 按覆盖率保持。

初始状态下 `graphics/lattice.py` 中所有函数抛出 `NotImplementedError`，测试全部失败。
修复实现后运行：

```bash
python -m pytest -q
```

期望全部通过。
