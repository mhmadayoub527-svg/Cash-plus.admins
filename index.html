<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>كاش بلس · لوحة الإدارة</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --panel-2: #273549;
      --text: #f8fafc;
      --muted: #94a3b8;
      --primary: #10b981;
      --primary-hover: #059669;
      --danger: #ef4444;
      --warning: #f59e0b;
      --info: #3b82f6;
      --border: #334155;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); min-height: 100vh; }
    .topbar {
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between;
      gap: 12px; padding: 14px 20px; background: var(--panel); border-bottom: 1px solid var(--border);
    }
    .brand { display: flex; align-items: center; gap: 10px; font-weight: 700; font-size: 1.1rem; }
    .status-badge {
      display: inline-flex; align-items: center; gap: 6px; padding: 5px 12px;
      border-radius: 999px; font-size: 0.85rem; background: #334155; color: #e2e8f0;
    }
    .status-badge.connected { background: rgba(16, 185, 129, 0.18); color: #34d399; border: 1px solid rgba(16, 185, 129, 0.4); }
    .container { max-width: 1100px; margin: 24px auto; padding: 0 16px; }
    .card {
      background: var(--panel); border: 1px solid var(--border); border-radius: 14px;
      padding: 20px; margin-bottom: 20px;
    }
    .login-box { max-width: 440px; margin: 40px auto; }
    h1, h2, h3 { margin-bottom: 12px; }
    p.desc { color: var(--muted); font-size: 0.92rem; margin-bottom: 16px; line-height: 1.6; }
    label { display: block; margin-bottom: 6px; font-size: 0.9rem; color: #cbd5e1; }
    input, select, textarea {
      width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid var(--border);
      background: var(--bg); color: var(--text); margin-bottom: 14px; font-size: 0.95rem;
    }
    button {
      padding: 10px 16px; border-radius: 10px; border: none; cursor: pointer;
      font-weight: 600; font-size: 0.92rem; transition: 0.15s ease;
    }
    .btn-primary { background: var(--primary); color: #06281e; width: 100%; }
    .btn-primary:hover { background: var(--primary-hover); color: #fff; }
    .btn-secondary { background: var(--panel-2); color: var(--text); border: 1px solid var(--border); }
    .btn-approve { background: #10b981; color: #052e16; }
    .btn-reject { background: #ef4444; color: #fff; }
    .stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; margin-bottom: 20px; }
    .stat-card { background: var(--panel); border: 1px solid var(--border); border-radius: 12px; padding: 16px; }
    .stat-label { color: var(--muted); font-size: 0.85rem; }
    .stat-val { font-size: 1.6rem; font-weight: 700; margin-top: 6px; }
    .tabs { display: flex; gap: 10px; margin-bottom: 16px; flex-wrap: wrap; }
    .tab-btn.active { background: var(--primary); color: #052e16; }
    .alert { padding: 12px 14px; border-radius: 10px; margin-bottom: 14px; font-size: 0.9rem; display: none; }
    .alert.error { display: block; background: rgba(239, 68, 68, 0.16); border: 1px solid rgba(239, 68, 68, 0.45); color: #fca5a5; }
    .alert.success { display: block; background: rgba(16, 185, 129, 0.16); border: 1px solid rgba(16, 185, 129, 0.45); color: #6ee7b7; }
    .item {
      background: var(--bg); border: 1px solid var(--border); border-radius: 12px;
      padding: 14px; margin-bottom: 12px;
    }
    .item-top { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; margin-bottom: 8px; }
    .badge { padding: 3px 10px; border-radius: 999px; font-size: 0.78rem; font-weight: 600; }
    .badge.pending { background: rgba(245, 158, 11, 0.2); color: #fcd34d; }
    .badge.approved, .badge.resolved { background: rgba(16, 185, 129, 0.2); color: #6ee7b7; }
    .badge.rejected { background: rgba(239, 68, 68, 0.2); color: #fca5a5; }
    .actions { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 10px; }
    .hidden { display: none !important; }
    .meta { color: var(--muted); font-size: 0.85rem; line-height: 1.5; }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand">
      <span>كاش بلس · لوحة الإدارة</span>
    </div>
    <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
      <span id="connectionStatus" class="status-badge">غير متصل</span>
      <button id="logoutBtn" class="btn-secondary hidden" onclick="logoutAdmin()">تسجيل الخروج</button>
    </div>
  </header>

  <main class="container">
    <div id="globalAlert" class="alert"></div>

    <section id="loginSection" class="card login-box">
      <h2>تسجيل دخول الإدارة</h2>
      <p class="desc">أدخل بيانات حساب الإدارة المسجّل في Firebase Authentication والمضاف في مجموعة <code>admins</code>.</p>
      <form onsubmit="handleLogin(event)">
        <label for="emailInput">البريد الإلكتروني</label>
        <input id="emailInput" type="email" value="admin.cashplus@gmail.com" required placeholder="admin.cashplus@gmail.com" />

        <label for="passwordInput">كلمة المرور</label>
        <input id="passwordInput" type="password" required placeholder="••••••••" />

        <button type="submit" class="btn-primary">دخول لوحة الإدارة</button>
      </form>
    </section>

    <section id="dashboardSection" class="hidden">
      <div class="stats">
        <div class="stat-card">
          <div class="stat-label">طلبات السحب المعلقة</div>
          <div id="pendingWithdrawalsCount" class="stat-val">0</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">إجمالي طلبات السحب</div>
          <div id="totalWithdrawalsCount" class="stat-val">0</div>
        </div>
        <div class="stat-card">
          <div class="stat-label">تذاكر الدعم الفني</div>
          <div id="ticketsCount" class="stat-val">0</div>
        </div>
      </div>

      <div class="card">
        <div class="tabs">
          <button id="tabWithdrawals" class="btn-secondary tab-btn active" onclick="switchTab('withdrawals')">طلبات السحب</button>
          <button id="tabTickets" class="btn-secondary tab-btn" onclick="switchTab('tickets')">تذاكر الدعم الفني</button>
          <button class="btn-secondary" onclick="refreshAll()">تحديث البيانات</button>
        </div>

        <div id="withdrawalsPanel">
          <h3>طلبات السحب</h3>
          <select id="withdrawalFilter" onchange="renderWithdrawals()">
            <option value="all">جميع الحالات</option>
            <option value="pending">قيد الانتظار (pending)</option>
            <option value="approved">مقبولة (approved)</option>
            <option value="rejected">مرفوضة (rejected)</option>
          </select>
          <div id="withdrawalsList"></div>
        </div>

        <div id="ticketsPanel" class="hidden">
          <h3>تذاكر الدعم الفني</h3>
          <div id="ticketsList"></div>
        </div>
      </div>
    </section>
  </main>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import {
      getAuth, signInWithEmailAndPassword, signOut, onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
    import {
      getFirestore, collection, getDocs, doc, getDoc, updateDoc
    } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

    const firebaseConfig = {
      apiKey: "AIzaSyDemoCashPlusAdminKey2026_ExampleOnly",
      authDomain: "cash-plus-demo-2026.firebaseapp.com",
      projectId: "cash-plus-demo-2026",
      storageBucket: "cash-plus-demo-2026.appspot.com",
      messagingSenderId: "984321098765",
      appId: "1:984321098765:web:a1b2c3d4e5f60718293a4b"
    };

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    let withdrawalsCache = [];
    let ticketsCache = [];

    function showAlert(message, type = "error") {
      const el = document.getElementById("globalAlert");
      el.textContent = message;
      el.className = `alert ${type}`;
    }

    function clearAlert() {
      const el = document.getElementById("globalAlert");
      el.className = "alert";
      el.textContent = "";
    }

    window.handleLogin = async function (e) {
      e.preventDefault();
      clearAlert();
      const email = document.getElementById("emailInput").value.trim();
      const password = document.getElementById("passwordInput").value;
      try {
        await signInWithEmailAndPassword(auth, email, password);
      } catch (err) {
        showAlert("فشل تسجيل الدخول: " + (err.message || err.code), "error");
      }
    };

    window.logoutAdmin = async function () {
      await signOut(auth);
    };

    window.switchTab = function (tab) {
      const wPanel = document.getElementById("withdrawalsPanel");
      const tPanel = document.getElementById("ticketsPanel");
      const wBtn = document.getElementById("tabWithdrawals");
      const tBtn = document.getElementById("tabTickets");
      if (tab === "withdrawals") {
        wPanel.classList.remove("hidden");
        tPanel.classList.add("hidden");
        wBtn.classList.add("active");
        tBtn.classList.remove("active");
      } else {
        tPanel.classList.remove("hidden");
        wPanel.classList.add("hidden");
        tBtn.classList.add("active");
        wBtn.classList.remove("active");
      }
    };

    async function verifyAdminAccess(user) {
      if (!user || !user.email) return false;
      const adminRef = doc(db, "admins", user.email);
      const snap = await getDoc(adminRef);
      return snap.exists();
    }

    window.refreshAll = async function () {
      clearAlert();
      try {
        const wSnap = await getDocs(collection(db, "withdrawals"));
        withdrawalsCache = wSnap.docs.map(d => ({ id: d.id, ...d.data() }));

        const tSnap = await getDocs(collection(db, "support_tickets"));
        ticketsCache = tSnap.docs.map(d => ({ id: d.id, ...d.data() }));

        document.getElementById("totalWithdrawalsCount").textContent = withdrawalsCache.length;
        document.getElementById("pendingWithdrawalsCount").textContent =
          withdrawalsCache.filter(w => (w.status || "pending") === "pending").length;
        document.getElementById("ticketsCount").textContent = ticketsCache.length;

        renderWithdrawals();
        renderTickets();
      } catch (err) {
        showAlert("خطأ أثناء قراءة البيانات من Firestore: " + (err.message || err.code), "error");
      }
    };

    window.renderWithdrawals = function () {
      const filter = document.getElementById("withdrawalFilter").value;
      const list = document.getElementById("withdrawalsList");
      const items = withdrawalsCache.filter(w => filter === "all" || (w.status || "pending") === filter);

      if (!items.length) {
        list.innerHTML = `<p class="meta">لا توجد طلبات سحب مطابقة للعرض حالياً.</p>`;
        return;
      }

      list.innerHTML = items.map(item => {
        const status = item.status || "pending";
        return `
          <div class="item">
            <div class="item-top">
              <strong>طلب #${item.id}</strong>
              <span class="badge ${status}">${status}</span>
            </div>
            <div class="meta">
              المستخدم: ${item.uid || "-"} | المبلغ: ${item.amount ?? "-"} | الطريقة: ${item.method || "-"} | الحساب: ${item.account || "-"}
            </div>
            <div class="actions">
              <button class="btn-approve" onclick="updateWithdrawalStatus('${item.id}', 'approved')">قبول</button>
              <button class="btn-reject" onclick="updateWithdrawalStatus('${item.id}', 'rejected')">رفض</button>
            </div>
          </div>
        `;
      }).join("");
    };

    window.updateWithdrawalStatus = async function (id, newStatus) {
      clearAlert();
      try {
        await updateDoc(doc(db, "withdrawals", id), { status: newStatus });
        showAlert(`تم تحديث حالة الطلب #${id} إلى ${newStatus}.`, "success");
        await refreshAll();
      } catch (err) {
        showAlert("تعذر تحديث حالة الطلب: " + (err.message || err.code), "error");
      }
    };

    window.renderTickets = function () {
      const list = document.getElementById("ticketsList");
      if (!ticketsCache.length) {
        list.innerHTML = `<p class="meta">لا توجد تذاكر دعم فني حالياً.</p>`;
        return;
      }

      list.innerHTML = ticketsCache.map(t => {
        const status = t.status || "open";
        return `
          <div class="item">
            <div class="item-top">
              <strong>تذكرة #${t.id} — ${t.subject || "بدون عنوان"}</strong>
              <span class="badge ${status === "resolved" ? "resolved" : "pending"}">${status}</span>
            </div>
            <div class="meta">المستخدم: ${t.uid || "-"}</div>
            <p style="margin:8px 0; font-size:0.93rem;">${t.message || ""}</p>
            ${t.reply ? `<div class="meta" style="color:#6ee7b7;">الرد الحالي: ${t.reply}</div>` : ""}
            <textarea id="reply_${t.id}" rows="2" placeholder="اكتب رد الإدارة هنا..."></textarea>
            <button class="btn-secondary" onclick="replyTicket('${t.id}')">إرسال الرد وحفظه</button>
          </div>
        `;
      }).join("");
    };

    window.replyTicket = async function (id) {
      clearAlert();
      const input = document.getElementById(`reply_${id}`);
      const replyText = (input ? input.value : "").trim();
      if (!replyText) {
        showAlert("يرجى كتابة نص الرد أولاً.", "error");
        return;
      }
      try {
        await updateDoc(doc(db, "support_tickets", id), {
          reply: replyText,
          status: "resolved"
        });
        showAlert(`تم حفظ الرد على التذكرة #${id}.`, "success");
        await refreshAll();
      } catch (err) {
        showAlert("تعذر إرسال الرد: " + (err.message || err.code), "error");
      }
    };

    onAuthStateChanged(auth, async (user) => {
      const statusBadge = document.getElementById("connectionStatus");
      const logoutBtn = document.getElementById("logoutBtn");
      const loginSection = document.getElementById("loginSection");
      const dashboardSection = document.getElementById("dashboardSection");

      if (!user) {
        statusBadge.textContent = "غير متصل";
        statusBadge.classList.remove("connected");
        logoutBtn.classList.add("hidden");
        loginSection.classList.remove("hidden");
        dashboardSection.classList.add("hidden");
        return;
      }

      try {
        const isAdmin = await verifyAdminAccess(user);
        if (!isAdmin) {
          showAlert("هذا الحساب غير مسجل في مجموعة admins في Firestore.", "error");
          await signOut(auth);
          return;
        }
        statusBadge.textContent = `متصل · ${user.email}`;
        statusBadge.classList.add("connected");
        logoutBtn.classList.remove("hidden");
        loginSection.classList.add("hidden");
        dashboardSection.classList.remove("hidden");
        await refreshAll();
      } catch (err) {
        showAlert("خطأ أثناء التحقق من صلاحيات الإدارة: " + (err.message || err.code), "error");
      }
    });
  </script>
</body>
</html>
