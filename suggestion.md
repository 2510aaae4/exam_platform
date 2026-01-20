# 考古題平台改進建議

根據程式碼分析，以下是系統可以改進的方向。

---

## 1. 考試年度清單需要動態化

**問題：** `simulation.html` 和 `favorites.html` 的考試年度清單是寫死的，只有 110-113 年。新增年度時不會自動出現在選單中。

**影響位置：**
- `templates/simulation.html:78-85` - 試卷選擇模態框
- `templates/favorites.html:96-111` - 年度篩選下拉選單

**目前程式碼：**
```html
<!-- simulation.html -->
<button onclick="selectExam('110_1')">110年度前80題</button>
<button onclick="selectExam('110_2')">110年度後80題</button>
<!-- ... 寫死到 113 年 -->
```

**建議解決方案：**
1. 建立 API 端點 `/api/available-exams` 回傳可用的考試清單
2. 前端動態載入考試選項
3. 或使用 Jinja2 模板從後端傳入可用年度

---

## 2. 缺少題目解析/詳解功能

**問題：** 目前系統只顯示正確答案，但沒有提供題目解析或詳細說明。對於學習來說，了解「為什麼」比知道「是什麼」更重要。

**建議實作方式：**

### 檔案結構
```
questions/114/
├── 114_1.md              # 題目
├── 114_1_answers.txt     # 答案
├── 114_1_explanations.md # 新增：解析檔案
└── ...
```

### 解析檔案格式 (`114_1_explanations.md`)
```markdown
## 1
這題考的是擴大性心肌病的治療...正確答案是 B，因為...

## 2
感染性心內膜炎的臨床指引...
```

### 需要修改的檔案
- `app.py` - 新增載入解析的函數
- `templates/exam_detail.html` - 顯示解析內容
- `templates/favorites.html` - 收藏題目也顯示解析

---

## 3. 考試過程缺少答題進度總覽

**問題：** 在做題時只能透過下拉選單跳題，缺少視覺化的答題進度表，無法一眼看出哪些題已作答、哪些未作答。

**建議 UI 設計：**
```
答題進度：
[1✓] [2✓] [3 ] [4✓] [5 ] [6 ] [7✓] [8 ] ... [80]

圖例：
🟢 綠色 = 已作答
⚪ 灰色 = 未作答
🟡 黃色 = 標記待確認
```

**需要修改的檔案：**
- `templates/simulation.html` - 新增進度網格 HTML
- `static/css/style.css` - 網格樣式
- `static/js/main.js` - 更新進度狀態的邏輯

**建議程式碼結構：**
```html
<div class="question-grid">
    <!-- 由 JavaScript 動態生成 -->
</div>
```

```javascript
function updateQuestionGrid() {
    const grid = document.querySelector('.question-grid');
    grid.innerHTML = '';
    for (let i = 0; i < currentExam.questions.length; i++) {
        const btn = document.createElement('button');
        btn.textContent = i + 1;
        btn.className = userAnswers[i] !== null ? 'answered' : 'unanswered';
        btn.onclick = () => goToQuestion(i);
        grid.appendChild(btn);
    }
}
```

---

## 4. 把握度 (Confidence) 數據沒有被充分利用

**問題：** 使用者作答時可以設定把握度（高/中/低），但這些數據只顯示文字，沒有進行統計分析。

**影響位置：** `templates/exam_detail.html:478-481`

**建議新增分析功能：**

### 4.1 把握度 vs 正確率矩陣
```
              答對    答錯
把握度高       A       B (盲點！)
把握度中       C       D
把握度低       E (潛力！) F
```

### 4.2 需要統計的指標
- **盲點題目**：把握度高但答錯 → 需要重新理解概念
- **潛力題目**：把握度低但答對 → 可能是猜對的，需要加強
- **穩定掌握**：把握度高且答對 → 已掌握
- **待加強**：把握度低且答錯 → 優先複習

### 4.3 實作位置
在 `exam_detail.html` 的雷達圖旁邊新增把握度分析區塊：
```html
<div class="confidence-analysis">
    <h5>把握度分析</h5>
    <div class="analysis-item blind-spot">
        <span>盲點題目（把握高但答錯）：</span>
        <span id="blindSpotCount">3 題</span>
    </div>
    <!-- ... -->
</div>
```

---

## 5. 缺少隨機出題 / 混合練習模式

**問題：** 目前只能選擇完整的 80 題考卷作答，缺乏彈性練習模式。

**建議新增的練習模式：**

### 5.1 隨機練習模式
- 從所有年度隨機抽取 N 題（可自訂題數）
- 可限定年度範圍（如只抽 112-113 年）

### 5.2 科別練習模式
- 只練習特定科別的題目
- 例如：只練習「心臟科」相關題目

### 5.3 錯題重練模式
- 從歷史錯題中抽取題目
- 優先抽取多次答錯的題目

### 5.4 實作建議

**後端 API：**
```python
@app.route('/api/random-questions', methods=['POST'])
def get_random_questions():
    data = request.get_json()
    count = data.get('count', 20)
    years = data.get('years', ['110', '111', '112', '113'])
    subjects = data.get('subjects', None)  # None = 全部科別

    # 從資料庫或檔案中隨機抽取題目
    questions = random_select_questions(count, years, subjects)
    return jsonify({'success': True, 'questions': questions})
```

**前端 UI：**
```html
<div class="practice-mode-selector">
    <h4>選擇練習模式</h4>
    <button onclick="startFullExam()">完整考卷模式</button>
    <button onclick="showRandomOptions()">隨機練習模式</button>
    <button onclick="showSubjectOptions()">科別練習模式</button>
    <button onclick="startWrongQuestions()">錯題重練模式</button>
</div>
```

---

## 額外發現的小問題

### 6. 時區處理不一致

**問題：** 後端用 UTC 儲存時間，前端手動加 8 小時。

**位置：** `templates/past_exams.html:128-129`
```javascript
// 目前的做法（不推薦）
date.setHours(date.getHours() + 8);
```

**建議：**
- 後端儲存時統一使用 UTC
- 回傳 API 時附帶時區資訊（ISO 8601 格式）
- 前端使用 `toLocaleString()` 自動處理時區

### 7. 登入沒有密碼驗證

**問題：** 任何人知道用戶名就能登入，沒有密碼保護。

**位置：** `app.py:306-322`

**建議：**
- 新增密碼欄位到 User 模型
- 使用 `werkzeug.security` 進行密碼雜湊
- 或改用 OAuth 第三方登入

### 8. 把握度按鈕 CSS class 不一致

**問題：** JavaScript 使用 `.active` class，但 CSS 定義的是 `.selected`。

**位置：**
- `static/js/main.js:268-273` - 使用 `active`
- `static/css/style.css:205-207` - 定義 `selected`

**建議：** 統一使用 `.active` 或 `.selected`。

---

## 優先順序建議

| 優先級 | 改進項目 | 難度 | 影響範圍 |
|--------|----------|------|----------|
| 高 | 1. 年度清單動態化 | 低 | 新增年度時不用改前端 |
| 高 | 3. 答題進度總覽 | 中 | 提升做題體驗 |
| 中 | 5. 隨機/混合練習模式 | 高 | 增加練習彈性 |
| 中 | 2. 題目解析功能 | 中 | 提升學習效果 |
| 低 | 4. 把握度數據分析 | 中 | 進階分析功能 |
| 低 | 6-8. 小問題修復 | 低 | 程式碼品質 |
