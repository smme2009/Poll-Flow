# Poll-Flow

## 開發

需要 Node.js 24 以上。

```sh
npm ci
npm run dev
```

建置使用 `npm run build`。

## AI 設定

clone 或開新 worktree 後，先安裝依賴並產生 AI 工具設定檔：

```sh
npm ci
npx rulesync generate
```

規則與 skills 請修改 `.rulesync/`，不要直接改產生的檔案。
共用內容來自 [AI-Agent-Kit](https://github.com/smme2009/AI-Agent-Kit) `v0.6.3`。
