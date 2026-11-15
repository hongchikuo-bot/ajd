# 📱 手機添加 CI Workflow（2 分鐘完成）

## ✅ 已完成的部分

- [x] 本地環境所有驗證通過
- [x] CI workflow 文件已準備好
- [x] 測試腳本都正常運作

唯一缺少的是在 **GitHub** 上的設定。

---

## 🎯 需要做的：一筆手動提交

### 步驟 1️⃣：打開 GitHub

網址（直接複製貼上）：
```
https://github.com/hongchikuo-bot/ajd/edit/main/.github/workflows/ci.yml
```

### 步驟 2️⃣：清空編輯器

- 網頁會自動打开 ci.yml 編輯器
- **全部刪除**現有內容（包括空白行）
- 確保是空的

### 步驟 3️⃣：複製貼上

執行以下命令（由 agent 完成）來取得完整內容：
```bash
cat /Users/macmima1234/root/ajd/.github/workflows/ci_copy_for_mobile.yml
```

**全部複製**，然後貼到 GitHub 編輯器。

### 步驟 4️⃣：提交

- ✅ Keep revisions when committing（勾選）
- Message: `Add CI workflow for automated validation`
- 直接 Commit to main branch
- 點擊 **Commit changes**

---

## 🎉 完成標誌

GitHub Actions 會自動運行。3-5 分鐘後看「Actions」頁：

```
All 6 jobs passed ✅
```

完成！之後所有推送到 main 都會自動觸發這些檢查。

---

## 🧪 CI 測試項目

| Job | 測什麼 |
|-----|--------|
| syntax | Shell/Python 語法檢查 |
| adapter-tests | Adapter 層功能驗證 |
| clean-install | 潔淨安裝流程 |
| privacy-scan | 防私人資料外洩 |
| required-files | 必需文件檢查 |
| forbidden-files | 禁止文件檢查 |

---

## 📋 技術細節（給開發者）

CI workflow 包含 6 個 jobs：

1. **syntax** - 語法檢查
2. **adapter-tests** - Adapter 測試
3. **clean-install** - 潔淨安裝驗證
4. **privacy-scan** - 隱私掃描
5. **required-files** - 必需檔案檢查
6. **forbidden-files** - 禁止檔案檢查

所有 jobs 都設計為失敗時清楚顯示錯誤原因。

---

## 🔗 相關文件

- `ci_copy_for_mobile.yml` - 準備好的 CI YAML
- `ADD_CI_WORKFLOW.md` - 英文版手冊
- `PROGRESS.md` - 專案進度記錄
