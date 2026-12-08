# money-mind-ai
AI-powered personal finance management web app in ₹ INR featuring smart expense tracking, category budgets, savings goals, bill reminders, CSV/PDF reports, and a data-grounded AI money assistant.

CODE:-
```html
<!DOCTYPE html>
<html lang="en" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MONEY MIND — AI Personal Finance Management</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            navy: {
              50: '#F0F4F8',
              100: '#D9E2EC',
              200: '#BCCCDC',
              700: '#163554',
              800: '#0F2942',
              900: '#0B1F3A',
              950: '#071324'
            },
            emerald: {
              400: '#34D399',
              500: '#10B981',
              600: '#059669'
            },
            gold: {
              400: '#FBBF24',
              500: '#D4AF37',
              600: '#B8941F'
            }
          }
        }
      }
    };
  </script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <style>
    * { box-sizing: border-box; }
    body { font-family: 'Inter', system-ui, sans-serif; -webkit-tap-highlight-color: transparent; }
    .fade-in { animation: fadeIn 0.22s ease-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }
    .custom-scrollbar::-webkit-scrollbar { width: 6px; height: 6px; }
    .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.35); border-radius: 9999px; }
    @media print {
      .no-print { display: none !important; }
      body { background: #ffffff !important; color: #0B1F3A !important; }
      .print-full { width: 100% !important; max-width: 100% !important; margin: 0 !important; padding: 0 !important; }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-navy-950 dark:text-slate-100 min-h-screen transition-colors duration-200">
  <div id="app-root" class="min-h-screen flex flex-col"></div>
  <div id="modal-root"></div>
  <div id="toast-root" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <script>
    (function () {
      'use strict';

      // =========================================================================
      // 1. SAFE STORAGE & UTILITIES
      // =========================================================================
      const memoryStorage = {};
      function safeGetItem(key) {
        try {
          const val = window.localStorage.getItem(key);
          return val !== null ? val : (memoryStorage[key] || null);
        } catch (e) {
          return memoryStorage[key] || null;
        }
      }
      function safeSetItem(key, val) {
        memoryStorage[key] = val;
        try {
          window.localStorage.setItem(key, val);
        } catch (e) {
          // Fallback to in-memory only
        }
      }
      function safeRemoveItem(key) {
        delete memoryStorage[key];
        try {
          window.localStorage.removeItem(key);
        } catch (e) {}
      }

      const inrFormatter = new Intl.NumberFormat('en-IN', {
        style: 'currency',
        currency: 'INR',
        minimumFractionDigits: 0,
        maximumFractionDigits: 2
      });

      function formatINR(num) {
        const n = Number(num);
        if (!Number.isFinite(n)) return '₹0';
        return inrFormatter.format(n);
      }

      function formatCompactINR(num) {
        const n = Number(num);
        if (!Number.isFinite(n)) return '₹0';
        const abs = Math.abs(n);
        const sign = n < 0 ? '-' : '';
        if (abs >= 10000000) return sign + '₹' + (abs / 10000000).toFixed(2) + ' Cr';
        if (abs >= 100000) return sign + '₹' + (abs / 100000).toFixed(2) + ' L';
        return formatINR(n);
      }

      function escapeHTML(str) {
        return String(str == null ? '' : str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function uid(prefix = 'id') {
        return prefix + '_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2, 7);
      }

      function todayISO() {
        const d = new Date();
        const pad = (n) => String(n).padStart(2, '0');
        return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`;
      }

      function nowDateTimeLocal() {
        const d = new Date();
        const pad = (n) => String(n).padStart(2, '0');
        return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}T${pad(d.getHours())}:${pad(d.getMinutes())}`;
      }

      function currentMonthKey() {
        return todayISO().slice(0, 7);
      }

      function prevMonthKey(ym) {
        const [y, m] = ym.split('-').map(Number);
        const d = new Date(y, m - 2, 1);
        return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
      }

      function formatDateDisplay(isoStr) {
        if (!isoStr) return '';
        const d = new Date(isoStr);
        if (isNaN(d.getTime())) return isoStr;
        return d.toLocaleDateString('en-IN', { day: '2-digit', month: 'short', year: 'numeric' });
      }

      function formatTimeDisplay(isoStr) {
        if (!isoStr || !isoStr.includes('T')) return '';
        const d = new Date(isoStr);
        if (isNaN(d.getTime())) return '';
        return d.toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit' });
      }

      function hashPassword(pwd) {
        let h = 2166136261;
        for (let i = 0; i < pwd.length; i++) {
          h ^= pwd.charCodeAt(i);
          h = Math.imul(h, 16777619);
        }
        return 'mm_' + (h >>> 0).toString(16);
      }

      // =========================================================================
      // 2. DEFAULT CATEGORIES & DEMO DATA (INDIAN CONTEXT)
      // =========================================================================
      const DEFAULT_EXPENSE_CATEGORIES = [
        { id: 'Food', name: 'Food', color: '#F59E0B', icon: 'utensils' },
        { id: 'Travel', name: 'Travel', color: '#3B82F6', icon: 'car' },
        { id: 'Education', name: 'Education', color: '#8B5CF6', icon: 'book-open' },
        { id: 'Shopping', name: 'Shopping', color: '#EC4899', icon: 'shopping-bag' },
        { id: 'Bills', name: 'Bills', color: '#06B6D4', icon: 'zap' },
        { id: 'Health', name: 'Health', color: '#EF4444', icon: 'heart-pulse' },
        { id: 'Entertainment', name: 'Entertainment', color: '#A855F7', icon: 'film' },
        { id: 'Rent', name: 'Rent', color: '#0F2942', icon: 'home' },
        { id: 'Others', name: 'Others', color: '#64748B', icon: 'layers' }
      ];

      const DEFAULT_INCOME_CATEGORIES = [
        { id: 'Salary', name: 'Salary', color: '#10B981', icon: 'briefcase' },
        { id: 'Freelance', name: 'Freelance', color: '#059669', icon: 'laptop' },
        { id: 'Business', name: 'Business', color: '#0EA5E9', icon: 'building-2' },
        { id: 'Investments', name: 'Investments', color: '#D4AF37', icon: 'trending-up' },
        { id: 'Others', name: 'Others', color: '#64748B', icon: 'plus-circle' }
      ];

      function buildDemoData() {
        const now = new Date();
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, '0');
        const prev = prevMonthKey(`${y}-${m}`);
        const prev2 = prevMonthKey(prev);
        const day = (d) => `${y}-${m}-${String(Math.min(d, now.getDate() || 28)).padStart(2, '0')}`;

        const transactions = [
          { id: uid('tx'), type: 'income', amount: 85000, category: 'Salary', title: 'Monthly Tech Salary', date: `${y}-${m}-01T10:00`, recurring: true, frequency: 'Monthly', notes: 'Credited to primary account', receipt: null },
          { id: uid('tx'), type: 'income', amount: 18500, category: 'Freelance', title: 'UI/UX Consulting Sprint', date: `${y}-${m}-04T16:30`, recurring: false, frequency: 'Monthly', notes: 'Design milestone', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 18000, category: 'Rent', title: '2BHK Apartment Rent', date: `${y}-${m}-02T09:15`, recurring: true, frequency: 'Monthly', notes: 'Monthly house rent', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 2450, category: 'Bills', title: 'TANGEDCO Electricity Bill', date: `${y}-${m}-03T11:20`, recurring: true, frequency: 'Monthly', notes: 'Monthly power', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 999, category: 'Bills', title: 'ACT Fibernet Broadband', date: `${y}-${m}-03T11:25`, recurring: true, frequency: 'Monthly', notes: '150 Mbps fiber plan', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 1850, category: 'Food', title: 'BigBasket Weekly Groceries', date: `${y}-${m}-05T18:40`, recurring: false, frequency: 'Weekly', notes: 'Vegetables, dairy, staples', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 650, category: 'Food', title: 'South Indian Dinner & Filter Coffee', date: `${day(now.getDate())}T20:10`, recurring: false, frequency: 'Monthly', notes: 'Family dinner', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 1420, category: 'Travel', title: 'Metro Card & Fuel Refill', date: `${y}-${m}-06T08:45`, recurring: false, frequency: 'Monthly', notes: 'Commute expenses', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 3200, category: 'Shopping', title: 'Winter Cotton Shirts', date: `${y}-${m}-06T17:15`, recurring: false, frequency: 'Monthly', notes: 'Apparel', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 1200, category: 'Health', title: 'Apollo Pharmacy & Vitamins', date: `${y}-${m}-07T14:10`, recurring: false, frequency: 'Monthly', notes: 'Monthly supplements', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 649, category: 'Entertainment', title: 'Netflix & Spotify Family', date: `${y}-${m}-04T09:00`, recurring: true, frequency: 'Monthly', notes: 'OTT & music', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 2800, category: 'Education', title: 'AI & Python Certification Course', date: `${y}-${m}-05T12:00`, recurring: false, frequency: 'Monthly', notes: 'Upskilling', receipt: null },

          // Previous Month Data
          { id: uid('tx'), type: 'income', amount: 85000, category: 'Salary', title: 'Monthly Tech Salary', date: `${prev}-01T10:00`, recurring: true, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 18000, category: 'Rent', title: '2BHK Apartment Rent', date: `${prev}-02T09:15`, recurring: true, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 5400, category: 'Food', title: 'Groceries & Dining Out', date: `${prev}-14T19:00`, recurring: false, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 3100, category: 'Travel', title: 'Cab & Fuel', date: `${prev}-18T11:30`, recurring: false, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 4200, category: 'Shopping', title: 'Home Essentials', date: `${prev}-21T16:00`, recurring: false, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 3600, category: 'Bills', title: 'Utilities & Mobile', date: `${prev}-08T10:30`, recurring: true, frequency: 'Monthly', notes: '', receipt: null },

          // Two Months Ago
          { id: uid('tx'), type: 'income', amount: 82000, category: 'Salary', title: 'Monthly Tech Salary', date: `${prev2}-01T10:00`, recurring: true, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 18000, category: 'Rent', title: '2BHK Apartment Rent', date: `${prev2}-02T09:15`, recurring: true, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 4900, category: 'Food', title: 'Monthly Food & Groceries', date: `${prev2}-15T18:00`, recurring: false, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 6500, category: 'Shopping', title: 'Festive Shopping', date: `${prev2}-20T17:00`, recurring: false, frequency: 'Monthly', notes: '', receipt: null },
          { id: uid('tx'), type: 'expense', amount: 3400, category: 'Bills', title: 'Electricity & Fiber', date: `${prev2}-07T10:00`, recurring: true, frequency: 'Monthly', notes: '', receipt: null }
        ];

        const budgets = [
          { id: uid('b'), category: 'Food', limit: 6000, month: `${y}-${m}` },
          { id: uid('b'), category: 'Travel', limit: 3500, month: `${y}-${m}` },
          { id: uid('b'), category: 'Shopping', limit: 4000, month: `${y}-${m}` },
          { id: uid('b'), category: 'Bills', limit: 4500, month: `${y}-${m}` },
          { id: uid('b'), category: 'Rent', limit: 18000, month: `${y}-${m}` },
          { id: uid('b'), category: 'Entertainment', limit: 1500, month: `${y}-${m}` }
        ];

        const goals = [
          { id: uid('g'), title: 'Emergency Fund (6 Months)', target: 300000, saved: 145000, deadline: `${y + 1}-09-30`, category: 'Safety Net' },
          { id: uid('g'), title: 'Family Goa & Kerala Trip', target: 60000, saved: 28000, deadline: `${y + 1}-04-15`, category: 'Travel' },
          { id: uid('g'), title: 'MacBook / Work Workstation', target: 120000, saved: 75000, deadline: `${y + 1}-06-01`, category: 'Equipment' }
        ];

        const bills = [
          { id: uid('bill'), title: 'Mobile Recharge (Jio 5G)', category: 'Mobile recharge', amount: 719, dueDate: `${y}-${m}-15`, frequency: 'Monthly', paid: false },
          { id: uid('bill'), title: 'Electricity Bill', category: 'Electricity bills', amount: 2450, dueDate: `${y}-${m}-05`, frequency: 'Monthly', paid: true },
          { id: uid('bill'), title: 'Home Broadband (ACT)', category: 'Internet bills', amount: 999, dueDate: `${y}-${m}-12`, frequency: 'Monthly', paid: false },
          { id: uid('bill'), title: 'Netflix + Spotify', category: 'OTT subscriptions', amount: 649, dueDate: `${y}-${m}-20`, frequency: 'Monthly', paid: false },
          { id: uid('bill'), title: 'Education / Bike EMI', category: 'Loan repayment', amount: 6500, dueDate: `${y}-${m}-10`, frequency: 'Monthly', paid: false }
        ];

        return {
          transactions,
          budgets,
          goals,
          bills,
          customCategories: [],
          openingBalance: 142500,
          persona: 'Salaried Employee'
        };
      }

      function buildEmptyData() {
        return {
          transactions: [],
          budgets: [],
          goals: [],
          bills: [],
          customCategories: [],
          openingBalance: 0,
          persona: 'Salaried Employee'
        };
      }

      // =========================================================================
      // 3. APPLICATION STATE
      // =========================================================================
      const state = {
        user: null,
        activeTab: 'home',
        subView: null,
        darkMode: safeGetItem('mm_theme') === 'dark',
        data: buildEmptyData(),
        txFilters: {
          search: '',
          type: 'all',
          category: 'all',
          month: currentMonthKey(),
          sort: 'date_desc'
        },
        reportPeriod: 'monthly',
        aiMessages: [],
        geminiApiKey: '',
        charts: {}
      };

      // =========================================================================
      // 4. AUTHENTICATION & DATA ISOLATION
      // =========================================================================
      function getUsersRegistry() {
        try {
          return JSON.parse(safeGetItem('mm_users') || '[]');
        } catch (e) {
          return [];
        }
      }

      function saveUsersRegistry(users) {
        safeSetItem('mm_users', JSON.stringify(users));
      }

      function loadUserData(userId, isDemo) {
        const raw = safeGetItem('mm_data_' + userId);
        if (raw) {
          try {
            const parsed = JSON.parse(raw);
            return {
              transactions: parsed.transactions || [],
              budgets: parsed.budgets || [],
              goals: parsed.goals || [],
              bills: parsed.bills || [],
              customCategories: parsed.customCategories || [],
              openingBalance: Number(parsed.openingBalance || 0),
              persona: parsed.persona || 'Salaried Employee'
            };
          } catch (e) {}
        }
        return isDemo ? buildDemoData() : buildEmptyData();
      }

      function persistData() {
        if (!state.user) return;
        safeSetItem('mm_data_' + state.user.id, JSON.stringify(state.data));
      }

      function initAuthSession() {
        const sessionRaw = safeGetItem('mm_session');
        if (sessionRaw) {
          try {
            const sess = JSON.parse(sessionRaw);
            if (sess && sess.id) {
              state.user = sess;
              state.data = loadUserData(sess.id, sess.isDemo);
              initDefaultAIMessages();
            }
          } catch (e) {}
        }
      }

      function loginDemo() {
        const demoUser = { id: 'demo_user', name: 'Aarav Sharma', email: 'demo@moneymind.in', isDemo: true };
        state.user = demoUser;
        state.data = loadUserData('demo_user', true);
        persistData();
        safeSetItem('mm_session', JSON.stringify(demoUser));
        initDefaultAIMessages();
        showToast('Signed in to Demo Mode with sample Indian rupee data.', 'success');
        render();
      }

      function signUpUser(name, email, password, persona, openingBalance) {
        const users = getUsersRegistry();
        const normalizedEmail = email.trim().toLowerCase();
        if (users.some((u) => u.email === normalizedEmail)) {
          return { ok: false, error: 'An account with this email already exists.' };
        }
        const newUser = {
          id: uid('usr'),
          name: name.trim(),
          email: normalizedEmail,
          passwordHash: hashPassword(password),
          isDemo: false
        };
        users.push(newUser);
        saveUsersRegistry(users);

        const sessionUser = { id: newUser.id, name: newUser.name, email: newUser.email, isDemo: false };
        state.user = sessionUser;
        state.data = buildEmptyData();
        state.data.persona = persona || 'Salaried Employee';
        state.data.openingBalance = Number(openingBalance) || 0;
        persistData();
        safeSetItem('mm_session', JSON.stringify(sessionUser));
        initDefaultAIMessages();
        return { ok: true };
      }

      function signInUser(email, password) {
        const users = getUsersRegistry();
        const normalizedEmail = email.trim().toLowerCase();
        const found = users.find((u) => u.email === normalizedEmail);
        if (!found || found.passwordHash !== hashPassword(password)) {
          return { ok: false, error: 'Invalid email or password.' };
        }
        const sessionUser = { id: found.id, name: found.name, email: found.email, isDemo: false };
        state.user = sessionUser;
        state.data = loadUserData(found.id, false);
        safeSetItem('mm_session', JSON.stringify(sessionUser));
        initDefaultAIMessages();
        return { ok: true };
      }

      function signOut() {
        state.user