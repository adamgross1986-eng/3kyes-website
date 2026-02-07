# 3Kyes Capital 網站部署指南

## 網站概述

這是一個專業的香港資產管理公司網站，採用黑白簡約設計風格，適合機構客戶和合格投資者。

## 文件結構

```
3kyes-website/
├── index.html      # 主頁面
├── styles.css      # 樣式表
├── script.js       # JavaScript
├── favicon.svg     # 網站圖標（簡化魚形 LOGO）
└── README.md       # 本說明文件
```

## 本地預覽

在部署之前，您可以在本地預覽網站：

```bash
cd ~/3kyes-website
python3 -m http.server 8080
```

然後訪問 http://localhost:8080

## GoDaddy 部署步驟

### 方法一：使用 GoDaddy 內置主機（推薦）

如果您已購買 GoDaddy 主機服務：

1. **登入 GoDaddy 帳戶**
   - 訪問 https://www.godaddy.com
   - 登入您的帳戶

2. **進入主機管理**
   - 點擊 "My Products"
   - 找到您的主機服務，點擊 "Manage"

3. **上傳網站文件**
   - 使用 File Manager（文件管理器）
   - 導航到 `public_html` 目錄
   - 上傳所有網站文件（index.html, styles.css, script.js, favicon.svg）
   - 確保 index.html 在 public_html 根目錄

4. **配置域名**
   - 在 GoDaddy 主機設定中
   - 將 3kyes.com 指向此主機
   - 通常主機會自動配置

### 方法二：使用外部託管（如 Vercel / Netlify）+ GoDaddy DNS

這是更現代且免費的方式：

#### 步驟 1：部署到 Vercel（推薦）

```bash
# 安裝 Vercel CLI
npm install -g vercel

# 進入網站目錄
cd ~/3kyes-website

# 部署
vercel

# 按提示操作，會獲得一個 xxx.vercel.app 的網址
```

#### 步驟 2：在 GoDaddy 配置 DNS

1. **登入 GoDaddy**
   - 訪問 https://dcc.godaddy.com/domains
   - 找到 3kyes.com，點擊 "DNS"

2. **添加 CNAME 記錄**
   
   | 類型 | 名稱 | 值 | TTL |
   |------|------|-----|-----|
   | CNAME | www | cname.vercel-dns.com | 1小時 |
   | A | @ | 76.76.21.21 | 1小時 |

3. **添加 Vercel 驗證記錄**
   - 在 Vercel Dashboard 添加自定義域名 3kyes.com
   - 按 Vercel 提示添加驗證 TXT 記錄

#### 步驟 3：在 Vercel 添加域名

1. 進入 Vercel Dashboard → 項目設定 → Domains
2. 添加 `3kyes.com` 和 `www.3kyes.com`
3. 等待 DNS 生效（通常 10 分鐘到 48 小時）

### 方法三：使用 GitHub Pages（免費）

1. **創建 GitHub 倉庫**
   ```bash
   cd ~/3kyes-website
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/3kyes-website.git
   git push -u origin main
   ```

2. **啟用 GitHub Pages**
   - 進入倉庫設定 → Pages
   - Source 選擇 "main" 分支
   - 保存

3. **配置自定義域名**
   - 在 GitHub Pages 設定中添加 `3kyes.com`
   - 創建 CNAME 文件：`echo "3kyes.com" > CNAME`

4. **在 GoDaddy 配置 DNS**
   
   | 類型 | 名稱 | 值 |
   |------|------|-----|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | YOUR_USERNAME.github.io |

## SSL 證書（HTTPS）

- **Vercel / Netlify**：自動配置免費 SSL
- **GitHub Pages**：自動配置免費 SSL
- **GoDaddy 主機**：可能需要額外購買或使用 Let's Encrypt

## DNS 生效時間

DNS 變更通常需要 10 分鐘到 48 小時生效。您可以使用以下工具檢查：
- https://dnschecker.org
- https://www.whatsmydns.net

## 後續維護

### 更新網站內容

1. 編輯本地文件
2. 重新上傳/推送到託管平台
3. 清除瀏覽器緩存查看更新

### 需要修改的內容

網站目前使用佔位符，您需要更新：

1. **聯繫信息** (index.html)
   - 電話號碼：搜索 `+852 3XXX XXXX`
   - 地址：搜索 `香港中環金融街8號`
   - 郵箱：`contact@3kyes.com`

2. **團隊成員** 
   - 添加真實的團隊照片和簡介

3. **統計數據**
   - 管理資產規模
   - 客戶數量等

4. **法律文件**
   - 私隱政策
   - 使用條款
   - 免責聲明

## 技術支持

如有問題，請聯繫開發者或參考：
- GoDaddy 幫助中心：https://hk.godaddy.com/help
- Vercel 文檔：https://vercel.com/docs
- GitHub Pages 文檔：https://docs.github.com/pages
