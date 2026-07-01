# work-safety-huatong

安全管理系统前端项目

## 技术栈

- Vue 3 (Composition API / &lt;script setup&gt;)
- Vite 6
- Element Plus
- TypeScript
- SCSS

## 快速开始

### 环境要求

- Node.js >= 18.0.0
- Yarn >= 1.22.0

### 安装依赖

```bash
yarn install
```

### 启动开发服务器

```bash
yarn dev
```

访问 http://localhost:5173

### 构建生产版本

```bash
yarn build
```

### 预览生产版本

```bash
yarn preview
```

## Element Plus 引入方式

### 全局引入（当前配置）

在 `src/main.ts` 中：

```typescript
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

app.use(ElementPlus)
```

### 按需引入（推荐）

安装插件：

```bash
yarn add -D unplugin-vue-components unplugin-auto-import
```

配置 `vite.config.ts`：

```typescript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      resolvers: [ElementPlusResolver()]
    }),
    Components({
      resolvers: [ElementPlusResolver()]
    })
  ]
})
```

移除 `src/main.ts` 中的全局引入，组件会自动按需引入。

## 项目结构

```
├── public/           # 静态资源
├── src/
│   ├── components/   # 公共组件
│   ├── App.vue       # 根组件
│   ├── main.ts       # 入口文件
│   └── style.scss    # 全局样式
├── .env.development  # 开发环境变量
├── .env.production   # 生产环境变量
├── index.html        # HTML模板
├── package.json      # 依赖配置
├── tsconfig.json     # TypeScript配置
├── vite.config.ts    # Vite配置
└── README.md         # 项目说明
```

## 环境变量

| 变量名 | 说明 | 默认值 |
|--------|------|--------|
| VITE_APP_TITLE | 应用标题 | work-safety-huatong |
| VITE_APP_ENV | 运行环境 | development/production |
| VITE_APP_API_URL | API地址 | http://localhost:8080 |