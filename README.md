# Vue + TypeScript + Tailwind CSS + Pinia 專案

這是一個使用 Vue 3、TypeScript、Tailwind CSS 和 Pinia 建立的基本專案模板。

## 技術棧

- **Vue 3** - 漸進式 JavaScript 框架
- **TypeScript** - 型別安全的 JavaScript
- **Tailwind CSS** - 實用優先的 CSS 框架
- **Pinia** - Vue 的狀態管理庫
- **Vite** - 下一代前端建置工具

## 開始使用

### 安裝依賴

```bash
npm install
```

### 開發模式

```bash
npm run dev
```

### 建置生產版本

```bash
npm run build
```

### 預覽生產版本

```bash
npm run preview
```

## 專案結構

```
my-vue-project/
├── src/
│   ├── components/      # Vue 組件
│   │   ├── Counter.vue
│   │   └── UserInfo.vue
│   ├── stores/          # Pinia stores
│   │   ├── counter.ts
│   │   └── user.ts
│   ├── App.vue          # 根組件
│   ├── main.ts          # 應用程式入口
│   └── style.css        # 全域樣式
├── index.html           # HTML 模板
├── package.json         # 專案配置
├── tsconfig.json        # TypeScript 配置
├── vite.config.ts       # Vite 配置
├── tailwind.config.js   # Tailwind CSS 配置
└── postcss.config.js    # PostCSS 配置
```

## 功能範例

專案包含兩個範例組件，展示如何使用 Pinia：

1. **Counter** - 計數器範例，展示基本的狀態管理
2. **UserInfo** - 用戶資訊範例，展示更複雜的狀態管理

## 開發建議

- 組件放在 `src/components/` 目錄
- Store 放在 `src/stores/` 目錄
- 使用 `@/` 別名來引用 `src/` 目錄下的檔案

