# 🔷 Core Shifter | 核心变形器

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-r160-black?style=for-the-badge&logo=three.js" alt="Three.js"/>
  <img src="https://img.shields.io/badge/MediaPipe-Hands-4285F4?style=for-the-badge&logo=google" alt="MediaPipe"/>
  <img src="https://img.shields.io/badge/Geometries-5_Types-ff0055?style=for-the-badge" alt="5 Geometries"/>
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License"/>
</p>

<p align="center">
  <strong>🖐️ 用手势控制几何体形态变换</strong><br/>
  5 种几何体 · 实时变形 · 手势识别 · 霓虹发光
</p>

<p align="center">
  ⚡ <strong>张开手爆发变形 | 握拳压缩变形 | 指尖牵引表面</strong>
</p>


## ✨ 效果预览

### 🎬 几何体形态

| 编号 | 形态 | 描述 |
|------|------|------|
| 🟦 **0** | CUBE MATRIX | 立方体矩阵 (10×10×10 细分) |
| 🔶 **1** | OCTAHEDRON | 八面体 (4 级细分) |
| ⬡ **2** | DODECAHEDRON | 十二面体 (2 级细分) |
| 🔮 **3** | ICOSAHEDRON | 二十面体 (6 级细分) |
| 🌀 **4** | TORUS KNOT | 环面纽结 (120×20 分段) |

### 🎮 手势控制

| 手势 | 名称 | 效果 |
|------|------|------|
| 🖐️ **张开手** | EXPLODE | 核心放大 + **随机切换几何体** + 随机换色 |
| ✊ **握拳** | COMPRESS | 核心缩小 + **随机切换几何体** + 随机换色 |
| ☝️ **伸出食指** | DISTORT | 食指位置产生磁力尖刺变形 |
| 🚫 **无手** | SCANNING | 恢复中性状态 |

### 🎨 霓虹色板

```javascript
const NEON_PALETTE = [
    0x00f3ff,  // 青色 Cyan
    0xff0055,  // 品红 Magenta  
    0xccff00,  // 荧光绿 Lime
    0xaa00ff,  // 紫色 Purple
    0xffaa00,  // 橙色 Orange
    0x00ffaa   // 青绿 Teal
];
```


## 🚀 快速开始

### 环境要求

- 现代浏览器（Chrome 80+ / Firefox 75+ / Edge 80+）
- 摄像头（用于手势识别）
- 本地服务器（ES6 Module 安全要求）

### 方式一：本地服务器（必须）

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .

# VS Code
使用 Live Server 插件
```

访问 `http://localhost:8080`

### 方式二：在线体验
```bash
本项目右边栏处有在线体验链接
```

### 使用步骤

1. 打开页面，看到 "CORE SHIFTER" 标题
2. 点击 **"INITIALIZE SYSTEM"** 按钮
3. 允许摄像头权限
4. 张开手/握拳 → 观察几何体变形切换！


## 🛠️ 技术实现

### 核心技术栈

- **Three.js r160** - 3D 渲染引擎
- **MediaPipe Hands** - Google AI 手势识别
- **UnrealBloomPass** - 后处理泛光效果
- **BufferGeometry** - 高性能顶点操作

### 系统架构

```
┌─────────────────────────────────────────────────────────┐
│                    系统架构                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐     ┌──────────────────────────────┐ │
│  │   摄像头      │ ──► │     MediaPipe Hands          │ │
│  │   320×240    │     │     21 个手部关键点           │ │
│  └──────────────┘     └──────────────────────────────┘ │
│                                │                        │
│                                ▼                        │
│                    ┌──────────────────────┐             │
│                    │    手势分析引擎       │             │
│                    │                      │             │
│                    │  伸出手指计数 (0-4)  │             │
│                    │  0 = 握拳 (SHRINK)   │             │
│                    │  4 = 张开 (EXPAND)   │             │
│                    └──────────────────────┘             │
│                                │                        │
│           ┌────────────────────┼────────────────────┐   │
│           ▼                    ▼                    ▼   │
│    ┌────────────┐      ┌────────────┐      ┌──────────┐│
│    │ Geometry   │      │ Scale      │      │  Color   ││
│    │ 随机切换    │      │ 0.5 ~ 1.8  │      │ 随机霓虹 ││
│    └────────────┘      └────────────┘      └──────────┘│
│           │                                             │
│           ▼                                             │
│  ┌─────────────────────────────────────────────────┐   │
│  │              几何体生成器                        │   │
│  │                                                  │   │
│  │   0: BoxGeometry(3.5, 3.5, 3.5, 10, 10, 10)    │   │
│  │   1: OctahedronGeometry(2.8, 4)                │   │
│  │   2: DodecahedronGeometry(2.8, 2)              │   │
│  │   3: IcosahedronGeometry(2.8, 6)               │   │
│  │   4: TorusKnotGeometry(1.8, 0.6, 120, 20)      │   │
│  └─────────────────────────────────────────────────┘   │
│                                │                        │
│                                ▼                        │
│  ┌─────────────────────────────────────────────────┐   │
│  │              Three.js 渲染管线                   │   │
│  │                                                  │   │
│  │   外层核心 (Wireframe + Emissive)               │   │
│  │   内层幽灵 (2% 透明度)                          │   │
│  │   粒子系统 (3000 Points)                        │   │
│  │           ↓                                     │   │
│  │   EffectComposer → UnrealBloom → Output         │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 关键算法

#### 1. 几何体动态切换

```javascript
function updateCoreGeometry(forcedType = null) {
    // 随机选择几何体类型 (0-4)
    const typeIdx = Math.floor(Math.random() * 5);
    
    // 释放旧几何体内存
    if (sphere.geometry) sphere.geometry.dispose();
    if (innerSphere.geometry) innerSphere.geometry.dispose();
    
    // 创建新几何体
    sphere.geometry = getHighDetailGeometry(typeIdx, 1.0);
    innerSphere.geometry = getHighDetailGeometry(typeIdx, 0.8);
    
    // 更新顶点缓存（用于表面变形）
    cacheOriginalPositions();
}
```

#### 2. 高精度几何体生成

```javascript
function getHighDetailGeometry(type, scale = 1.0) {
    switch(type) {
        case 0: // 立方体 - 高细分网格
            return new THREE.BoxGeometry(3.5*scale, 3.5*scale, 3.5*scale, 10, 10, 10);
        case 1: // 八面体 - 4 级细分
            return new THREE.OctahedronGeometry(2.8*scale, 4);
        case 2: // 十二面体 - 2 级细分
            return new THREE.DodecahedronGeometry(2.8*scale, 2);
        case 3: // 二十面体 - 6 级细分
            return new THREE.IcosahedronGeometry(2.8*scale, 6);
        case 4: // 环面纽结 - 高分段
            return new THREE.TorusKnotGeometry(1.8*scale, 0.6*scale, 120, 20);
    }
}
```

#### 3. 表面磁力变形

```javascript
function updateSphereVertices() {
    const worldInteractPos = screenToWorld(interactionPoint);
    const radius = 3.5;
    const spikeHeight = 1.8;
    
    for (let i = 0; i < positions.count; i++) {
        const original = getOriginalVertex(i);
        const rotated = original.applyEuler(sphere.rotation);
        const distance = rotated.distanceTo(worldInteractPos);
        
        // 距离越近，拉伸越强（4 次方衰减）
        let pull = 0;
        if (distance < radius) {
            pull = Math.pow(1.0 - distance/radius, 4) * spikeHeight;
        }
        
        // 爆发状态时添加抖动
        if (targetScale > 1.4) {
            pull += Math.sin(time * 20 + i) * 0.1;
        }
        
        // 应用变形
        const finalScale = 1.0 + pull;
        positions.setXYZ(i, ox * finalScale, oy * finalScale, oz * finalScale);
    }
}
```

#### 4. 手势状态机

```javascript
function onHandResults(results) {
    // 计算伸出的手指数量
    let extended = 0;
    const tips = [8, 12, 16, 20];  // 指尖索引
    const pips = [6, 10, 14, 18];  // 指节索引
    
    tips.forEach((tipIdx, i) => {
        if (lm[tipIdx].y < lm[pips[i]].y) extended++;
    });
    
    // 状态切换时触发变形
    if (newState !== currentGestureState) {
        if (newState === 'SHRINK' || newState === 'EXPAND') {
            triggerRandomColor();
            updateCoreGeometry();  // 🔄 切换几何体！
        }
    }
}
```

## 🎨 配置参数

### 视觉配置

```javascript
const CONFIG = {
    colors: { 
        bg: 0x000000,           // 纯黑背景
        initialSphere: 0x00f3ff  // 初始颜色
    },
    bloom: { 
        strength: 1.0,   // 泛光强度（较低，保持清晰）
        radius: 0.3,     // 泛光半径
        threshold: 0.5   // 发光阈值
    }
};
```

### 几何体参数

| 几何体 | 尺寸 | 细分/分段 |
|--------|------|----------|
| Box | 3.5³ | 10×10×10 |
| Octahedron | r=2.8 | detail=4 |
| Dodecahedron | r=2.8 | detail=2 |
| Icosahedron | r=2.8 | detail=6 |
| TorusKnot | r=1.8, tube=0.6 | 120×20 |

### 变形参数

```javascript
const radius = 3.5;      // 磁力影响半径
const spikeHeight = 1.8; // 尖刺最大高度
```

## 📱 浏览器兼容性

| 浏览器 | 版本要求 | 支持情况 |
|--------|---------|---------|
| Chrome | 80+ | ✅ 完美支持 |
| Firefox | 75+ | ✅ 完美支持 |
| Safari | 14+ | ⚠️ WebGL 可能有差异 |
| Edge | 80+ | ✅ 完美支持 |

> ⚠️ 需要支持 WebGL、ES6 Modules、WebRTC

## 🔬 几何学知识

### 柏拉图立体

项目中使用的多面体都属于**柏拉图立体**（Platonic Solids）：

| 名称 | 面数 | 顶点 | 边 | 每面形状 |
|------|------|------|-----|---------|
| Tetrahedron | 4 | 4 | 6 | 三角形 |
| Cube | 6 | 8 | 12 | 正方形 |
| **Octahedron** | 8 | 6 | 12 | 三角形 |
| **Dodecahedron** | 12 | 20 | 30 | 五边形 |
| **Icosahedron** | 20 | 12 | 30 | 三角形 |

### 环面纽结

**Torus Knot** 是一种在环面上缠绕的数学曲线，参数方程：

```
x = (2 + cos(q·t)) · cos(p·t)
y = (2 + cos(q·t)) · sin(p·t)
z = sin(q·t)
```

默认参数 p=2, q=3 形成三叶结。

## 🌈 扩展想法

- [ ] 添加更多几何体（Tetrahedron、Cone、Cylinder）
- [ ] 支持几何体渐变过渡动画
- [ ] 添加双手识别（左手选形状，右手控大小）
- [ ] 添加音效反馈
- [ ] 支持自定义颜色主题
- [ ] 添加 AR 模式
- [ ] 导出 3D 模型文件

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

### 贡献流程
1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/NewFeature`)
3. 提交更改 (`git commit -m 'Add NewFeature'`)
4. 推送到分支 (`git push origin feature/NewFeature`)
5. 提交 Pull Request


## 🙏 致谢

- [Three.js](https://threejs.org/) - 3D 渲染引擎
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) - Google AI 手势识别
- [Platonic Solids](https://en.wikipedia.org/wiki/Platonic_solid) - 柏拉图立体数学基础

## 说明
- 代码和README皆由AI生成
- 更多作品：https://ai.feishu.cn/wiki/HBmvw8X75iA20Hk0gfZcUM21nab

---

<p align="center">
  Made with 🔷 and ⚡
</p>

<p align="center">
  如果觉得项目不错，请给个 ⭐ Star 支持一下！
</p>

<p align="center">
  <strong>// GEOMETRY SHIFT INITIATED //</strong>
</p>
