<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>東京雪競之旅 2026</title>
    
    <!-- 引入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- 引入 React 與 ReactDOM -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    
    <!-- 引入 Babel -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    
    <!-- 引入 Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        /* iOS Safe Area & Font Settings */
        body {
            padding-top: env(safe-area-inset-top);
            padding-bottom: env(safe-area-inset-bottom);
            background-color: #FDFCF8;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        
        /* Smooth Fade In */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(5px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-in { animation: fadeIn 0.4s ease-out forwards; }
        
        /* Input Reset */
        input[type="number"]::-webkit-inner-spin-button, 
        input[type="number"]::-webkit-outer-spin-button { 
            -webkit-appearance: none; 
            margin: 0; 
        }
    </style>
</head>
<body>
    <div id="root"></div>

    <!-- 重要：Firebase 模組設定 -->
    <script type="module">
        // 匯出 Firebase SDK 供 React 使用
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
        import { getFirestore, collection, addDoc, deleteDoc, doc, onSnapshot, query, orderBy, serverTimestamp, updateDoc } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";
        
        window.firebaseApp = { initializeApp, getFirestore, collection, addDoc, deleteDoc, doc, onSnapshot, query, orderBy, serverTimestamp, updateDoc };
    </script>

    <script type="text/babel">
        const { useState, useMemo, useEffect } = React;
        
        // Icon Helper Component
        const Icon = ({ name, size = 20, className = "" }) => {
            useEffect(() => {
                if (window.lucide) window.lucide.createIcons();
            });
            return <i data-lucide={name} width={size} height={size} className={className}></i>;
        };

        const ItineraryApp = () => {
            const [activeTab, setActiveTab] = useState('schedule');
            const [currentDay, setCurrentDay] = useState(0);
            const [expandedStop, setExpandedStop] = useState(null);

            // ---------------------------------------------------------
            // 🔴 Firebase 設定區 (請將您的 Config 貼在這裡)
            // ---------------------------------------------------------
           const firebaseConfig = {
  apiKey: "AIzaSyAdV59-s0hD3mH_rIk5xVDp-_1-UoRILSI",
  authDomain: "jp-1-2fab2.firebaseapp.com",
  projectId: "jp-1-2fab2",
  storageBucket: "jp-1-2fab2.firebasestorage.app",
  messagingSenderId: "653913367866",
  appId: "1:653913367866:web:99edc2d8da93694e2a1c03",
  measurementId: "G-8Y3YF1R03Z"
};

            // ---------------------------------------------------------

            // --- 資料庫連線與狀態 ---
            const [db, setDb] = useState(null);
            const [expenses, setExpenses] = useState([]);
            const [shoppingItems, setShoppingItems] = useState([]);
            const [customStops, setCustomStops] = useState([]);

            // 初始化 Firebase
            useEffect(() => {
                if (window.firebaseApp && firebaseConfig.apiKey) {
                    try {
                        const app = window.firebaseApp.initializeApp(firebaseConfig);
                        const database = window.firebaseApp.getFirestore(app);
                        setDb(database);

                        // 監聽資料變化
                        const { collection, query, orderBy, onSnapshot } = window.firebaseApp;
                        
                        // 1. Expenses
                        const qExp = query(collection(database, 'expenses'), orderBy('timestamp', 'desc'));
                        onSnapshot(qExp, (snap) => setExpenses(snap.docs.map(d => ({ id: d.id, ...d.data() }))));

                        // 2. Shopping
                        const qShop = query(collection(database, 'shopping'), orderBy('createdAt', 'desc'));
                        onSnapshot(qShop, (snap) => setShoppingItems(snap.docs.map(d => ({ id: d.id, ...d.data() }))));

                        // 3. Stops
                        const qStop = query(collection(database, 'stops'));
                        onSnapshot(qStop, (snap) => setCustomStops(snap.docs.map(d => ({ id: d.id, isCustom: true, ...d.data() }))));

                    } catch (e) {
                        console.error("Firebase Init Error:", e);
                        alert("Firebase 設定錯誤，請檢查 index.html 中的 Config");
                    }
                } else {
                    // Fallback to LocalStorage if no Firebase Config
                    setExpenses(JSON.parse(localStorage.getItem('tokyo_expenses')) || []);
                    setShoppingItems(JSON.parse(localStorage.getItem('tokyo_shopping')) || []);
                    setCustomStops(JSON.parse(localStorage.getItem('tokyo_stops')) || []);
                }
            }, []);

            // LocalStorage Fallback Saver
            useEffect(() => { if (!db) localStorage.setItem('tokyo_expenses', JSON.stringify(expenses)); }, [expenses, db]);
            useEffect(() => { if (!db) localStorage.setItem('tokyo_shopping', JSON.stringify(shoppingItems)); }, [shoppingItems, db]);
            useEffect(() => { if (!db) localStorage.setItem('tokyo_stops', JSON.stringify(customStops)); }, [customStops, db]);

            // --- STATE ---
            const members = ['勢鉉', '筱芳'];
            const [exchangeRate, setExchangeRate] = useState(0.22);
            const [lastUpdated, setLastUpdated] = useState(null);
            const [isRateLoading, setIsRateLoading] = useState(false);
            
            // Expense State
            const [isAddingExpense, setIsAddingExpense] = useState(false);
            const [newExpenseTitle, setNewExpenseTitle] = useState('');
            const [newExpenseAmount, setNewExpenseAmount] = useState('');
            const [newExpenseCurrency, setNewExpenseCurrency] = useState('JPY');
            const [newExpenseDate, setNewExpenseDate] = useState('');
            const [payer, setPayer] = useState('勢鉉');
            const [paymentMethod, setPaymentMethod] = useState('cash');
            const [calculatorInput, setCalculatorInput] = useState('');
            const [showCalculator, setShowCalculator] = useState(false);

            // Stop State
            const [isAddingStop, setIsAddingStop] = useState(false);
            const [newStopData, setNewStopData] = useState({ time: '12:00', name: '', location: '', type: 'sightseeing', cost: '', notes: '' });

            // Fetch Rate
             const fetchExchangeRate = async () => {
                setIsRateLoading(true);
                try {
                    const response = await fetch('https://api.exchangerate-api.com/v4/latest/JPY');
                    const data = await response.json();
                    if (data && data.rates && data.rates.TWD) {
                        setExchangeRate(data.rates.TWD);
                        const now = new Date();
                        setLastUpdated(`${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}`);
                    }
                } catch (error) { console.error("Rate Error"); } finally { setIsRateLoading(false); }
            };
            useEffect(() => { fetchExchangeRate(); }, []);

            // --- HANDLERS (Firebase / Local Mixed) ---
            const handleAddExpenseClick = () => {
                const now = new Date();
                const year = now.getFullYear();
                const month = String(now.getMonth() + 1).padStart(2, '0');
                const day = String(now.getDate()).padStart(2, '0');
                setNewExpenseDate(`${year}-${month}-${day}`);
                setIsAddingExpense(true);
            };

            const handleAddExpense = async () => {
                if (newExpenseTitle && newExpenseAmount && newExpenseDate) {
                    const dateParts = newExpenseDate.split('-');
                    const displayDate = `${parseInt(dateParts[1])}/${parseInt(dateParts[2])}`;
                    const newData = {
                        title: newExpenseTitle,
                        amount: parseInt(newExpenseAmount),
                        currency: newExpenseCurrency,
                        date: displayDate,
                        fullDate: newExpenseDate,
                        payer,
                        method: paymentMethod,
                        timestamp: db ? window.firebaseApp.serverTimestamp() : Date.now()
                    };

                    if (db) {
                        await window.firebaseApp.addDoc(window.firebaseApp.collection(db, 'expenses'), newData);
                    } else {
                        setExpenses([{ ...newData, id: Date.now() }, ...expenses]);
                    }
                    
                    setNewExpenseTitle('');
                    setNewExpenseAmount('');
                    setNewExpenseCurrency('JPY');
                    setIsAddingExpense(false);
                }
            };

            const handleDeleteExpense = async (id) => {
                if (confirm('刪除此紀錄？')) {
                    if (db) await window.firebaseApp.deleteDoc(window.firebaseApp.doc(db, 'expenses', id));
                    else setExpenses(expenses.filter(e => e.id !== id));
                }
            };
            
            const handleAddShoppingItem = async (text) => {
                const newData = { text, checked: false, createdAt: db ? window.firebaseApp.serverTimestamp() : Date.now() };
                if (db) await window.firebaseApp.addDoc(window.firebaseApp.collection(db, 'shopping'), newData);
                else setShoppingItems([...shoppingItems, { ...newData, id: Date.now() }]);
            };

            const toggleShoppingItem = async (id, currentStatus) => {
                if (db) await window.firebaseApp.updateDoc(window.firebaseApp.doc(db, 'shopping', id), { checked: !currentStatus });
                else setShoppingItems(shoppingItems.map(i => i.id === id ? { ...i, checked: !i.checked } : i));
            };

            const deleteShoppingItem = async (id) => {
                if(confirm('刪除?')) {
                    if (db) await window.firebaseApp.deleteDoc(window.firebaseApp.doc(db, 'shopping', id));
                    else setShoppingItems(shoppingItems.filter(i => i.id !== id));
                }
            };

            const loadDefaultShoppingList = async () => {
                 const defaults = ["京喚羽 (銀座/澀谷唐吉)", "洗面乳", "私密洗", "牙膏", "Uq 訂製包包", "發熱褲", "底片相機", "P2 澀谷", "Enamor loft", "焙茶粉", "輕井澤 (伴手禮)", "Tampur", "7-11 雨傘"];
                 if (db) {
                     for (const item of defaults) await window.firebaseApp.addDoc(window.firebaseApp.collection(db, 'shopping'), { text: item, checked: false, createdAt: window.firebaseApp.serverTimestamp() });
                 } else {
                     const newItems = defaults.map(text => ({ id: Date.now() + Math.random(), text, checked: false }));
                     setShoppingItems([...shoppingItems, ...newItems]);
                 }
            };

            const handleAddStop = async () => {
                if(newStopData.name){
                    const newData = { ...newStopData, day: currentDay, isCustom: true, cost: Number(newStopData.cost), createdAt: db ? window.firebaseApp.serverTimestamp() : Date.now() };
                    if (db) await window.firebaseApp.addDoc(window.firebaseApp.collection(db, 'stops'), newData);
                    else setCustomStops([...customStops, { ...newData, id: Date.now() }]);
                    setIsAddingStop(false);
                    setNewStopData({ time: '12:00', name: '', location: '', type: 'sightseeing', cost: '', notes: '' });
                }
            }

            const handleDeleteStop = async (id) => {
                if(confirm('刪除行程?')) {
                    if (db) await window.firebaseApp.deleteDoc(window.firebaseApp.doc(db, 'stops', id));
                    else setCustomStops(customStops.filter(s => s.id !== id));
                }
            };

            const balanceSummary = useMemo(() => {
                let paidA_TWD = 0;
                let paidB_TWD = 0;

                expenses.forEach(item => {
                    const curr = item.currency || 'JPY';
                    const amountInTWD = curr === 'JPY' ? item.amount * exchangeRate : item.amount;
                    if (item.payer === members[0]) paidA_TWD += amountInTWD;
                    else paidB_TWD += amountInTWD;
                });

                const totalTWD = paidA_TWD + paidB_TWD;
                const totalJPY = totalTWD / exchangeRate; 
                const diffTWD = paidA_TWD - (totalTWD / 2);
                
                return {
                    paidA_TWD,
                    paidB_TWD,
                    totalJPY: Math.round(totalJPY),
                    totalTWD: Math.round(totalTWD),
                    amountToPayTWD: Math.round(Math.abs(diffTWD)),
                    amountToPayJPY: Math.round(Math.abs(diffTWD) / exchangeRate),
                    debtor: diffTWD > 0 ? members[1] : members[0],
                    creditor: diffTWD > 0 ? members[0] : members[1]
                };
            }, [expenses, exchangeRate]);

            // --- ITINERARY DATA ---
            const baseItinerary = [
                { 
                    day: 0, date: "06", month: "JAN", title: "出發日 DEPARTURE", subtitle: "Taipei → Tokyo", 
                    weather: { 
                        morning: { temp: "16°C", rain: "20%" }, 
                        afternoon: { temp: "19°C", rain: "10%" }, 
                        evening: { temp: "17°C", rain: "0%" },
                        type: "cloud" 
                    }, 
                    stops: [] 
                },
                { 
                    day: 1, date: "07", month: "JAN", title: "東京 TOKYO", subtitle: "Nihonbashi & Kusatsu", 
                    weather: { 
                        morning: { temp: "4°C", rain: "0%" }, 
                        afternoon: { temp: "8°C", rain: "0%" }, 
                        evening: { temp: "-2°C", rain: "10%" },
                        type: "sun" 
                    }, 
                    stops: [] 
                },
                { 
                    day: 2, date: "08", month: "JAN", title: "輕井澤 KARUIZAWA", subtitle: "Outlet Shopping", 
                    weather: { 
                        morning: { temp: "-2°C", rain: "10%" }, 
                        afternoon: { temp: "3°C", rain: "10%" }, 
                        evening: { temp: "-1°C", rain: "20%" },
                        type: "cloud" 
                    }, 
                    stops: [] 
                },
                { 
                    day: 3, date: "09", month: "JAN", title: "新潟 NIIGATA", subtitle: "Snow & Skiing", 
                    weather: { 
                        morning: { temp: "-3°C", rain: "60%" }, 
                        afternoon: { temp: "0°C", rain: "50%" }, 
                        evening: { temp: "-4°C", rain: "80%" },
                        type: "snow" 
                    }, 
                    stops: [] 
                },
                { 
                    day: 4, date: "10", month: "JAN", title: "滑雪場 SKI RESORT", subtitle: "Full Day Skiing", 
                    weather: { 
                        morning: { temp: "-5°C", rain: "70%" }, 
                        afternoon: { temp: "-2°C", rain: "60%" }, 
                        evening: { temp: "-6°C", rain: "90%" },
                        type: "snow" 
                    }, 
                    stops: [] 
                },
                { 
                    day: 5, date: "11", month: "JAN", title: "秋葉原 AKIHABARA", subtitle: "Anime & Yakiniku", 
                    weather: { 
                        morning: { temp: "3°C", rain: "0%" }, 
                        afternoon: { temp: "10°C", rain: "0%" }, 
                        evening: { temp: "6°C", rain: "0%" },
                        type: "sun" 
                    }, 
                    stops: [] 
                },
                { 
                    day: 6, date: "12", month: "JAN", title: "返程 RETURN", subtitle: "Last Shopping", 
                    weather: { 
                        morning: { temp: "4°C", rain: "10%" }, 
                        afternoon: { temp: "11°C", rain: "10%" }, 
                        evening: { temp: "7°C", rain: "0%" },
                        type: "cloud" 
                    }, 
                    stops: [] 
                },
            ];

            const staticStops = [
                { day: 0, id: "d0-1", time: "20:25", name: "樂桃航空 PEACH MM860", location: "桃園 T1 → 羽田 T3", cost: 0, notes: "請提早2.5小時抵達機場。", duration: "3h 20m", transportDetails: "櫃台報到 | 航廈 T1", mapLink: "https://www.google.com/maps/search/?api=1&query=Taoyuan+Airport" },
                { day: 0, id: "d0-2", time: "25:00", displayTime: "01:00", name: "APA 飯店 APA HOTEL", location: "穴守稻荷站", cost: 8000, notes: "深夜抵達。搭乘計程車約10分鐘。", duration: "Overnight", exit: "計程車/步行", mapLink: "https://www.google.com/maps/search/?api=1&query=APA+Hotel+Haneda+Anamori+Inari+Ekimae" },
                
                { day: 1, id: "d1-0", time: "08:40", name: "前往人形町 TO NINGYOCHO", location: "穴守稻荷 → 人形町", cost: 500, notes: "8:40 出門。搭乘京急空港線直通都營淺草線。", transportDetails: "京急空港線 | 往印旛日本医大 | 1號月台", duration: "40m", mapLink: "https://www.google.com/maps/search/?api=1&query=Anamori-inari+Station" },
                { day: 1, id: "d1-1", time: "09:20", name: "UNISON TAILOR 咖啡", location: "人形町 Ningyocho", cost: 1000, notes: "French Toast.", duration: "1h", exit: "A4 / A5 出口", mapLink: "https://www.google.com/maps/search/?api=1&query=Unison+Tailor+Ningyocho" },
                { day: 1, id: "d1-1-2", time: "09:50", name: "Sucre-rie 泡芙", location: "人形町 Ningyocho", cost: 500, notes: "招牌芝麻泡芙，09:30 出爐。", duration: "30m", exit: "人形町站", mapLink: "https://www.google.com/maps/search/?api=1&query=Sucre-rie+Ningyocho" },
                { day: 1, id: "d1-2", time: "10:30", name: "寶可夢中心 POKEMON CENTER", location: "高島屋 Takashimaya", cost: 5000, notes: "Shopping.", transportDetails: "步行 | 約 10-12 分鐘", duration: "1h", exit: "日本橋站 B2 出口", mapLink: "https://www.google.com/maps/search/?api=1&query=Pokemon+Center+Tokyo+DX" },
                { day: 1, id: "d1-3", time: "11:30", name: "根室花丸 NEMURO HANAMARU", location: "KITTE B1F", cost: 3000, notes: "立食壽司。時間緊湊，若排隊過長請斟酌。", duration: "45m", exit: "東京站 丸之內南口", mapLink: "https://www.google.com/maps/search/?api=1&query=Nemuro+Hanamaru+KITTE" },
                { day: 1, id: "d1-4", time: "12:24", name: "新幹線 SHINKANSEN", location: "東京 → 輕井澤", cost: 5490, notes: "Hakutaka 563。", transportDetails: "北陸新幹線 | 往長野/金澤 | 20-23號月台", duration: "1h", exit: "東京站 八重洲北口", mapLink: "https://www.google.com/maps/search/?api=1&query=Tokyo+Station" },
                { day: 1, id: "d1-5", time: "14:10", name: "往草津巴士 BUS TO KUSATSU", location: "輕井澤 → 草津", cost: 2200, notes: "排隊上車。", transportDetails: "草津交通巴士 | 往草津溫泉 | 北口 2號乘車處", duration: "1h 16m", exit: "輕井澤站 北口", mapLink: "https://www.google.com/maps/search/?api=1&query=Karuizawa+Station", scheduleLink: "http://www.kk-kusatsu.jp/access/bus01" },
                { day: 1, id: "d1-6", time: "16:00", name: "一乃湯 ICHINOYU", location: "草津溫泉 Kusatsu Onsen", cost: 15000, tag: "STAY", notes: "Hot Spring.", duration: "Overnight", mapLink: "https://www.google.com/maps/search/?api=1&query=Kusatsu+Onsen+Gensen+Ichinoyu" },

                { day: 2, id: "d2-1", time: "10:00", name: "往輕井澤巴士 BUS TO KARUIZAWA", location: "草津 → 輕井澤", cost: 2200, notes: "Bus Terminal.", transportDetails: "草津交通巴士 | 往輕井澤 | 巴士總站", duration: "1h 16m", mapLink: "https://www.google.com/maps/search/?api=1&query=Kusatsu+Bus+Terminal" },
                { day: 2, id: "d2-2", time: "11:30", name: "王子購物廣場 PRINCE OUTLET", location: "輕井澤 Karuizawa", cost: 15000, notes: "Shopping & Lunch.", duration: "5h", exit: "輕井澤站 南口", mapLink: "https://www.google.com/maps/search/?api=1&query=Karuizawa+Prince+Shopping+Plaza" },
                { day: 2, id: "d2-3", time: "20:00", name: "新幹線 SHINKANSEN", location: "輕井澤 → 高崎", cost: 2000, notes: "Asama 628.", transportDetails: "北陸新幹線 | 往東京 | 2號月台", duration: "20m", mapLink: "https://www.google.com/maps/search/?api=1&query=Karuizawa+Station" },
                { day: 2, id: "d2-4", time: "20:30", name: "SUNCO 飯店 HOTEL SUNCO", location: "高崎 Takasaki", cost: 7000, tag: "STAY", notes: "Station Hotel.", duration: "Overnight", exit: "高崎站 東口 (天橋直結)", mapLink: "https://www.google.com/maps/search/?api=1&query=Hotel+Sunco+Takasaki" },

                { day: 3, id: "d3-1", time: "06:58", name: "新幹線 SHINKANSEN", location: "高崎 → 湯澤", cost: 0, tag: "PASS", notes: "Tanigawa 471.", transportDetails: "上越新幹線 | 往新潟/越後湯澤 | 13號月台", duration: "30m", mapLink: "https://www.google.com/maps/search/?api=1&query=Takasaki+Station" },
                { day: 3, id: "d3-2", time: "08:30", name: "越後中里 ECHIGO NAKAZATO", location: "湯澤 Yuzawa", cost: 12000, notes: "Ski Resort.", duration: "8h", exit: "越後中里站 直結", mapLink: "https://www.google.com/maps/search/?api=1&query=Echigo+Nakazato+Snow+Resort" },
                { day: 3, id: "d3-4", time: "17:00", name: "好日子飯店 HOTEL GOOD DAY", location: "土樽 Tsuchidaru", cost: 12000, tag: "STAY", notes: "Check-in & Rest.", duration: "Overnight", mapLink: "https://www.google.com/maps/search/?api=1&query=5113+Tsuchidaru+Yuzawa+Niigata" },

                { day: 4, id: "d4-1", time: "09:00", name: "滑雪 SKIING", location: "越後中里 Echigo Nakazato", cost: 6000, tag: "PASS", notes: "Day 2 Ski.", duration: "7h", mapLink: "https://www.google.com/maps/search/?api=1&query=Echigo+Nakazato+Snow+Resort" },
                { day: 4, id: "d4-3", time: "18:00", name: "好日子飯店 HOTEL GOOD DAY", location: "土樽 Tsuchidaru", cost: 0, tag: "STAY", notes: "Night 2.", duration: "Overnight", mapLink: "https://www.google.com/maps/search/?api=1&query=5113+Tsuchidaru+Yuzawa+Niigata" },

                { day: 5, id: "d5-1", time: "10:05", name: "新幹線 SHINKANSEN", location: "湯澤 → 東京", cost: 0, tag: "PASS", notes: "Tanigawa 408.", transportDetails: "上越新幹線 | 往東京 | 14號月台", duration: "1.5h", mapLink: "https://www.google.com/maps/search/?api=1&query=Echigo-Yuzawa+Station" },
                { day: 5, id: "d5-2", time: "12:00", name: "前往秋葉原 TO AKIHABARA", location: "東京 → 秋葉原", cost: 0, transportDetails: "JR山手線 | 往上野/池袋 | 3/4號月台", notes: "Yamanote Line.", duration: "15m", mapLink: "https://www.google.com/maps/search/?api=1&query=Akihabara+Station" },
                { day: 5, id: "d5-3", time: "13:30", name: "友都八喜 YODOBASHI", location: "秋葉原 Akihabara", cost: 10000, notes: "Electronics.", duration: "2h", exit: "昭和通口 (Showa-dori)", mapLink: "https://www.google.com/maps/search/?api=1&query=Yodobashi+Akiba" },
                { day: 5, id: "d5-3-2", time: "15:30", name: "前往銀座 TO GINZA", location: "秋葉原 → 有樂町", cost: 0, notes: "前往 Marronnier Gate & MUJI。", transportDetails: "JR山手線 | 往東京/品川 | 2/3號月台 → 有樂町站", duration: "10m", exit: "有樂町站 中央口", mapLink: "https://www.google.com/maps/search/?api=1&query=Yurakucho+Station" },
                { day: 5, id: "d5-4", time: "16:00", name: "銀座購物 GINZA SHOPPING", location: "銀座 Ginza", cost: 5000, notes: "Marronnier Gate 2 (UNIQLO/GU) & 無印良品 銀座旗艦店 & Loft。", duration: "2.5h", exit: "銀座一丁目站 / 有樂町站", mapLink: "https://www.google.com/maps/search/?api=1&query=Marronnier+Gate+Ginza+2" },
                { day: 5, id: "d5-4-2", time: "18:30", name: "前往赤坂 TO AKASAKA", location: "銀座 → 赤坂", cost: 170, notes: "晚餐。", transportDetails: "丸之內線 (銀座站) → 霞關站 → 轉千代田線 → 赤坂站", duration: "25m", mapLink: "https://www.google.com/maps/search/?api=1&query=Akasaka+Station" },
                { day: 5, id: "d5-5", time: "19:00", name: "焼肉ホルモン金樹 はなれ", location: "赤坂 Akasaka", cost: 6000, notes: "Yakiniku. 赤坂栄ビル 2F.", duration: "1.5h", exit: "赤坂站 2番出口 (徒歩2分)", mapLink: "https://www.google.com/maps/search/?api=1&query=焼肉ホルモン金樹+はなれ+赤坂" },
                { day: 5, id: "d5-5-2", time: "20:40", name: "前往秋葉原 TO AKIHABARA", location: "赤坂 → 秋葉原", cost: 170, notes: "返回飯店/最後補貨。", transportDetails: "千代田線 (赤坂站) → 日比谷站 → 轉日比谷線 → 秋葉原站", duration: "25m", exit: "秋葉原站 3號出口", mapLink: "https://www.google.com/maps/search/?api=1&query=Akihabara+Station" },
                { day: 5, id: "d5-6", time: "21:00", name: "唐吉訶德 秋葉原店 DON QUIJOTE", location: "秋葉原 Akihabara", cost: 5000, notes: "Souvenirs.", duration: "1.5h", exit: "電氣街口", mapLink: "https://www.google.com/maps/search/?api=1&query=Don+Quijote+Akihabara" },
                { day: 5, id: "d5-7", time: "22:30", name: "京急 EX INN", location: "秋葉原 Akihabara", cost: 10000, tag: "STAY", notes: "Check-in.", duration: "Overnight", exit: "中央改札口", mapLink: "https://www.google.com/maps/search/?api=1&query=KEIKYU+EX+INN+Akihabara" },

                { day: 6, id: "d6-1", time: "09:00", name: "兔屋 USAGIYA", location: "上野 Ueno", cost: 500, notes: "Dorayaki.", duration: "40m", exit: "上野廣小路 A1/A4 出口", mapLink: "https://www.google.com/maps/search/?api=1&query=Usagiya+Ueno" },
                { day: 6, id: "d6-2", time: "10:00", name: "NAMCO", location: "秋葉原 Akihabara", cost: 3000, notes: "Ichiban Kuji.", duration: "30m", exit: "電氣街口 (南側)", mapLink: "https://www.google.com/maps/search/?api=1&query=Namco+Akihabara" },
                { day: 6, id: "d6-3", time: "11:00", name: "Japanese Steak Bowl & Beef Curry", location: "秋葉原 Akihabara", cost: 1500, notes: "CENTER BEEF. Curry.", duration: "1h", exit: "昭和通口", mapLink: "https://www.google.com/maps/search/?api=1&query=Center+Beef+Akihabara" },
                { day: 6, id: "d6-4", time: "12:30", name: "前往成田 TO NARITA", location: "日暮里 → 成田", cost: 2500, notes: "Skyliner.", transportDetails: "京成 Skyliner | 往成田空港 | 1/2號月台", duration: "40m", exit: "日暮里站 北改札口", mapLink: "https://www.google.com/maps/search/?api=1&query=Nippori+Station" },
                { day: 6, id: "d6-5", time: "15:40", name: "星宇航空 STARLUX JX803", location: "成田 T2 → TPE", cost: 0, notes: "NRT 15:40 → TPE", transportDetails: "報到櫃台 | 第二航廈 3樓", duration: "3h 55m", mapLink: "https://www.google.com/maps/search/?api=1&query=Narita+Airport" }
            ];

            const mergedItinerary = useMemo(() => {
                return baseItinerary.map((dayData, index) => {
                    const daysCustomStops = customStops.filter(s => s.day === index);
                    const daysStaticStops = staticStops.filter(s => s.day === index);
                    const allStops = [...daysStaticStops, ...daysCustomStops].sort((a, b) => a.time.localeCompare(b.time));
                    return { ...dayData, stops: allStops };
                });
            }, [customStops]);

            // --- RENDERERS ---
            const renderSchedule = () => (
                <div className="pb-24 animate-fade-in relative min-h-screen bg-[#FDFCF8] text-stone-900 selection:bg-stone-200">
                    <div className="pt-8 px-6 pb-6 border-b border-stone-200 sticky top-0 bg-[#FDFCF8]/95 backdrop-blur z-20">
                        <div className="flex justify-between items-end mb-4">
                            <div><div className="text-[10px] tracking-[0.3em] text-stone-500 mb-1 font-bold">ITINERARY</div><div className="flex items-baseline"><span className="text-6xl font-bold tracking-tighter leading-none text-stone-900">{mergedItinerary[currentDay].date}</span><span className="text-xl font-light text-stone-500 ml-2">{mergedItinerary[currentDay].month}</span></div><div className="text-stone-600 text-sm mt-2 tracking-wide uppercase font-bold">{mergedItinerary[currentDay].title}</div></div>
                            <div className="flex flex-col items-end gap-3">
                                <div className="flex gap-2 text-right text-[10px] font-mono text-stone-500">
                                    <div className="flex flex-col items-center"><span className="text-stone-400 mb-1">AM</span><span className="font-bold text-stone-800 text-sm">{mergedItinerary[currentDay].weather.morning.temp}</span><span className="flex items-center text-blue-400"><Icon name="umbrella" size={8} className="mr-0.5"/>{mergedItinerary[currentDay].weather.morning.rain}</span></div>
                                    <div className="w-[1px] bg-stone-200 h-8 mx-1"></div>
                                    <div className="flex flex-col items-center"><span className="text-stone-400 mb-1">PM</span><span className="font-bold text-stone-800 text-sm">{mergedItinerary[currentDay].weather.afternoon.temp}</span><span className="flex items-center text-blue-400"><Icon name="umbrella" size={8} className="mr-0.5"/>{mergedItinerary[currentDay].weather.afternoon.rain}</span></div>
                                    <div className="w-[1px] bg-stone-200 h-8 mx-1"></div>
                                    <div className="flex flex-col items-center"><span className="text-stone-400 mb-1">NIGHT</span><span className="font-bold text-stone-800 text-sm">{mergedItinerary[currentDay].weather.evening.temp}</span><span className="flex items-center text-blue-400"><Icon name="umbrella" size={8} className="mr-0.5"/>{mergedItinerary[currentDay].weather.evening.rain}</span></div>
                                </div>
                                <a href="https://www.tokyometro.jp/tcn/subwaymap/index.html" target="_blank" rel="noreferrer" className="flex items-center gap-1 bg-stone-900 text-white px-3 py-1.5 rounded-full text-xs font-bold hover:bg-stone-700 transition-colors shadow-sm"><Icon name="map" size={12} /><span>地鐵圖</span></a>
                            </div>
                        </div>
                        <div className="flex mt-2 space-x-1 overflow-x-auto no-scrollbar pb-2">{mergedItinerary.map((day, idx) => (<button key={idx} onClick={() => setCurrentDay(idx)} className={`h-1 flex-1 rounded-full transition-all duration-300 ${currentDay === idx ? 'bg-stone-900 w-8' : 'bg-stone-200 hover:bg-stone-300'}`} />))}</div>
                    </div>
                    <div className="px-6 py-8">
                        <div className="relative border-l-2 border-stone-300 ml-2 space-y-12">
                            {mergedItinerary[currentDay].stops.map((stop) => {
                                const isExpanded = expandedStop === stop.id;
                                return (
                                    <div key={stop.id} className="relative pl-8">
                                        <div className={`absolute -left-[7px] top-2 w-[12px] h-[12px] rounded-full border-2 bg-[#FDFCF8] transition-colors ${isExpanded ? 'border-stone-900 bg-stone-900' : 'border-stone-400'}`}></div>
                                        <div className={`group cursor-pointer transition-all duration-300 ${isExpanded ? 'bg-white shadow-md border border-stone-200 -mx-4 px-4 py-4 rounded-lg' : ''}`} onClick={() => setExpandedStop(isExpanded ? null : stop.id)}>
                                            <div className="flex justify-between items-start">
                                                <div className="flex-1">
                                                    <div className="flex items-baseline space-x-3 mb-1"><span className={`text-2xl font-bold tracking-tighter ${isExpanded ? 'text-stone-900' : 'text-stone-600'}`}>{stop.displayTime || stop.time}</span>{stop.tag && <span className="text-[9px] border border-stone-400 px-1.5 py-0.5 text-stone-600 tracking-widest uppercase font-bold rounded">{stop.tag}</span>}{stop.exit && <span className="flex items-center gap-1 bg-yellow-100 text-yellow-800 text-[9px] px-2 py-0.5 rounded-full font-bold border border-yellow-200 ml-2"><Icon name="door-open" size={10} />{stop.exit}</span>}</div>
                                                    <h3 className={`text-base tracking-wide uppercase font-bold ${isExpanded ? 'text-stone-900' : 'text-stone-800'}`}>{stop.name}</h3>
                                                    {!isExpanded && <div className="mt-1 flex items-center gap-2"><span className="text-[10px] text-stone-600 uppercase tracking-wider font-medium">{stop.location}</span></div>}
                                                </div>
                                            </div>
                                            {isExpanded && (
                                                <div className="mt-4 pt-4 border-t border-stone-100 space-y-4 animate-fade-in">
                                                    {stop.transportDetails && <div className="flex items-center bg-stone-800 text-white p-3 rounded-md mb-4 text-xs tracking-wide shadow-sm"><Icon name="signpost" size={14} className="mr-3 text-stone-300 flex-shrink-0" /><span className="font-bold">{stop.transportDetails}</span></div>}
                                                    <div className="text-sm text-stone-700 font-medium leading-relaxed">{stop.notes}</div>
                                                    <div className="flex justify-between items-center text-xs text-stone-600 font-bold font-mono"><span className="flex items-center"><Icon name="clock" size={12} className="mr-2" /> {stop.duration || 'FLEXIBLE'}</span>{stop.cost > 0 && <span className="text-stone-900">¥{stop.cost.toLocaleString()}</span>}</div>
                                                    <div className="flex gap-2 mt-2">
                                                        {stop.scheduleLink && <a href={stop.scheduleLink} target="_blank" onClick={(e) => e.stopPropagation()} className="flex-1 flex items-center justify-center py-3 bg-blue-600 text-white text-xs tracking-widest hover:bg-blue-700 transition-colors uppercase font-bold rounded shadow-sm">查看時刻表</a>}
                                                        {stop.mapLink && <a href={stop.mapLink} target="_blank" onClick={(e) => e.stopPropagation()} className="flex-1 flex items-center justify-center py-3 bg-stone-900 text-white text-xs tracking-widest hover:bg-stone-700 transition-colors uppercase font-bold rounded shadow-sm">NAVIGATE</a>}
                                                        {stop.isCustom && <button onClick={(e) => {e.stopPropagation(); handleDeleteStop(stop.id)}} className="px-4 flex items-center justify-center border border-red-200 text-red-500 hover:bg-red-50 transition-colors rounded"><Icon name="trash-2" size={16} /></button>}
                                                    </div>
                                                </div>
                                            )}
                                        </div>
                                    </div>
                                );
                            })}
                        </div>
                    </div>
                    <button onClick={() => setIsAddingStop(true)} className="fixed bottom-24 right-6 w-12 h-12 bg-stone-900 text-white rounded-full flex items-center justify-center hover:bg-stone-700 transition-colors z-30 shadow-xl"><Icon name="plus" size={20} /></button>
                    {isAddingStop && renderAddStopModal()}
                </div>
            );

            const renderExpenses = () => (
                <div className="p-6 pb-24 min-h-screen bg-[#FDFCF8] text-stone-900">
                     <div className="flex justify-between items-center mb-10 pt-4"><h2 className="text-2xl font-bold tracking-tighter">EXPENSES</h2><div className="flex items-center gap-2">{lastUpdated && <span className="text-[10px] text-stone-400 font-medium">Updated {lastUpdated}</span>}<button onClick={() => {setIsRateLoading(true); fetchExchangeRate();}} className={`p-2 rounded-full transition-colors ${isRateLoading ? 'animate-spin text-stone-400' : 'text-stone-400 hover:text-stone-900'}`}><Icon name="refresh-cw" size={14} /></button><button onClick={() => setShowCalculator(!showCalculator)} className={`p-2 rounded-full transition-colors ${showCalculator ? 'text-stone-900 bg-stone-200' : 'text-stone-400 hover:text-stone-900'}`}><Icon name="calculator" size={20} /></button></div></div>
                     {showCalculator && <div className="bg-white p-6 mb-8 border border-stone-200 shadow-md animate-fade-in rounded-lg"><div className="text-[10px] text-stone-500 tracking-widest uppercase mb-4 font-bold">Calculator (Rate: {exchangeRate})</div><div className="flex flex-col gap-4 mb-4"><div className="relative"><span className="absolute left-0 top-3 text-xs text-stone-400 font-bold">JPY</span><input type="number" value={calculatorInput} onChange={(e) => setCalculatorInput(e.target.value)} placeholder="0" className="w-full bg-transparent border-b-2 border-stone-200 py-2 pl-8 text-right text-3xl font-mono text-stone-900 outline-none focus:border-stone-900 font-bold" /></div><div className="flex justify-end items-baseline border-t border-stone-100 pt-3"><span className="text-xs text-stone-400 mr-2 font-bold">NT$</span><span className="text-2xl font-bold text-stone-600 font-mono">{calculatorInput ? Math.round(calculatorInput * exchangeRate).toLocaleString() : '0'}</span></div></div><div className="text-[10px] text-stone-400 flex justify-end items-center mt-2">Manual Rate:<input type="number" step="0.001" value={exchangeRate} onChange={(e) => setExchangeRate(parseFloat(e.target.value))} className="w-16 ml-2 p-1 border border-stone-200 text-center rounded-sm text-stone-900 font-bold bg-transparent" /></div></div>}
                     <div className="bg-stone-900 text-[#FDFCF8] p-6 mb-10 shadow-xl rounded-lg"><div className="flex justify-between items-start mb-6"><div><span className="text-[10px] text-stone-400 tracking-widest uppercase font-bold">TOTAL SPENT</span><div className="flex flex-col mt-2"><span className="text-4xl font-bold tracking-tighter leading-none">¥{balanceSummary.totalJPY.toLocaleString()}</span><span className="text-lg font-medium text-stone-400 mt-1">NT$ {balanceSummary.totalTWD.toLocaleString()}</span></div></div></div>
                     <div className="flex justify-between border-t border-stone-700 pt-4 mt-2"><div><div className="text-[10px] text-stone-400 mb-1 font-bold">勢鉉 PAID</div><div className="font-mono text-white text-sm">NT$ {Math.round(balanceSummary.paidA_TWD).toLocaleString()}</div></div><div className="text-right"><div className="text-[10px] text-stone-400 mb-1 font-bold">筱芳 PAID</div><div className="font-mono text-white text-sm">NT$ {Math.round(balanceSummary.paidB_TWD).toLocaleString()}</div></div></div>
                     <div className="border-t border-stone-700 pt-4 flex justify-between items-center mt-4">{balanceSummary.amountToPayJPY === 0 ? <div className="text-xs text-stone-400 uppercase tracking-wider flex items-center font-bold"><Icon name="check-square" size={14} className="mr-2" /> All Settled</div> : <><div className="flex items-center text-xs text-stone-300 tracking-wide uppercase font-bold"><span>{balanceSummary.debtor}</span><Icon name="arrow-right-left" size={12} className="mx-2 text-stone-500" /><span>{balanceSummary.creditor}</span></div><div className="text-right"><div className="font-mono text-white text-sm font-bold">NT$ {balanceSummary.amountToPayTWD.toLocaleString()}</div></div></>}</div></div>
                     <div className="mb-12">{!isAddingExpense ? <button onClick={handleAddExpenseClick} className="w-full py-4 border-2 border-dashed border-stone-300 text-stone-500 hover:text-stone-900 hover:border-stone-900 transition-all flex items-center justify-center text-xs tracking-widest uppercase font-bold rounded-lg"><Icon name="plus" size={16} className="mr-2" /> Add Record</button> : <div className="bg-white border border-stone-200 p-6 animate-fade-in shadow-lg rounded-lg"><div className="mb-6"><label className="block text-[10px] text-stone-500 tracking-widest uppercase mb-2 font-bold">Date</label><input type="date" value={newExpenseDate} onChange={(e) => setNewExpenseDate(e.target.value)} className="w-full bg-yellow-50 border-2 border-yellow-200 text-stone-900 font-bold p-2 rounded focus:outline-none" /></div><input type="text" placeholder="ITEM NAME" className="w-full mb-6 bg-transparent border-b-2 border-stone-200 py-2 text-stone-900 text-sm outline-none focus:border-stone-900 tracking-wide uppercase placeholder:text-stone-300 font-bold" value={newExpenseTitle} onChange={(e) => setNewExpenseTitle(e.target.value)} /><div className="flex items-center gap-6 mb-8"><div className="flex-1"><input type="number" placeholder="JPY" className="w-full bg-transparent border-b-2 border-stone-200 py-2 text-stone-900 font-mono text-sm outline-none focus:border-stone-900 placeholder:text-stone-300 font-bold" value={newExpenseAmount} onChange={(e) => setNewExpenseAmount(e.target.value)} /></div><div className="flex bg-stone-100 rounded-lg p-1 shrink-0"><button onClick={() => setNewExpenseCurrency('JPY')} className={`px-3 py-2 text-xs font-bold rounded-md transition-all ${newExpenseCurrency === 'JPY' ? 'bg-stone-900 text-white shadow' : 'text-stone-400'}`}>JPY</button><button onClick={() => setNewExpenseCurrency('TWD')} className={`px-3 py-2 text-xs font-bold rounded-md transition-all ${newExpenseCurrency === 'TWD' ? 'bg-stone-900 text-white shadow' : 'text-stone-400'}`}>TWD</button></div></div><div className="flex items-center gap-6 mb-8"><div className="flex gap-2">{members.map(m => (<button key={m} onClick={() => setPayer(m)} className={`px-4 py-1 text-[10px] tracking-widest uppercase border-2 transition-all font-bold rounded ${payer === m ? 'bg-stone-900 text-white border-stone-900' : 'border-stone-200 text-stone-400 hover:text-stone-900 hover:border-stone-400'}`}>{m}</button>))}</div><div className="flex gap-2"><button onClick={() => setPaymentMethod('cash')} className={`px-3 py-1 text-[10px] tracking-widest uppercase border-2 transition-all font-bold rounded ${paymentMethod === 'cash' ? 'bg-stone-900 text-white border-stone-900' : 'border-stone-200 text-stone-400 hover:text-stone-900'}`}><Icon name="banknote" size={14} /></button><button onClick={() => setPaymentMethod('card')} className={`px-3 py-1 text-[10px] tracking-widest uppercase border-2 transition-all font-bold rounded ${paymentMethod === 'card' ? 'bg-stone-900 text-white border-stone-900' : 'border-stone-200 text-stone-400 hover:text-stone-900'}`}><Icon name="credit-card" size={14} /></button></div></div><div className="flex gap-4"><button onClick={handleAddExpense} className="flex-1 bg-stone-900 text-white py-3 text-xs font-bold tracking-widest uppercase hover:bg-stone-700 rounded shadow-md">Save</button><button onClick={() => setIsAddingExpense(false)} className="flex-1 text-stone-500 py-3 text-xs tracking-widest uppercase hover:text-stone-900 font-bold">Cancel</button></div></div>}</div>
                     <div className="space-y-2">{expenses.map((item) => (<div key={item.id} className="group flex justify-between items-center py-5 border-b border-stone-200 hover:bg-stone-50 px-4 -mx-4 transition-colors cursor-default rounded"><div><div className="text-sm text-stone-900 tracking-wide uppercase mb-1 font-bold">{item.title}</div><div className="text-[10px] text-stone-500 tracking-widest uppercase flex items-center font-medium"><span className="text-stone-600 font-bold">{item.payer}</span><span className="mx-2 text-stone-300">•</span>{item.date}</div></div><div className="flex items-center gap-4 text-right"><div className="flex flex-col items-end"><div className="font-mono text-stone-900 text-sm font-bold">{item.currency === 'TWD' ? 'NT$ ' : '¥'}{item.amount.toLocaleString()}</div>{item.currency === 'JPY' && <div className="font-mono text-stone-400 text-xs font-bold">NT$ {Math.round(item.amount * exchangeRate).toLocaleString()}</div>}</div><div className="w-8 h-8 flex items-center justify-center bg-stone-100 rounded-full text-stone-500">{item.method === 'card' ? <Icon name="credit-card" size={14} /> : <Icon name="banknote" size={14} />}</div><button onClick={() => handleDeleteExpense(item.id)} className="text-stone-300 hover:text-red-500 transition-colors"><Icon name="trash-2" size={16} /></button></div></div>))}</div>
                </div>
            );

            const renderShoppingList = () => (
                <div className="p-6 pb-24 min-h-screen bg-[#FDFCF8] text-stone-900">
                    <div className="flex justify-between items-center mb-10 pt-4"><h2 className="text-2xl font-bold tracking-tighter">SHOPPING</h2><Icon name="shopping-cart" size={20} className="text-stone-600" /></div>
                    {shoppingItems.length === 0 && <button onClick={loadDefaultShoppingList} className="w-full py-12 border-2 border-dashed border-stone-300 text-stone-500 hover:text-stone-900 hover:border-stone-900 transition-all flex flex-col items-center justify-center mb-6 rounded-lg"><Icon name="gift" size={24} className="mb-3 text-stone-400" /><span className="text-xs tracking-widest uppercase font-bold">Load Recommendations</span></button>}
                    <div className="space-y-0">{shoppingItems.map((item) => (<div key={item.id} className="flex items-center py-4 border-b border-stone-200 group cursor-pointer hover:bg-stone-50 px-2 -mx-2 rounded transition-colors" onClick={() => toggleShoppingItem(item.id)}><div className={`mr-6 w-5 h-5 border-2 transition-all flex items-center justify-center rounded-sm ${item.checked ? 'bg-stone-900 border-stone-900' : 'bg-transparent border-stone-300 group-hover:border-stone-500'}`}>{item.checked && <Icon name="check" size={12} className="text-white" />}</div><span className={`flex-1 text-sm tracking-wide transition-colors ${item.checked ? 'text-stone-400 line-through decoration-stone-300' : 'text-stone-900 font-bold'}`}>{item.text}</span><button onClick={(e) => {e.stopPropagation(); deleteShoppingItem(item.id)}} className="p-2 text-stone-300 hover:text-red-500 transition-all opacity-0 group-hover:opacity-100"><Icon name="trash-2" size={16} /></button></div>))}<div className="pt-8"><button onClick={() => { const text = prompt("新增購物項目:"); if(text) addShoppingItem(text); }} className="text-xs text-stone-500 flex items-center hover:text-stone-900 transition-colors tracking-widest uppercase font-bold"><Icon name="plus" size={14} className="mr-3" /> Add Item</button></div></div>
                </div>
            );

            // --- ADD STOP MODAL ---
            const renderAddStopModal = () => (
                <div className="fixed inset-0 bg-stone-900/40 backdrop-blur-sm z-50 flex items-center justify-center p-6">
                    <div className="bg-[#FDFCF8] border border-stone-200 w-full max-w-sm p-8 shadow-2xl rounded-lg">
                        <div className="flex justify-between items-center mb-8"><h3 className="text-xl font-bold tracking-widest text-stone-900 uppercase">Add Stop</h3><button onClick={() => setIsAddingStop(false)}><Icon name="x" size={24} className="text-stone-400 hover:text-stone-900" /></button></div>
                        <div className="space-y-6">
                            <div className="grid grid-cols-2 gap-6"><div className="group"><label className="block text-[10px] text-stone-500 tracking-widest uppercase mb-2 font-bold">Time</label><input type="time" value={newStopData.time} onChange={e => setNewStopData({...newStopData, time: e.target.value})} className="w-full bg-transparent border-b-2 border-stone-200 py-2 text-stone-900 outline-none focus:border-stone-900 transition-colors font-mono font-bold" /></div><div className="group"><label className="block text-[10px] text-stone-500 tracking-widest uppercase mb-2 font-bold">Type</label><select value={newStopData.type} onChange={e => setNewStopData({...newStopData, type: e.target.value})} className="w-full bg-transparent border-b-2 border-stone-200 py-2 text-stone-900 outline-none focus:border-stone-900 transition-colors appearance-none rounded-none font-bold"><option value="sightseeing">SIGHTSEEING</option><option value="food">FOOD</option><option value="shopping">SHOPPING</option></select></div></div>
                            <div className="group"><label className="block text-[10px] text-stone-500 tracking-widest uppercase mb-2 font-bold">Name</label><input type="text" value={newStopData.name} onChange={e => setNewStopData({...newStopData, name: e.target.value})} className="w-full bg-transparent border-b-2 border-stone-200 py-2 text-stone-900 outline-none focus:border-stone-900 transition-colors font-bold" /></div>
                            <div className="group"><label className="block text-[10px] text-stone-500 tracking-widest uppercase mb-2 font-bold">Location</label><input type="text" value={newStopData.location} onChange={e => setNewStopData({...newStopData, location: e.target.value})} className="w-full bg-transparent border-b-2 border-stone-200 py-2 text-stone-900 outline-none focus:border-stone-900 transition-colors font-medium" /></div>
                            <div className="group"><label className="block text-[10px] text-stone-500 tracking-widest uppercase mb-2 font-bold">Cost (JPY)</label><input type="number" value={newStopData.cost} onChange={e => setNewStopData({...newStopData, cost: e.target.value})} className="w-full bg-transparent border-b-2 border-stone-200 py-2 text-stone-900 outline-none focus:border-stone-900 transition-colors font-mono font-bold" /></div>
                        </div>
                        <button onClick={handleAddStop} className="w-full bg-stone-900 text-white py-4 mt-10 text-xs tracking-[0.2em] font-bold hover:bg-stone-700 transition-colors uppercase rounded shadow-lg">Confirm</button>
                    </div>
                </div>
            );

            return (
                <div className="max-w-md mx-auto bg-[#FDFCF8] min-h-screen shadow-2xl overflow-hidden font-sans text-stone-900 relative border-x border-stone-200">
                    <div className="h-full overflow-y-auto no-scrollbar">
                        {activeTab === 'schedule' && renderSchedule()}
                        {activeTab === 'expenses' && renderExpenses()}
                        {activeTab === 'shopping' && renderShoppingList()}
                    </div>
                    {isAddingStop && renderAddStopModal()}
                    <div className="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-[#FDFCF8]/90 backdrop-blur border-t border-stone-200 px-6 py-5 flex justify-between items-center z-30 shadow-[0_-4px_6px_-1px_rgba(0,0,0,0.05)]">
                        <button onClick={() => setActiveTab('schedule')} className={`transition-all duration-500 ${activeTab === 'schedule' ? 'text-stone-900 transform scale-110' : 'text-stone-400 hover:text-stone-600'}`}><Icon name="calendar" size={22} /></button>
                        <button onClick={() => setActiveTab('expenses')} className={`transition-all duration-500 ${activeTab === 'expenses' ? 'text-stone-900 transform scale-110' : 'text-stone-400 hover:text-stone-600'}`}><Icon name="wallet" size={22} /></button>
                        <button onClick={() => setActiveTab('shopping')} className={`transition-all duration-500 ${activeTab === 'shopping' ? 'text-stone-900 transform scale-110' : 'text-stone-400 hover:text-stone-600'}`}><Icon name="shopping-cart" size={22} /></button>
                    </div>
                </div>
            );
        };

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<ItineraryApp />);
    </script>
</body>
</html>
