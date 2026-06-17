# 西南房车出租网站 | Southwest RV Rental Website

> 专注重庆、四川、云南、贵州、广西、广东六省区房车租赁  
> RV Rental across Southwest China

## 🌍 Languages | 语言

本项目支持**中文**和**English**双语，可通过页面右上角切换。

---

## 📁 项目结构

```
rv-rental-website/
├── index.html          # 主网站（单页应用，中英双语）
├── manifest.json       # PWA清单文件（可添加到手机桌面）
├── sw.js               # Service Worker（PWA离线缓存）
├── WEEKLY_UPDATE.md    # 每周更新日志
└── README.md           # 项目说明
```

---

## 🚀 快速开始

### 本地预览

**方式一：直接打开**
```bash
# 直接在浏览器打开 index.html
```

**方式二：本地服务器**
```bash
cd rv-rental-website
npx serve .
# 或
python -m http.server 8000
```

---

## 📱 安装为手机APP（PWA）

1. 在手机浏览器（Chrome/Safari）中打开网站
2. 点击「添加到主屏幕」或「Install」
3. 网站将以独立APP形式出现在手机桌面

---

## 🔧 每周自动更新

更新脚本位置：`../scripts/rv-website-weekly-update.sh`

### 更新流程
1. **每周一** 自动拉取微信公众号最新内容
2. 更新车型信息、价格
3. 更新路线推荐
4. 同步QQ群/微信最新公告
5. 生成更新日志 `WEEKLY_UPDATE.md`

### 手动触发更新
```bash
cd ../scripts
bash rv-website-weekly-update.sh
```

---

## 📞 联系方式

| 渠道 | 信息 |
|------|------|
| QQ群 | **200191168** |
| 微信 | **603660703**（备注"房车"优先通过）|
| 提车点 | 重庆市沙坪坝区双碑 |

---

## 🗺️ 覆盖区域

- 🏙️ 重庆 Chongqing
- 🏔️ 四川 Sichuan
- 🌸 云南 Yunnan
- ⛰️ 贵州 Guizhou
- 🏞️ 广西 Guangxi
- 🏖️ 广东 Guangdong

---

## 📌 微信公众号文章

https://mp.weixin.qq.com/s/8vZEEQez6LfkTxZvM7pa0w

---

## 🔄 版本历史

| 日期 | 版本 | 更新内容 |
|------|------|---------|
| 2026-06-17 | v1.0 | 初版上线，支持中英双语、PWA |

---

*把家开上路，风景自己会来找你 🚐*
