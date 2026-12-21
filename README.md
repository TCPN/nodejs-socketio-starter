# 投票 RPG 遊戲伺服器

## 開發
```
pnpm install
cd client && pnpm install && cd ..
pnpm dev          # Vite middleware 模式，前端改動即時生效
```

## 正式執行
```
pnpm install
pnpm build        # 產生 client/dist
pnpm start        # NODE_ENV=production，直接提供打包好的前端
```
可用 `PORT` 環境變數指定埠號（預設 3000）。
