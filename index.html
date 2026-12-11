<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>روزا POS - إدارة العطور والمخزون</title>
  <meta name="theme-color" content="#0f172a" />
  <meta name="description" content="نظام نقاط البيع وإدارة المخزون والتركيبات لمتجر روزا" />
  <link rel="manifest" href='data:application/manifest+json,{"name":"روزا POS - إدارة العطور والمخزون","short_name":"روزا POS","lang":"ar","dir":"rtl","start_url":"./","display":"standalone","background_color":"#0f172a","theme_color":"#0f172a","description":"نظام نقاط البيع والمخزون والتركيبات لمتجر روزا","icons":[{"src":"data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 viewBox=%270 0 100 100%27%3E%3Crect width=%27100%27 height=%27100%27 rx=%2720%27 fill=%27%231e293b%27/%3E%3Ctext x=%2750%27 y=%2765%27 font-size=%2750%27 text-anchor=%27middle%27 fill=%27%23f8fafc%27%3ER%3C/text%3E%3C/svg%3E","sizes":"192x192","type":"image/svg+xml","purpose":"any"}]}' />
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-2: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #f59e0b;
      --accent-2: #10b981;
      --danger: #ef4444;
      --border: #334155;
    }
    * { box-sizing: border-box; font-family: Tahoma, Arial, sans-serif; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 40px;
    }
    header {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 20;
    }
    .brand { display: flex; align-items: center; gap: 10px; font-weight: bold; font-size: 18px; }
    .status-wrap { display: flex; align-items: center; gap: 8px; font-size: 13px; background: var(--card-2); padding: 6px 12px; border-radius: 999px; border: 1px solid var(--border); }
    .dot { width: 10px; height: 10px; border-radius: 50%; background: var(--danger); }
    .dot.online { background: var(--accent-2); }
    .top-actions { display: flex; gap: 8px; flex-wrap: wrap; }
    button, input, select {
      border-radius: 8px;
      border: 1px solid var(--border);
      padding: 9px 12px;
      font-size: 14px;
    }
    input, select { background: var(--card-2); color: var(--text); width: 100%; }
    button {
      background: var(--accent);
      color: #0f172a;
      font-weight: bold;
      cursor: pointer;
      border: none;
    }
    button.secondary { background: var(--card-2); color: var(--text); border: 1px solid var(--border); }
    button.success { background: var(--accent-2); color: #052e16; }
    button.danger { background: var(--danger); color: #fff; }
    .container { max-width: 1100px; margin: 16px auto; padding: 0 12px; }
    .tabs { display: flex; gap: 8px; margin-bottom: 14px; flex-wrap: wrap; }
    .tab-btn { background: var(--card); color: var(--text); border: 1px solid var(--border); }
    .tab-btn.active { background: var(--accent); color: #0f172a; border: none; }
    .panel { display: none; background: var(--card); border: 1px solid var(--border); border-radius: 12px; padding: 14px; }
    .panel.active { display: block; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 12px; }
    .item-card {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 8px;
    }
    .muted { color: var(--muted); font-size: 12px; }
    .price { color: var(--accent); font-weight: bold; font-size: 16px; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 13px; }
    th, td { border: 1px solid var(--border); padding: 8px; text-align: right; }
    th { background: var(--card-2); }
    .row { display: flex; gap: 8px; align-items: center; }
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.7);
      z-index: 50;
      align-items: center;
      justify-content: center;
      padding: 14px;
    }
    .modal-backdrop.show { display: flex; }
    .modal {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      width: 100%;
      max-width: 480px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .total-box {
      background: var(--card-2);
      border: 1px solid var(--border);
      padding: 12px;
      border-radius: 10px;
      margin-top: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 18px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <span>🌸 روزا POS</span>
      <div class="status-wrap">
        <span id="syncDot" class="dot"></span>
        <span id="syncText">جاري الاتصال...</span>
      </div>
    </div>
    <div class="top-actions">
      <button class="secondary" onclick="openCloudModal()">☁️ السحابة</button>
      <button class="secondary" onclick="openAddItemModal()">➕ صنف / خامة</button>
    </div>
  </header>

  <div class="container">
    <div class="tabs">
      <button class="tab-btn active" onclick="switchTab('pos', this)">الكاشير والبيع</button>
      <button class="tab-btn" onclick="switchTab('recipes', this)">التركيبات (BOM)</button>
      <button class="tab-btn" onclick="switchTab('inventory', this)">المخزون والخامات</button>
      <button class="tab-btn" onclick="switchTab('sales', this)">سجل الفواتير</button>
    </div>

    <!-- الكاشير -->
    <section id="tab-pos" class="panel active">
      <div class="row" style="margin-bottom: 12px; flex-wrap: wrap;">
        <input id="searchInput" placeholder="ابحث باسم العطر أو الخامة أو التركيبة..." oninput="renderPos()" style="flex: 1; min-width: 200px;" />
        <select id="categoryFilter" onchange="renderPos()" style="width: auto; min-width: 150px;">
          <option value="all">كل الأقسام</option>
          <option value="عطور وتركيبات">عطور وتركيبات</option>
          <option value="زيوت خام">زيوت خام</option>
          <option value="زجاجات وتعبئة">زجاجات وتعبئة</option>
          <option value="بخور ومستحضرات">بخور ومستحضرات</option>
        </select>
      </div>

      <div id="posGrid" class="grid"></div>

      <h3 style="margin-top: 18px;">سلة البيع الحالية</h3>
      <table>
        <thead>
          <tr>
            <th>الصنف</th>
            <th>الكمية</th>
            <th>السعر</th>
            <th>الإجمالي</th>
            <th>حذف</th>
          </tr>
        </thead>
        <tbody id="cartBody"></tbody>
      </table>

      <div class="total-box">
        <span>إجمالي الفاتورة:</span>
        <span id="cartTotal" class="price">0.00 ج.م</span>
      </div>

      <div class="row" style="margin-top: 12px; justify-content: flex-end;">
        <button class="secondary" onclick="clearCart()">تفريغ السلة</button>
        <button class="success" onclick="checkout()">إتمام البيع وخصم المخزون</button>
      </div>
    </section>

    <!-- التركيبات -->
    <section id="tab-recipes" class="panel">
      <h3>إضافة تركيبة عطرية (خصم تلقائي من الزيوت والزجاجات)</h3>
      <div class="grid" style="margin-bottom: 12px;">
        <input id="recName" placeholder="اسم التركيبة (مثال: خلطة روزا 50 مل)" />
        <input id="recPrice" type="number" step="0.01" placeholder="سعر البيع (ج.م)" />
        <select id="recOilId"></select>
        <input id="recOilQty" type="number" step="0.1" placeholder="كمية الزيت بالمل/جرام (مثال: 15)" />
        <select id="recBottleId"></select>
        <input id="recBottleQty" type="number" step="1" placeholder="عدد الزجاجات (مثال: 1)" />
      </div>
      <button onclick="addRecipe()">حفظ التركيبة</button>

      <h3 style="margin-top: 18px;">التركيبات المسجلة</h3>
      <table>
        <thead>
          <tr>
            <th>التركيبة</th>
            <th>السعر</th>
            <th>المكونات المخصومة عند البيع</th>
            <th>حذف</th>
          </tr>
        </thead>
        <tbody id="recipesBody"></tbody>
      </table>
    </section>

    <!-- المخزون -->
    <section id="tab-inventory" class="panel">
      <h3>المخزون والمواد الخام</h3>
      <table>
        <thead>
          <tr>
            <th>الاسم</th>
            <th>القسم</th>
            <th>الرصيد الحالي</th>
            <th>الوحدة</th>
            <th>سعر الوحدة</th>
            <th>تعديل رصيد</th>
          </tr>
        </thead>
        <tbody id="inventoryBody"></tbody>
      </table>
    </section>

    <!-- الفواتير -->
    <section id="tab-sales" class="panel">
      <h3>سجل الفواتير والمبيعات</h3>
      <table>
        <thead>
          <tr>
            <th>رقم الفاتورة</th>
            <th>التاريخ</th>
            <th>الأصناف</th>
            <th>الإجمالي</th>
          </tr>
        </thead>
        <tbody id="salesBody"></tbody>
      </table>
    </section>
  </div>

  <!-- نافذة السحابة -->
  <div id="cloudModal" class="modal-backdrop">
    <div class="modal">
      <h3>إعدادات المزامنة السحابية (Firebase)</h3>
      <label class="muted">رابط قاعدة البيانات (Database URL)</label>
      <input id="dbUrlInput" placeholder="https://rosa-pos-default-rtdb.firebaseio.com/" />
      <label class="muted">رابط الربط السريع للأجهزة الأخرى</label>
      <input id="quickLinkInput" readonly />
      <div class="row">
        <button class="secondary" onclick="copyQuickLink()">نسخ رابط الربط السريع</button>
        <button class="success" onclick="saveCloudConfig()">حفظ وتفعيل المزامنة الحية</button>
      </div>
      <button class="secondary" onclick="closeModal('cloudModal')">إغلاق</button>
    </div>
  </div>

  <!-- نافذة إضافة صنف/خامة -->
  <div id="addItemModal" class="modal-backdrop">
    <div class="modal">
      <h3>إضافة صنف أو مادة خام جديدة</h3>
      <input id="newItemName" placeholder="اسم الصنف (مثال: زيت صندل أو زجاجة 100 مل)" />
      <select id="newItemCat">
        <option value="زيوت خام">زيوت خام</option>
        <option value="زجاجات وتعبئة">زجاجات وتعبئة</option>
        <option value="عطور وتركيبات">عطور وتركيبات</option>
        <option value="بخور ومستحضرات">بخور ومستحضرات</option>
      </select>
      <select id="newItemUnit">
        <option value="مل">مل</option>
        <option value="جرام">جرام</option>
        <option value="قطعة">قطعة</option>
        <option value="لتر">لتر</option>
        <option value="كجم">كجم</option>
      </select>
      <input id="newItemStock" type="number" step="0.1" placeholder="الرصيد الابتدائي" />
      <input id="newItemPrice" type="number" step="0.01" placeholder="سعر البيع (ج.م)" />
      <div class="row">
        <button class="success" onclick="createItem()">حفظ الصنف</button>
        <button class="secondary" onclick="closeModal('addItemModal')">إلغاء</button>
      </div>
    </div>
  </div>

  <script>
    const DEFAULT_DB_URL = "https://rosa-pos-default-rtdb.firebaseio.com/";

    const defaultState = {
      items: [
        { id: "oil-1", name: "زيت عود كمبودي", category: "زيوت خام", unit: "مل", stock: 500, price: 25 },
        { id: "oil-2", name: "زيت ورد طائفي", category: "زيوت خام", unit: "مل", stock: 400, price: 18 },
        { id: "bot-1", name: "زجاجة فاخرة 50 مل", category: "زجاجات وتعبئة", unit: "قطعة", stock: 120, price: 15 },
        { id: "prd-1", name: "معمول روزا فاخر", category: "بخور ومستحضرات", unit: "جرام", stock: 1000, price: 3 }
      ],
      recipes: [
        {
          id: "rec-1",
          name: "تركيبة روزا الملكية 50 مل",
          price: 220,
          components: [
            { itemId: "oil-1", qty: 15 },
            { itemId: "oil-2", qty: 10 },
            { itemId: "bot-1", qty: 1 }
          ]
        }
      ],
      sales: []
    };

    let state = loadLocalState();
    let cart = [];
    let pollTimer = null;

    function getDbUrl() {
      const params = new URLSearchParams(window.location.search);
      const fromUrl = params.get("db");
      if (fromUrl) {
        localStorage.setItem("rosa_db_url", fromUrl);
      }
      return (localStorage.getItem("rosa_db_url") || DEFAULT_DB_URL).trim().replace(/\/+$/, "");
    }

    function loadLocalState() {
      try {
        const raw = localStorage.getItem("rosa_pos_state");
        return raw ? JSON.parse(raw) : structuredClone(defaultState);
      } catch {
        return structuredClone(defaultState);
      }
    }

    function saveLocalState() {
      localStorage.setItem("rosa_pos_state", JSON.stringify(state));
    }

    async function syncToCloud() {
      const baseUrl = getDbUrl();
      if (!baseUrl) return;
      try {
        const res = await fetch(`${baseUrl}/rosa_pos.json`, {
          method: "PUT",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(state)
        });
        setSyncStatus(res.ok);
      } catch {
        setSyncStatus(false);
      }
    }

    async function pullFromCloud() {
      const baseUrl = getDbUrl();
      if (!baseUrl) return;
      try {
        const res = await fetch(`${baseUrl}/rosa_pos.json`);
        if (!res.ok) return setSyncStatus(false);
        const data = await res.json();
        if (data && Array.isArray(data.items)) {
          state = {
            items: data.items || [],
            recipes: data.recipes || [],
            sales: data.sales || []
          };
          saveLocalState();
          renderAll();
        }
        setSyncStatus(true);
      } catch {
        setSyncStatus(false);
      }
    }

    function setSyncStatus(online) {
      const dot = document.getElementById("syncDot");
      const txt = document.getElementById("syncText");
      if (online) {
        dot.classList.add("online");
        txt.textContent = "متصل أونلاين لحظياً";
      } else {
        dot.classList.remove("online");
        txt.textContent = "وضع محلي / تحقق من الاتصال";
      }
    }

    function persistAndRender() {
      saveLocalState();
      renderAll();
      syncToCloud();
    }

    function switchTab(tabName, btn) {
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
      btn.classList.add("active");
      document.getElementById(`tab-${tabName}`).classList.add("active");
    }

    function renderPos() {
      const q = (document.getElementById("searchInput").value || "").trim().toLowerCase();
      const cat = document.getElementById("categoryFilter").value;
      const grid = document.getElementById("posGrid");
      grid.innerHTML = "";

      const entries = [
        ...state.recipes.map(r => ({
          id: r.id,
          kind: "recipe",
          name: r.name,
          category: "عطور وتركيبات",
          unit: "تركيبة",
          stockText: "خصم تلقائي للمكونات",
          price: Number(r.price || 0)
        })),
        ...state.items.map(i => ({
          id: i.id,
          kind: "item",
          name: i.name,
          category: i.category || "زيوت خام",
          unit: i.unit || "قطعة",
          stockText: `الرصيد: ${i.stock} ${i.unit}`,
          price: Number(i.price || 0)
        }))
      ].filter(x => {
        const matchesCat = cat === "all" || x.category === cat;
        const matchesQ = !q || x.name.toLowerCase().includes(q) || x.category.toLowerCase().includes(q);
        return matchesCat && matchesQ;
      });

      entries.forEach(entry => {
        const card = document.createElement("div");
        card.className = "item-card";
        card.innerHTML = `
          <div>
            <div style="font-weight:bold;">${escapeHtml(entry.name)}</div>
            <div class="muted">${escapeHtml(entry.category)} • ${escapeHtml(entry.stockText)}</div>
          </div>
          <div class="row" style="justify-content: space-between;">
            <span class="price">${entry.price.toFixed(2)} ج.م</span>
            <button onclick="addToCart('${entry.kind}', '${entry.id}')">+ إضافة</button>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    function addToCart(kind, id) {
      const existing = cart.find(c => c.kind === kind && c.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        if (kind === "recipe") {
          const r = state.recipes.find(x => x.id === id);
          if (!r) return;
          cart.push({ kind, id, name: r.name, price: Number(r.price || 0), qty: 1 });
        } else {
          const i = state.items.find(x => x.id === id);
          if (!i) return;
          cart.push({ kind, id, name: i.name, price: Number(i.price || 0), qty: 1 });
        }
      }
      renderCart();
    }

    function renderCart() {
      const body = document.getElementById("cartBody");
      body.innerHTML = "";
      let total = 0;

      cart.forEach((c, idx) => {
        const line = c.qty * c.price;
        total += line;
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${escapeHtml(c.name)}</td>
          <td><input type="number" min="0.1" step="0.1" value="${c.qty}" onchange="updateCartQty(${idx}, this.value)" style="width: 80px;" /></td>
          <td>${c.price.toFixed(2)}</td>
          <td>${line.toFixed(2)}</td>
          <td><button class="danger" onclick="removeCartItem(${idx})">حذف</button></td>
        `;
        body.appendChild(tr);
      });

      document.getElementById("cartTotal").textContent = `${total.toFixed(2)} ج.م`;
    }

    function updateCartQty(idx, val) {
      const num = parseFloat(val);
      if (!num || num <= 0) return removeCartItem(idx);
      cart[idx].qty = num;
      renderCart();
    }

    function removeCartItem(idx) {
      cart.splice(idx, 1);
      renderCart();
    }

    function clearCart() {
      cart = [];
      renderCart();
    }

    function checkout() {
      if (!cart.length) return alert("السلة فارغة.");
      let total = 0;

      cart.forEach(c => {
        total += c.qty * c.price;
        if (c.kind === "item") {
          const item = state.items.find(x => x.id === c.id);
          if (item) item.stock = Math.max(0, Number((item.stock - c.qty).toFixed(2)));
        } else if (c.kind === "recipe") {
          const rec = state.recipes.find(x => x.id === c.id);
          if (rec && Array.isArray(rec.components)) {
            rec.components.forEach(comp => {
              const rawItem = state.items.find(x => x.id === comp.itemId);
              if (rawItem) {
                const deduct = comp.qty * c.qty;
                rawItem.stock = Math.max(0, Number((rawItem.stock - deduct).toFixed(2)));
              }
            });
          }
        }
      });

      state.sales.unshift({
        id: "INV-" + Date.now().toString().slice(-6),
        date: new Date().toLocaleString("ar-EG"),
        itemsSummary: cart.map(c => `${c.name} (${c.qty})`).join("، "),
        total
      });

      cart = [];
      renderCart();
      persistAndRender();
      alert("تم تسجيل الفاتورة وخصم المخزون بنجاح.");
    }

    function renderRecipeSelects() {
      const oilSel = document.getElementById("recOilId");
      const botSel = document.getElementById("recBottleId");
      const optionsHtml = state.items.map(i => `<option value="${i.id}">${escapeHtml(i.name)} (${i.stock} ${i.unit})</option>`).join("");
      oilSel.innerHTML = `<option value="">اختر مادة خام / زيت</option>` + optionsHtml;
      botSel.innerHTML = `<option value="">اختر زجاجة أو مكون إضافي</option>` + optionsHtml;
    }

    function addRecipe() {
      const name = document.getElementById("recName").value.trim();
      const price = parseFloat(document.getElementById("recPrice").value);
      const oilId = document.getElementById("recOilId").value;
      const oilQty = parseFloat(
