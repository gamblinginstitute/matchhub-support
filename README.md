# MatchHub 支援網站

這是 MatchHub App 的客戶支援網站，用於 App Store 審核所需的 Support URL。

## 網站結構

- `index.html` - 主支援頁面（FAQ、聯絡方式、訂閱資訊）
- `privacy.html` - 私隱政策
- `terms.html` - 服務條款
- `CNAME` - 自定義域名配置

## 部署到 GitHub Pages

1. 在 GitHub 創建新倉庫（例如：`matchhub-support`）
2. 上傳所有文件
3. 前往倉庫 Settings > Pages
4. Source 選擇 `main` branch
5. 等待部署完成

## 設置子域名 (matchhub.outech.pro)

在你的 DNS 管理後台添加 CNAME 記錄：

| 類型 | 名稱 | 目標 |
|------|------|------|
| CNAME | matchhub | `<你的GitHub用戶名>.github.io` |

## App Store Connect 設置

完成部署後，在 App Store Connect 更新：
- Support URL: `https://matchhub.outech.pro`
- Privacy Policy URL: `https://matchhub.outech.pro/privacy.html`
