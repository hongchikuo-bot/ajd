# GitHub Release 手機操作步驟（給 kk 用）

## 步驟 1：觸發 CI Workflow（約 3-5 分鐘）
打開這個連結 → 點擊右上角 **"Run workflow"** → 確認 branch 是 `main` → 點綠色 **"Run workflow"** 按鈕
→ https://github.com/hongchikuo-bot/ajd/actions/workflows/ci.yml

等 6 個 jobs 全部變綠燈 ✅

---

## 步驟 2：建立 Release v0.5.1（約 1 分鐘）
1. 打開 https://github.com/hongchikuo-bot/ajd/releases
2. 點擊 **"Draft a new release"**
3. **Tag version**：輸入 `v0.5.1` → 選擇 **"Create new tag: v0.5.1 on publish"**
4. **Release title**：`AJD v0.5.1 - AI agents job dashboard`
5. **Description**：可留空或貼上 CHANGELOG 重點
6. **Attach binaries**：拖曳上傳 `~/root/ajd_release_v1.zip`（或點選上傳檔案）
7. 點擊綠色 **"Publish release"**

---

## 驗證 Release 成功
Release 頁面應顯示：
- Tag: `v0.5.1`
- Assets: `ajd_release_v1.zip` (約 200KB+)
- Commit: 指向 main branch 最新

---

完成後回來跟 agent 說「Release 發布完成」，我會再跑一次完整驗證。
