<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>115Q3斗六廠廠聚</title>

    <!-- 載入 Firebase 雲端資料庫 SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-firestore-compat.js"></script>

    <style>
        :root {
            --bg: #f8f7f4;
            --card: #ffffff;
            --primary: #4a5d4e;
            --primary-hover: #3b4b3f;
            --text: #2c3e50;
            --border: #e2e8f0;
            --paid-bg: #e6f4ea;
            --paid-text: #137333;
            --unpaid-bg: #fce8e6;
            --unpaid-text: #c5221f;
            --absent-bg: #feebc8;
            --absent-text: #c05621;
            --unorder-bg: #edf2f7;
            --unorder-text: #718096;
            --admin-bg: #edf2f7;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 15px;
        }

        .container {
            max-width: 850px;
            margin: 0 auto;
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--card);
            padding: 18px 22px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
            margin-bottom: 15px;
        }

        .header-title-group h1 {
            margin: 0;
            font-size: 1.5rem;
            color: var(--primary);
            font-weight: 800;
        }

        .header-sub-info {
            margin-top: 8px;
            font-size: 0.95rem;
            color: #555555;
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            font-weight: 500;
        }

        .tabs {
            display: flex;
            gap: 8px;
            margin-bottom: 15px;
        }

        .tab-btn {
            flex: 1;
            padding: 12px;
            background: #e2e8f0;
            border: none;
            border-radius: 8px;
            font-size: 0.95rem;
            font-weight: bold;
            cursor: pointer;
            color: #4a5568;
            transition: all 0.2s;
        }

        .tab-btn.active {
            background: var(--primary);
            color: white;
        }

        .tab-btn.admin-tab {
            background: #cbd5e0;
            color: #2d3748;
        }

        .tab-btn.admin-tab.active {
            background: #2b6cb0;
            color: white;
        }

        .card {
            background: var(--card);
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
            margin-bottom: 15px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            font-weight: bold;
            margin-bottom: 6px;
        }

        select, input[type="text"] {
            width: 100%;
            padding: 10px;
            border: 1px solid var(--border);
            border-radius: 8px;
            box-sizing: border-box;
            font-size: 0.95rem;
        }

        .addon-group {
            background: #fafafa;
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 12px;
            margin-top: 5px;
        }

        details {
            margin-bottom: 10px;
        }

        details summary {
            font-weight: bold;
            cursor: pointer;
            color: var(--primary);
            padding: 6px 0;
            font-size: 1rem;
        }

        .checkbox-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            gap: 8px;
            padding-top: 8px;
        }

        .checkbox-item {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 0.88rem;
            cursor: pointer;
        }

        .price-box {
            background: #f0f4f1;
            padding: 15px;
            border-radius: 8px;
            text-align: right;
            font-size: 1.15rem;
            font-weight: bold;
            color: var(--primary);
            margin-top: 15px;
        }

        .btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 10px 18px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }

        .btn:hover {
            background: var(--primary-hover);
        }

        .btn-danger {
            background: #e53e3e;
        }

        .btn-danger:hover {
            background: #c53030;
        }

        .badge-paid {
            background-color: var(--paid-bg);
            color: var(--paid-text);
            padding: 4px 10px;
            border-radius: 12px;
            font-size: 0.85rem;
            font-weight: bold;
            cursor: pointer;
        }

        .badge-unpaid {
            background-color: var(--unpaid-bg);
            color: var(--unpaid-text);
            padding: 4px 10px;
            border-radius: 12px;
            font-size: 0.85rem;
            font-weight: bold;
            cursor: pointer;
        }

        .badge-absent {
            background-color: var(--absent-bg);
            color: var(--absent-text);
            padding: 4px 10px;
            border-radius: 12px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        .badge-unorder {
            background-color: var(--unorder-bg);
            color: var(--unorder-text);
            padding: 4px 10px;
            border-radius: 12px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        .time-stamp {
            font-size: 0.78rem;
            color: #888;
            margin-top: 4px;
        }

        .order-card {
            border-bottom: 1px solid var(--border);
            padding: 14px 0;
        }

        .order-card:last-child {
            border-bottom: none;
        }

        .admin-controls {
            display: flex;
            gap: 10px;
            align-items: center;
            margin-top: 10px;
            background: var(--admin-bg);
            padding: 10px;
            border-radius: 8px;
        }

        .radio-group {
            display: flex;
            gap: 20px;
            padding: 5px 0;
        }

        .radio-label {
            display: flex;
            align-items: center;
            gap: 6px;
            font-weight: bold;
            cursor: pointer;
        }

        .hidden {
            display: none !important;
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <div class="header-title-group">
            <h1>115Q3斗六廠廠聚</h1>
            <div class="header-sub-info">
                <span>📅 時間：08/10 12:00</span>
                <span>📍 地點：一品香火鍋</span>
                <span>💵 廠聚費用每位夥伴補助300元</span>
            </div>
        </div>
        <button id="admin-login-btn" class="btn" onclick="toggleAdmin()">🔑 管理員登入</button>
    </div>

    <div class="tabs">
        <button class="tab-btn active" id="btn-tab-order" onclick="switchTab('order')">📝 我要點餐</button>
        <button class="tab-btn" id="btn-tab-list" onclick="switchTab('list')">📋 餐點確認</button>
        <button class="tab-btn admin-tab hidden" id="btn-tab-admin" onclick="switchTab('admin')">⚙️ 管理員後台</button>
    </div>

    <!-- Tab 1: 我要點餐 -->
    <div id="tab-order" class="card">
        <h3>餐點登記</h3>
        
        <div class="form-group">
            <label>1. 選擇姓名：</label>
            <select id="user-name">
                <option value="">-- 請選擇名字 --</option>
            </select>
        </div>

        <div class="form-group">
            <label>2. 是否出席聚餐？</label>
            <div class="radio-group">
                <label class="radio-label"><input type="radio" name="attendance" value="attend" checked onchange="toggleAttendanceForm()"> 🟢 參加</label>
                <label class="radio-label"><input type="radio" name="attendance" value="absent" onchange="toggleAttendanceForm()"> 🔴 無法參加 (不出席)</label>
            </div>
        </div>

        <!-- 點餐詳細內容區塊 -->
        <div id="meal-selection-area">
            <div class="form-group">
                <label>3. 選擇主餐 (單人份)：</label>
                <select id="main-dish" onchange="calculateTotal()">
                    <option value="348">素食養生鮮菇鍋 ($348)</option>
                    <option value="348">鮮菇蔬菜鍋 ($348)</option>
                    <option value="318">櫻桃鴨肉火鍋 ($318)</option>
                    <option value="308">梅花豬肉火鍋 ($308)</option>
                    <option value="318">鯛魚火鍋 ($318)</option>
                    <option value="328">鱸魚火鍋 ($328)</option>
                    <option value="358">鮭魚火鍋 ($358)</option>
                    <option value="318">土雞腿肉火鍋 ($318)</option>
                    <option value="318">培根牛肉火鍋 ($318)</option>
                    <option value="378">板腱牛肉火鍋 ($378)</option>
                    <option value="328">培根豬肉火鍋 ($328)</option>
                    <option value="388">海鮮火鍋 ($388)</option>
                    <option value="348">羊雪花肉鍋 ($348)</option>
                    <option value="418">牛五花火鍋 ($418)</option>
                    <option value="418">沙朗牛肉火鍋 ($418)</option>
                    <option value="418">雪花牛肉火鍋 ($418)</option>
                    <option value="418">伊比利梅花豬肉火鍋 ($418)</option>
                    <option value="498">霜降牛小排火鍋 ($498)</option>
                    <option value="428">松坂豬肉鍋 ($428)</option>
                    <option value="528">海陸火鍋 ($528)</option>
                    <option value="308">韓式銅盤烤肉豬 ($308)</option>
                    <option value="338">韓式銅盤烤肉牛 ($338)</option>
                    <option value="358">火烤兩吃豬 ($358)</option>
                    <option value="408">火烤兩吃牛 ($408)</option>
                </select>
            </div>

            <div class="form-group">
                <label>4. 選擇湯底：</label>
                <select id="soup-base" onchange="calculateTotal()">
                    <option value="0">招牌原味高湯 (+$0)</option>
                    <option value="10">石頭炒鍋 (+$10)</option>
                    <option value="68">養生藥膳 (+$68)</option>
                    <option value="68">日式咖哩 (+$68)</option>
                    <option value="68">法式香草牛奶 (+$68)</option>
                    <option value="78">韓式泡菜 (+$78)</option>
                    <option value="78">昆布味噌 (+$78)</option>
                    <option value="78">蕃茄酸辣 (+$78)</option>
                    <option value="78">東北酸菜 (+$78)</option>
                    <option value="98">精燉茴香麻辣 (+$98)</option>
                    <option value="88">炒鍋-魷魚蒜香 (+$88)</option>
                    <option value="88">炒鍋-麻油爆香 (+$88)</option>
                    <option value="88">炒鍋-蒜頭蛤仔 (+$88)</option>
                    <option value="88">炒鍋-絲瓜蛤仔 (+$88)</option>
                    <option value="88">炒鍋-燒酒蛤仔 (+$88)</option>
                    <option value="88">炒鍋-剝皮辣椒蛤仔 (+$88)</option>
                    <option value="80">炒鍋加炒土雞佛 (+$80)</option>
                </select>
            </div>

            <div class="form-group">
                <label>5. 附餐選擇：</label>
                <select id="side-dish" onchange="calculateTotal()">
                    <option value="0">白飯 (+$0)</option>
                    <option value="2">冬粉 (換+$2)</option>
                    <option value="5">王子麵 (換+$5)</option>
                    <option value="10">烏龍麵 (換+$10)</option>
                    <option value="10">蒸煮麵 (換+$10)</option>
                    <option value="6">洗選蛋 (換+$6)</option>
                    <option value="15">銷魂滷肉飯 (換+$15)</option>
                </select>
            </div>

            <!-- 單點加購區 -->
            <div class="form-group">
                <label>6. ➕ 單點加購區（點擊展開各類別）：</label>
                <div class="addon-group">
                    <details>
                        <summary>🥩 單點肉片</summary>
                        <div class="checkbox-grid">
                            <label class="checkbox-item"><input type="checkbox" data-name="梅花豬肉片150g" value="150" class="addon-cb" onchange="calculateTotal()"> 梅花豬肉片 150g ($150)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="櫻桃鴨肉片150g" value="160" class="addon-cb" onchange="calculateTotal()"> 櫻桃鴨肉片 150g ($160)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="板腱牛肉150g" value="200" class="addon-cb" onchange="calculateTotal()"> 板腱牛肉 150g ($200)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="土雞腿肉150g" value="160" class="addon-cb" onchange="calculateTotal()"> 土雞腿肉 150g ($160)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="培根牛肉片150g" value="160" class="addon-cb" onchange="calculateTotal()"> 培根牛肉片 150g ($160)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="培根豬肉150g" value="170" class="addon-cb" onchange="calculateTotal()"> 培根豬肉 150g ($170)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="羊雪花肉片150g" value="170" class="addon-cb" onchange="calculateTotal()"> 羊雪花肉片 150g ($170)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="牛五花150g" value="260" class="addon-cb" onchange="calculateTotal()"> 牛五花 150g ($260)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="沙朗牛肉片150g" value="260" class="addon-cb" onchange="calculateTotal()"> 沙朗牛肉片 150g ($260)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="雪花牛肉片150g" value="260" class="addon-cb" onchange="calculateTotal()"> 雪花牛肉片 150g ($260)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="霜降牛小排150g" value="340" class="addon-cb" onchange="calculateTotal()"> 霜降牛小排 150g ($340)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="松坂豬150g" value="260" class="addon-cb" onchange="calculateTotal()"> 松坂豬 150g ($260)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="伊比利梅花豬肉片150g" value="260" class="addon-cb" onchange="calculateTotal()"> 伊比利梅花豬肉片 150g ($260)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="土雞佛100g" value="168" class="addon-cb" onchange="calculateTotal()"> 土雞佛 100g ($168)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="烤肉豬200g" value="160" class="addon-cb" onchange="calculateTotal()"> 烤肉豬 200g ($160)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="烤肉牛200g" value="170" class="addon-cb" onchange="calculateTotal()"> 烤肉牛 200g ($170)</label>
                        </div>
                    </details>

                    <details>
                        <summary>🍡 單點火鍋料</summary>
                        <div class="checkbox-grid">
                            <label class="checkbox-item"><input type="checkbox" data-name="豆腐 5個" value="48" class="addon-cb" onchange="calculateTotal()"> 豆腐 5個 ($48)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="凍豆腐 4個" value="45" class="addon-cb" onchange="calculateTotal()"> 凍豆腐 4個 ($45)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="油豆腐" value="45" class="addon-cb" onchange="calculateTotal()"> 油豆腐 ($45)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="米血糕 4個" value="48" class="addon-cb" onchange="calculateTotal()"> 米血糕 4個 ($48)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="甜不辣 5個" value="45" class="addon-cb" onchange="calculateTotal()"> 甜不辣 5個 ($45)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="魚包蛋 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 魚包蛋 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="麻糬燒(花生) 4個" value="54" class="addon-cb" onchange="calculateTotal()"> 麻糬燒(花生) 4個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="蟹味棒 3條" value="54" class="addon-cb" onchange="calculateTotal()"> 蟹味棒 3條 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="麻糬燒(芝麻) 4個" value="54" class="addon-cb" onchange="calculateTotal()"> 麻糬燒(芝麻) 4個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="起士塊 4個" value="54" class="addon-cb" onchange="calculateTotal()"> 起士塊 4個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="起士球 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 起士球 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="豆皮 8片" value="60" class="addon-cb" onchange="calculateTotal()"> 豆皮 8片 ($60)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="雞肉香腸 5條" value="54" class="addon-cb" onchange="calculateTotal()"> 雞肉香腸 5條 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="芋頭 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 芋頭 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="魚餃 4個" value="54" class="addon-cb" onchange="calculateTotal()"> 魚餃 4個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="燕餃 4個" value="54" class="addon-cb" onchange="calculateTotal()"> 燕餃 4個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="蛋餃 4個" value="54" class="addon-cb" onchange="calculateTotal()"> 蛋餃 4個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="手工大貢丸 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 手工大貢丸 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="香菇貢丸 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 香菇貢丸 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="龍蝦沙拉 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 龍蝦沙拉 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="芹菜鮮肉丸 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 芹菜鮮肉丸 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="魚卵沙拉 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 魚卵沙拉 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="芋頭鮮肉丸 3個" value="54" class="addon-cb" onchange="calculateTotal()"> 芋頭鮮肉丸 3個 ($54)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="老油條" value="70" class="addon-cb" onchange="calculateTotal()"> 老油條 ($70)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="手工花枝漿" value="90" class="addon-cb" onchange="calculateTotal()"> 手工花枝漿 ($90)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="手工蝦仁漿" value="95" class="addon-cb" onchange="calculateTotal()"> 手工蝦仁漿 ($95)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="排骨酥" value="105" class="addon-cb" onchange="calculateTotal()"> 排骨酥 ($105)</label>
                        </div>
                    </details>

                    <details>
                        <summary>🦐 單點海鮮</summary>
                        <div class="checkbox-grid">
                            <label class="checkbox-item"><input type="checkbox" data-name="蝦子" value="130" class="addon-cb" onchange="calculateTotal()"> 蝦子 ($130)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="中卷" value="180" class="addon-cb" onchange="calculateTotal()"> 中卷 ($180)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="蛤仔" value="109" class="addon-cb" onchange="calculateTotal()"> 蛤仔 ($109)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="鯛魚片" value="158" class="addon-cb" onchange="calculateTotal()"> 鯛魚片 ($158)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="鱸魚片" value="168" class="addon-cb" onchange="calculateTotal()"> 鱸魚片 ($168)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="小三鮮" value="109" class="addon-cb" onchange="calculateTotal()"> 小三鮮 ($109)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="帆立貝" value="180" class="addon-cb" onchange="calculateTotal()"> 帆立貝 ($180)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="日本干貝" value="180" class="addon-cb" onchange="calculateTotal()"> 日本干貝 ($180)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="海鮮拼盤" value="290" class="addon-cb" onchange="calculateTotal()"> 海鮮拼盤 ($290)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="鮭魚" value="192" class="addon-cb" onchange="calculateTotal()"> 鮭魚 ($192)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="海大草蝦 6隻" value="418" class="addon-cb" onchange="calculateTotal()"> 海大草蝦 6隻 ($418)</label>
                        </div>
                    </details>

                    <details>
                        <summary>🥬 單點蔬菜</summary>
                        <div class="checkbox-grid">
                            <label class="checkbox-item"><input type="checkbox" data-name="玉米" value="75" class="addon-cb" onchange="calculateTotal()"> 玉米 ($75)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="金針菇" value="70" class="addon-cb" onchange="calculateTotal()"> 金針菇 ($70)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="香菇" value="70" class="addon-cb" onchange="calculateTotal()"> 香菇 ($70)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="高麗菜" value="80" class="addon-cb" onchange="calculateTotal()"> 高麗菜 ($80)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="青江菜" value="80" class="addon-cb" onchange="calculateTotal()"> 青江菜 ($80)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="玉米筍" value="75" class="addon-cb" onchange="calculateTotal()"> 玉米筍 ($75)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="鴻喜菇" value="70" class="addon-cb" onchange="calculateTotal()"> 鴻喜菇 ($70)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="冰玉娃娃菜" value="80" class="addon-cb" onchange="calculateTotal()"> 冰玉娃娃菜 ($80)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="花椰菜" value="80" class="addon-cb" onchange="calculateTotal()"> 花椰菜 ($80)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="泡菜" value="75" class="addon-cb" onchange="calculateTotal()"> 泡菜 ($75)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="南瓜" value="70" class="addon-cb" onchange="calculateTotal()"> 南瓜 ($70)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="大陸妹" value="80" class="addon-cb" onchange="calculateTotal()"> 大陸妹 ($80)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="杏鮑菇" value="70" class="addon-cb" onchange="calculateTotal()"> 杏鮑菇 ($70)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="絲瓜切片" value="70" class="addon-cb" onchange="calculateTotal()"> 絲瓜切片 ($70)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="鮮菇拼盤" value="140" class="addon-cb" onchange="calculateTotal()"> 鮮菇拼盤 ($140)</label>
                            <label class="checkbox-item"><input type="checkbox" data-name="鮮脆水蓮" value="75" class="addon-cb" onchange="calculateTotal()"> 鮮脆水蓮 ($75)</label>
                        </div>
                    </details>
                </div>
            </div>

            <div class="price-box">
                預計個人總金額：$<span id="total-price">348</span>
            </div>
        </div>

        <button class="btn" style="width: 100%; margin-top: 15px; font-size: 1.05rem;" onclick="submitOrder()">提交登記內容</button>
    </div>

    <!-- Tab 2: 已登記點餐與不出席名單 -->
    <div id="tab-list" class="card hidden">
        <h3>📋 餐點確認</h3>
        <div id="order-list-container">
            <!-- 動態渲染 -->
        </div>
    </div>

    <!-- Tab 3: 管理員專屬後台頁面 -->
    <div id="tab-admin" class="card hidden">
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; flex-wrap: wrap; gap: 10px;">
            <h3 style="color: #2b6cb0; margin:0;">⚙️ 管理員控制台</h3>
            <div style="display: flex; gap: 8px;">
                <button class="btn" style="background: #dd6b20; font-size: 0.85rem;" onclick="copyUnsubmitted()">一鍵複製未登記名單</button>
                <button class="btn" style="background: #2b6cb0; font-size: 0.85rem;" onclick="exportToExcel()">📊 匯出 Excel</button>
            </div>
        </div>

        <!-- 篩選列 -->
        <div style="display: flex; align-items: center; gap: 10px; margin-bottom: 10px; background: #f1f5f9; padding: 10px 12px; border-radius: 8px;">
            <label style="font-weight: bold; font-size: 0.9rem; white-space: nowrap;">🔍 狀態篩選：</label>
            <select id="admin-filter" style="padding: 6px 10px; font-size: 0.9rem;" onchange="renderAdminPanel()">
                <option value="all">全部狀態 (依 已填寫出席 > 已填寫不出席 > 未填寫 排序)</option>
                <option value="attended">已填寫 (出席)</option>
                <option value="absent">未出席 (不出席)</option>
                <option value="unsubmitted">未填寫</option>
            </select>
        </div>

        <!-- 新增人員區 -->
        <div style="display: flex; align-items: center; gap: 10px; margin-bottom: 15px; background: #f1f5f9; padding: 10px 12px; border-radius: 8px;">
            <label style="font-weight: bold; font-size: 0.9rem; white-space: nowrap;">➕ 新增人員：</label>
            <input type="text" id="new-name" placeholder="英文名字 (例: Alex)" style="padding: 6px 10px; font-size: 0.9rem; flex: 1;">
            <select id="new-dept" style="padding: 6px 10px; font-size: 0.9rem; width: 150px;">
                <option value="斗六廠-營運部">斗六廠-營運部</option>
                <option value="斗六廠-會務部">斗六廠-會務部</option>
                <option value="斗六廠-教練部">斗六廠-教練部</option>
            </select>
            <button class="btn" style="padding: 6px 14px; font-size: 0.88rem;" onclick="addNewStaff()">新增</button>
        </div>

        <h4>全體名單點餐狀態、桌號分配與對帳</h4>
        <div id="admin-order-list">
            <!-- 動態渲染全名單 -->
        </div>
    </div>
</div>

<script>
    // 您的 Firebase 金鑰設定
    const firebaseConfig = {
        apiKey: "AIzaSyDB5_Xlc8UG_bHTmfvxZrbv4Z3Fa_7LdSM",
        authDomain: "douliu-factory-system.firebaseapp.com",
        projectId: "douliu-factory-system",
        storageBucket: "douliu-factory-system.firebasestorage.app",
        messagingSenderId: "741313092972",
        appId: "1:741313092972:web:9cce556a3762e21a23e749",
        measurementId: "G-QVD3M487T1"
    };

    // 初始化 Firebase
    let db = null;
    let isFirebaseReady = false;

    try {
        firebase.initializeApp(firebaseConfig);
        db = firebase.firestore();
        isFirebaseReady = true;
    } catch (e) {
        console.warn("Firebase 連線初始化問題，將切換為離線暫存模式。", e);
    }

    // 預設人員名單
    let masterRoster = [
        { name: "Pei", dept: "斗六廠-營運部" },
        { name: "Shainy", dept: "斗六廠-營運部" },
        { name: "Max", dept: "斗六廠-營運部" },
        { name: "Cine", dept: "斗六廠-營運部" },
        { name: "Jonathan", dept: "斗六廠-營運部" },
        { name: "Runa", dept: "斗六廠-營運部" },
        { name: "Wei", dept: "斗六廠-營運部" },
        { name: "Hannah", dept: "斗六廠-營運部" },
        { name: "Jenny", dept: "斗六廠-會務部" },
        { name: "Bruce", dept: "斗六廠-會務部" },
        { name: "Kevin", dept: "斗六廠-會務部" },
        { name: "Yves", dept: "斗六廠-會務部" },
        { name: "Monday", dept: "斗六廠-會務部" },
        { name: "Sean", dept: "斗六廠-會務部" },
        { name: "Ada", dept: "斗六廠-教練部" },
        { name: "Hans", dept: "斗六廠-教練部" },
        { name: "Ari", dept: "斗六廠-教練部" },
        { name: "Ryan", dept: "斗六廠-教練部" },
        { name: "Leo", dept: "斗六廠-教練部" },
        { name: "Winnie", dept: "斗六廠-教練部" },
        { name: "Ace", dept: "斗六廠-教練部" },
        { name: "Andy", dept: "斗六廠-教練部" },
        { name: "Jack", dept: "斗六廠-教練部" },
        { name: "Sian", dept: "斗六廠-教練部" },
        { name: "Bang", dept: "斗六廠-教練部" },
        { name: "Rio", dept: "斗六廠-教練部" },
        { name: "Diego", dept: "斗六廠-教練部" }
    ];

    let ordersMap = {};
    let isAdminLoggedIn = false;

    // 開啟實時雙向監聽（任何裝置點餐，全體實時同步）
    function listenToDatabase() {
        if (isFirebaseReady) {
            db.collection("hotpot_orders").onSnapshot(snapshot => {
                ordersMap = {};
                snapshot.forEach(doc => {
                    ordersMap[doc.id] = doc.data();
                });
                renderPublicList();
                if (isAdminLoggedIn) renderAdminPanel();
            });
        }
    }

    function getCurrentTimeStr() {
        const now = new Date();
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, '0');
        const d = String(now.getDate()).padStart(2, '0');
        const hh = String(now.getHours()).padStart(2, '0');
        const mm = String(now.getMinutes()).padStart(2, '0');
        return `${y}/${m}/${d} ${hh}:${mm}`;
    }

    function initUserDropdown() {
        const select = document.getElementById('user-name');
        select.innerHTML = '<option value="">-- 請選擇名字 --</option>';

        let depts = {};
        masterRoster.forEach(m => {
            if (!depts[m.dept]) depts[m.dept] = [];
            depts[m.dept].push(m.name);
        });

        for (let dept in depts) {
            let optgroup = document.createElement('optgroup');
            optgroup.label = dept;
            depts[dept].forEach(name => {
                let opt = document.createElement('option');
                opt.value = `${name}|${dept}`;
                opt.innerText = name;
                optgroup.appendChild(opt);
            });
            select.appendChild(optgroup);
        }
    }

    function toggleAttendanceForm() {
        const isAttend = document.querySelector('input[name="attendance"]:checked').value === 'attend';
        const mealArea = document.getElementById('meal-selection-area');
        if (isAttend) {
            mealArea.classList.remove('hidden');
            calculateTotal();
        } else {
            mealArea.classList.add('hidden');
        }
    }

    function resetForm() {
        document.getElementById('user-name').value = "";
        document.getElementById('main-dish').selectedIndex = 0;
        document.getElementById('soup-base').selectedIndex = 0;
        document.getElementById('side-dish').selectedIndex = 0;

        const attendRadio = document.querySelector('input[name="attendance"][value="attend"]');
        if (attendRadio) attendRadio.checked = true;

        document.querySelectorAll('.addon-cb').forEach(cb => {
            cb.checked = false;
        });

        document.querySelectorAll('details').forEach(d => {
            d.removeAttribute('open');
        });

        document.getElementById('meal-selection-area').classList.remove('hidden');
        calculateTotal();
    }

    function switchTab(tab) {
        document.getElementById('btn-tab-order').classList.remove('active');
        document.getElementById('btn-tab-list').classList.remove('active');
        document.getElementById('btn-tab-admin').classList.remove('active');

        document.getElementById('tab-order').classList.add('hidden');
        document.getElementById('tab-list').classList.add('hidden');
        document.getElementById('tab-admin').classList.add('hidden');

        if (tab === 'order') {
            document.getElementById('btn-tab-order').classList.add('active');
            document.getElementById('tab-order').classList.remove('hidden');
        } else if (tab === 'list') {
            document.getElementById('btn-tab-list').classList.add('active');
            document.getElementById('tab-list').classList.remove('hidden');
            renderPublicList();
        } else if (tab === 'admin') {
            if (!isAdminLoggedIn) {
                alert("請先登入管理員權限！");
                switchTab('order');
                return;
            }
            document.getElementById('btn-tab-admin').classList.add('active');
            document.getElementById('tab-admin').classList.remove('hidden');
            renderAdminPanel();
        }
    }

    function calculateTotal() {
        let main = parseInt(document.getElementById('main-dish').value) || 0;
        let soup = parseInt(document.getElementById('soup-base').value) || 0;
        let side = parseInt(document.getElementById('side-dish').value) || 0;
        
        let addons = 0;
        document.querySelectorAll('.addon-cb:checked').forEach(cb => {
            addons += parseInt(cb.value) || 0;
        });

        let total = main + soup + side + addons;
        document.getElementById('total-price').innerText = total;
    }

    function submitOrder() {
        const rawNameVal = document.getElementById('user-name').value;
        if (!rawNameVal) {
            alert("請先選擇姓名！");
            return;
        }

        const [name, dept] = rawNameVal.split('|');
        const isAttend = document.querySelector('input[name="attendance"]:checked').value === 'attend';
        let nowStr = getCurrentTimeStr();
        let orderData = {};

        if (!isAttend) {
            orderData = {
                name: name,
                dept: dept,
                isAttend: false,
                mainDish: "不出席",
                soupBase: "-",
                sideDish: "-",
                addOns: "無",
                details: "不參加 / 不出席",
                total: 0,
                table: "",
                paid: false,
                createdAt: ordersMap[name] ? ordersMap[name].createdAt : nowStr,
                updatedAt: ordersMap[name] ? nowStr : null
            };
        } else {
            const mainSelect = document.getElementById('main-dish');
            const mainText = mainSelect.options[mainSelect.selectedIndex].text.split(' (')[0];
            
            const soupSelect = document.getElementById('soup-base');
            const soupText = soupSelect.options[soupSelect.selectedIndex].text.split(' (')[0];
            
            const sideSelect = document.getElementById('side-dish');
            const sideText = sideSelect.options[sideSelect.selectedIndex].text.split(' (')[0];

            let addonNames = [];
            document.querySelectorAll('.addon-cb:checked').forEach(cb => {
                addonNames.push(`${cb.getAttribute('data-name')} $${cb.value}`);
            });

            let addonString = addonNames.length > 0 ? " + (加點: " + addonNames.join(", ") + ")" : "";
            let details = `${mainText} + ${soupText} + ${sideText}${addonString}`;
            let total = parseInt(document.getElementById('total-price').innerText);

            orderData = {
                name: name,
                dept: dept,
                isAttend: true,
                mainDish: mainText,
                soupBase: soupText,
                sideDish: sideText,
                addOns: addonNames.join(", ") || "無",
                details: details,
                total: total,
                table: ordersMap[name] ? (ordersMap[name].table || "") : "",
                paid: ordersMap[name] ? (ordersMap[name].paid || false) : false,
                createdAt: ordersMap[name] ? ordersMap[name].createdAt : nowStr,
                updatedAt: ordersMap[name] ? nowStr : null
            };
        }

        ordersMap[name] = orderData;

        if (isFirebaseReady) {
            db.collection("hotpot_orders").doc(name).set(orderData).then(() => {
                alert(`${name} 登記內容已成功儲存至雲端！`);
                resetForm();
                switchTab('list');
            }).catch(err => {
                alert("雲端儲存失敗：", err);
            });
        } else {
            alert(`${name} 登記成功！`);
            resetForm();
            switchTab('list');
        }
    }

    function renderPublicList() {
        const container = document.getElementById('order-list-container');
        container.innerHTML = "";

        let hasData = false;

        masterRoster.forEach(m => {
            const order = ordersMap[m.name];
            if (!order) return;

            hasData = true;
            const card = document.createElement('div');
            card.className = 'order-card';

            let timeInfo = `<div class="time-stamp">提交：${order.createdAt}`;
            if (order.updatedAt) {
                timeInfo += ` ｜ 修改：${order.updatedAt}`;
            }
            timeInfo += `</div>`;

            if (order.isAttend) {
                let badge = order.paid 
                    ? `<span class="badge-paid">已付款</span>` 
                    : `<span class="badge-unpaid">未付款</span>`;

                let tableDisplay = order.table ? `第 ${order.table} 桌` : "未分配桌號";

                card.innerHTML = `
                    <div style="display: flex; justify-content: space-between; align-items: center;">
                        <strong>${m.name} (${m.dept})</strong>
                        ${badge}
                    </div>
                    <p style="margin: 6px 0 2px 0; color: #555; font-size: 0.9rem;">${order.details}</p>
                    ${timeInfo}
                    <div style="text-align: right; font-weight: bold; color: var(--primary); margin-top: 4px;">
                        總金額：$${order.total} (${tableDisplay})
                    </div>
                `;
            } else {
                card.innerHTML = `
                    <div style="display: flex; justify-content: space-between; align-items: center;">
                        <strong style="color: #718096;">${m.name} (${m.dept})</strong>
                        <span class="badge-absent">不出席</span>
                    </div>
                    <p style="margin: 6px 0 2px 0; color: #a0aec0; font-style: italic; font-size: 0.9rem;">不參加聚餐活動</p>
                    ${timeInfo}
                `;
            }
            container.appendChild(card);
        });

        if (!hasData) {
            container.innerHTML = "<p style='color:#888; text-align:center; padding:30px;'>目前尚無同仁完成登記。</p>";
        }
    }

    function renderAdminPanel() {
        const container = document.getElementById('admin-order-list');
        container.innerHTML = "";

        const filterVal = document.getElementById('admin-filter').value;

        let sortedRoster = masterRoster.map(m => {
            const order = ordersMap[m.name];
            let status = "unsubmitted";
            let rank = 3;

            if (order) {
                if (order.isAttend) {
                    status = "attended";
                    rank = 1;
                } else {
                    status = "absent";
                    rank = 2;
                }
            }

            return { staff: m, order: order, status: status, rank: rank };
        });

        sortedRoster.sort((a, b) => a.rank - b.rank);

        let renderedCount = 0;

        sortedRoster.forEach(item => {
            const m = item.staff;
            const order = item.order;
            const status = item.status;

            if (filterVal !== "all" && filterVal !== status) {
                return;
            }

            renderedCount++;
            let card = document.createElement('div');
            card.className = 'order-card';

            if (order) {
                let timeInfo = `<div class="time-stamp">提交：${order.createdAt}`;
                if (order.updatedAt) {
                    timeInfo += ` ｜ 修改：${order.updatedAt}`;
                }
                timeInfo += `</div>`;

                if (order.isAttend) {
                    card.innerHTML = `
                        <div style="display: flex; justify-content: space-between; align-items: center;">
                            <strong>${m.name} (${m.dept})</strong>
                            <div>
                                <span class="${order.paid ? 'badge-paid' : 'badge-unpaid'}" onclick="togglePayment('${m.name}')">
                                    ${order.paid ? '已付款 (點擊切換)' : '未付款 (點擊切換)'}
                                </span>
                                <button class="btn btn-danger" style="padding: 2px 8px; font-size: 0.75rem; margin-left: 8px;" onclick="deleteOrder('${m.name}')">清除紀錄</button>
                            </div>
                        </div>
                        <p style="margin: 6px 0 2px 0; color: #555; font-size: 0.9rem;">${order.details}</p>
                        ${timeInfo}
                        <div class="admin-controls">
                            <label style="font-size: 0.85rem; font-weight: bold;">桌號：</label>
                            <input type="text" value="${order.table || ''}" placeholder="例如: 1 或 A2" style="width: 110px; padding: 4px 8px; font-size: 0.88rem; border: 1px solid var(--border); border-radius: 6px;" oninput="changeTable('${m.name}', this.value)">
                            <span style="margin-left: auto; font-weight: bold; color: var(--primary);">總金額：$${order.total}</span>
                        </div>
                    `;
                } else {
                    card.innerHTML = `
                        <div style="display: flex; justify-content: space-between; align-items: center;">
                            <strong style="color: #718096;">${m.name} (${m.dept})</strong>
                            <div>
                                <span class="badge-absent">不出席</span>
                                <button class="btn btn-danger" style="padding: 2px 8px; font-size: 0.75rem; margin-left: 8px;" onclick="deleteOrder('${m.name}')">清除紀錄</button>
                            </div>
                        </div>
                        <p style="margin: 6px 0 2px 0; color: #a0aec0; font-style: italic; font-size: 0.9rem;">不參加聚餐活動</p>
                        ${timeInfo}
                    `;
                }
            } else {
                card.innerHTML = `
                    <div style="display: flex; justify-content: space-between; align-items: center;">
                        <strong style="color: #718096;">${m.name} (${m.dept})</strong>
                        <div>
                            <span class="badge-unorder">未填寫</span>
                            <button class="btn btn-danger" style="padding: 2px 8px; font-size: 0.75rem; margin-left: 8px;" onclick="removeStaffFromRoster('${m.name}')">移除此人</button>
                        </div>
                    </div>
                    <p style="margin: 6px 0 2px 0; color: #a0aec0; font-style: italic; font-size: 0.9rem;">尚未完成點餐登記</p>
                `;
            }
            container.appendChild(card);
        });

        if (renderedCount === 0) {
            container.innerHTML = "<p style='color:#888; text-align:center; padding:30px;'>沒有符合該篩選條件的人員。</p>";
        }
    }

    function togglePayment(name) {
        if (ordersMap[name]) {
            ordersMap[name].paid = !ordersMap[name].paid;
            if (isFirebaseReady) {
                db.collection("hotpot_orders").doc(name).update({ paid: ordersMap[name].paid });
            }
            renderAdminPanel();
        }
    }

    function changeTable(name, val) {
        if (ordersMap[name]) {
            ordersMap[name].table = val;
            if (isFirebaseReady) {
                db.collection("hotpot_orders").doc(name).update({ table: val });
            }
        }
    }

    function deleteOrder(name) {
        if (confirm(`確定要清除 ${name} 的登記紀錄嗎？`)) {
            delete ordersMap[name];
            if (isFirebaseReady) {
                db.collection("hotpot_orders").doc(name).delete();
            }
            renderAdminPanel();
        }
    }

    function removeStaffFromRoster(name) {
        if (confirm(`確定要將 ${name} 完全從全體名單中移除嗎？`)) {
            masterRoster = masterRoster.filter(m => m.name !== name);
            delete ordersMap[name];
            if (isFirebaseReady) {
                db.collection("hotpot_orders").doc(name).delete();
            }
            initUserDropdown();
            renderAdminPanel();
        }
    }

    function toggleAdmin() {
        if (isAdminLoggedIn) {
            if (confirm("確定要登出管理員模式嗎？")) {
                isAdminLoggedIn = false;
                const loginBtn = document.getElementById('admin-login-btn');
                loginBtn.innerText = "🔑 管理員登入";
                loginBtn.style.background = "var(--primary)";
                document.getElementById('btn-tab-admin').classList.add('hidden');
                switchTab('order');
                alert("已成功登出管理員模式！");
            }
            return;
        }

        const pwd = prompt("請輸入管理員密碼：");
        if (pwd === "8888") {
            isAdminLoggedIn = true;
            const loginBtn = document.getElementById('admin-login-btn');
            loginBtn.innerText = "🔒 登出管理員";
            loginBtn.style.background = "#2b6cb0";
            document.getElementById('btn-tab-admin').classList.remove('hidden');
            alert("解鎖管理員成功！已為您開啟『⚙️ 管理員後台』分頁。");
            switchTab('admin');
        } else if (pwd !== null) {
            alert("密碼錯誤！");
        }
    }

    function addNewStaff() {
        const nameInput = document.getElementById('new-name');
        const name = nameInput.value.trim();
        const dept = document.getElementById('new-dept').value;

        if (!name) {
            alert("請輸入名字！");
            return;
        }

        if (masterRoster.some(m => m.name === name)) {
            alert("該姓名已存在於名單中！");
            return;
        }

        masterRoster.push({ name: name, dept: dept });
        initUserDropdown();

        nameInput.value = "";
        alert(`成功將 ${name} (${dept}) 加入名單！`);
        renderAdminPanel();
    }

    function copyUnsubmitted() {
        const unsubmitted = masterRoster.filter(m => !ordersMap[m.name]);
        const namesOnly = unsubmitted.map(m => m.name).join('、');
        
        if (!namesOnly) {
            alert("太棒了！全員皆已完成登記！");
            return;
        }

        navigator.clipboard.writeText(`【115Q3斗六廠廠聚】尚未登記同仁提醒：\n${namesOnly}\n請大家抽空點擊連結完成登記唷！`);
        alert("未登記催填文字已複製到剪貼簿，可直接貼至 Line 群組！");
    }

    function exportToExcel() {
        let csvContent = "\uFEFF桌號,英文名字,主餐,湯底,附餐,單點加購,金額\n";
        let hasData = false;

        masterRoster.forEach(m => {
            const order = ordersMap[m.name];
            if (order && order.isAttend) {
                hasData = true;
                let tableVal = order.table ? order.table : "未分配";
                let nameVal = m.name;
                let mainVal = order.mainDish || "";
                let soupVal = order.soupBase || "";
                let sideVal = order.sideDish || "";
                let addonVal = order.addOns || "無";
                let totalVal = order.total || 0;

                csvContent += `"${tableVal}","${nameVal}","${mainVal}","${soupVal}","${sideVal}","${addonVal}","${totalVal}"\n`;
            }
        });

        if (!hasData) {
            alert("目前尚無完成餐點登記的紀錄可供匯出！");
            return;
        }

        const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
        const link = document.createElement("a");
        const url = URL.createObjectURL(blob);
        link.setAttribute("href", url);
        link.setAttribute("download", "115Q3斗六廠廠聚_餐點統計表.csv");
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    }

    // 初始化
    initUserDropdown();
    calculateTotal();
    renderPublicList();
    listenToDatabase();
</script>

</body>
</html>
