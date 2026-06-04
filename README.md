# 🎮 坦克大战 (Tank Battle)

一个用纯 HTML/CSS/JavaScript 编写的双人坦克对战游戏，使用 Canvas 渲染。

## 🎯 游戏玩法

- **双人对战**：两名玩家在同一键盘上对战
- **地图**：包含可破坏的砖墙和不可破坏的钢墙
- **道具**：生命恢复 ❤️ 和加速 ⚡ 道具随机刷新
- **胜利条件**：率先获得 **10 次击杀** 的玩家获胜

## 🎹 操作方式

| 操作 | 玩家 1 🔴 | 玩家 2 🔵 |
|------|----------|----------|
| 移动 | `W` `A` `S` `D` | `↑` `←` `↓` `→` |
| 射击 | `F` | `/` |
| 重新开始 | `R` | `R` |

## 🚀 运行方式

直接在浏览器中打开 `index.html` 即可开始游戏。

```bash
# 或者使用任意 HTTP 服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 🎨 游戏特性

- Canvas 渲染，流畅 60fps 动画
- 粒子爆炸特效
- 无敌时间（重生后短暂保护）
- 砖墙可被子弹摧毁
- 子弹拖尾效果
- 坦克履带动画
- 生命值显示

## 📂 项目结构

```
tank-battle/
├── index.html    # 游戏主文件（包含 HTML/CSS/JS）
└── README.md     # 项目说明
```

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- 纯 CSS3 样式

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
