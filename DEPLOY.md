# 考古題平台部署文件

## 專案概述

**專案名稱：** 考古題練習平台
**技術架構：** Flask + SQLAlchemy + PostgreSQL
**預計部署平台：** PythonAnywhere (Hacker Plan $5/月)

---

## 使用需求

### 用戶規模
- **預計使用人數：** 40 人
- **使用模式：** 每人重複做 5 次所有題目
- **總考試次數估算：** 40 人 × 5 次 × 10 份考卷 = 2,000 筆記錄

### 資料量估算
- 考試記錄：約 2,000 筆
- 筆記資料：約 500-1,000 筆
- 收藏資料：約 200-500 筆
- **預估總資料量：** < 100 MB

### 功能需求
- [x] 使用者登入（帳號驗證）
- [x] 模擬考試（完整考卷 80 題）
- [x] 隨機練習（自選年度、題數）
- [x] 錯題複習（歷史答錯題目）
- [x] 答題把握度記錄
- [x] 考試歷史記錄
- [x] 題目筆記功能
- [x] 題目收藏功能
- [x] 成績統計與分析
- [x] 管理員後台（查看用戶交卷狀態）

---

## 部署平台選擇

### 選擇：PythonAnywhere (Hacker Plan)

**費用：** $5 USD/月

**選擇原因：**
1. 專為 Python/Flask 設計，設定簡單
2. 內建 MySQL 資料庫（512 MB）
3. 24/7 運行，不會休眠
4. 自動 HTTPS
5. 維護成本低，無需管理伺服器
6. 價格合理，適合 40 人規模

**包含資源：**
- 1 個 Web App
- 512 MB MySQL 資料庫
- 自訂網域支援
- SSH 存取
- 排程任務 (Scheduled Tasks)

### 曾考慮的其他方案

| 平台 | 月費 | 未選擇原因 |
|------|------|-----------|
| Render | $7-14 | 較貴 |
| Railway | ~$5 | 用量計費不確定性 |
| Oracle Cloud | $0 | 設定複雜、需自行維護 |
| Vercel | - | 不適合 Flask + 資料庫 |

---

## 部署前準備

### 1. 程式碼調整

#### 資料庫連線 (app.py)
確認支援 MySQL 連線：
```python
import os
app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get(
    'DATABASE_URL',
    'sqlite:///exam.db'  # 本地開發用
)
```

#### requirements.txt
確認包含 MySQL 驅動：
```
Flask==2.0.1
Flask-SQLAlchemy==2.5.1
SQLAlchemy==1.4.23
python-dotenv==0.19.0
Werkzeug==2.0.1
gunicorn==20.1.0
pymysql==1.0.2        # MySQL 驅動
cryptography==3.4.8   # pymysql 加密支援
```

### 2. 需要準備的資訊
- [ ] PythonAnywhere 帳號
- [ ] 自訂網域（選用）
- [ ] allowed_users.txt 用戶名單

---

## 部署步驟（待執行）

### Step 1: 註冊 PythonAnywhere
1. 前往 https://www.pythonanywhere.com/
2. 註冊帳號
3. 升級至 Hacker Plan ($5/月)

### Step 2: 上傳程式碼
1. 使用 PythonAnywhere 的 Bash console
2. Clone GitHub repo 或上傳 zip

```bash
git clone https://github.com/YOUR_USERNAME/exam_platform.git
```

### Step 3: 建立虛擬環境
```bash
cd exam_platform
mkvirtualenv --python=/usr/bin/python3.10 exam-env
pip install -r requirements.txt
```

### Step 4: 建立 MySQL 資料庫
1. 進入 Databases 頁面
2. 設定 MySQL 密碼
3. 建立資料庫：`yourusername$exam_platform`

### Step 5: 設定環境變數
在 Web App 設定頁面的 WSGI 檔案中加入：
```python
import os
os.environ['DATABASE_URL'] = 'mysql+pymysql://username:password@username.mysql.pythonanywhere-services.com/username$exam_platform'
os.environ['SECRET_KEY'] = 'your-secret-key-here'
```

### Step 6: 設定 Web App
1. 進入 Web 頁面
2. 新增 Web App
3. 選擇 Manual configuration + Python 3.10
4. 設定：
   - Source code: `/home/yourusername/exam_platform`
   - Working directory: `/home/yourusername/exam_platform`
   - Virtualenv: `/home/yourusername/.virtualenvs/exam-env`

### Step 7: 設定靜態檔案
| URL | Directory |
|-----|-----------|
| `/static` | `/home/yourusername/exam_platform/static` |
| `/questions` | `/home/yourusername/exam_platform/questions` |

### Step 8: 重新載入 Web App
點擊綠色的 "Reload" 按鈕

---

## 部署後檢查清單

- [ ] 首頁可正常載入
- [ ] 可以登入（測試帳號）
- [ ] 可以開始考試
- [ ] 可以提交答案
- [ ] 成績正確計算
- [ ] 考試記錄有儲存
- [ ] 管理員後台正常
- [ ] 圖片正常顯示

---

## 維護注意事項

### PythonAnywhere 自動處理
- ✅ SSL 憑證
- ✅ 系統更新
- ✅ 資料庫備份（每日）
- ✅ 服務監控

### 需要手動處理
- 程式碼更新（git pull + reload）
- allowed_users.txt 更新
- 資料庫資料匯出（如需要）

---

## 聯絡與支援

**PythonAnywhere 支援：** help@pythonanywhere.com

**常見問題排解：**
- 查看 Error Log：Web 頁面 → Log files
- 查看 Server Log：Web 頁面 → Log files
- PythonAnywhere 論壇：https://www.pythonanywhere.com/forums/

---

## 更新紀錄

| 日期 | 更新內容 |
|------|---------|
| 2026-01-19 | 建立部署文件 |

