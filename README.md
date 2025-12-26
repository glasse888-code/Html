<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Montres Premium - Lüks Saat Satışı</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: Georgia, serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: #fff;
            line-height: 1.6;
        }
        header {
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(10px);
            padding: 1.5rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid rgba(255,215,0,0.3);
        }
        nav {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #ffd700;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }
        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
            align-items: center;
        }
        .nav-links a {
            color: #fff;
            text-decoration: none;
            transition: color 0.3s;
        }
        .nav-links a:hover { color: #ffd700; }
        .lang-btn, .admin-btn {
            background: rgba(255,215,0,0.2);
            color: #fff;
            border: 1px solid rgba(255,215,0,0.5);
            padding: 0.3rem 0.8rem;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 0.9rem;
        }
        .lang-btn:hover, .lang-btn.active, .admin-btn:hover {
            background: #ffd700;
            color: #1a1a2e;
        }
        .hero {
            margin-top: 80px;
            padding: 4rem 2rem;
            text-align: center;
        }
        .hero h1 {
            font-size: 3.5rem;
            color: #ffd700;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.8);
        }
        .container {
            max-width: 1200px;
            margin: 3rem auto;
            padding: 0 2rem;
        }
        .watches-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }
        .watch-card {
            background: rgba(255,255,255,0.05);
            backdrop-filter: blur(10px);
            border-radius: 15px;
            padding: 2rem;
            border: 2px solid rgba(255,215,0,0.2);
            transition: all 0.3s;
        }
        .watch-card:hover {
            transform: translateY(-10px);
            border-color: #ffd700;
            box-shadow: 0 10px 30px rgba(255,215,0,0.3);
        }
        .watch-image {
            width: 100%;
            height: 250px;
            background: linear-gradient(135deg, #2a2a3e 0%, #1a1a2e 100%);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            margin-bottom: 1.5rem;
            border: 1px solid rgba(255,215,0,0.3);
        }
        .watch-card h3 { color: #ffd700; font-size: 1.5rem; }
        .watch-card .brand { color: #b8b8b8; font-size: 0.9rem; margin-bottom: 1rem; }
        .watch-card .price {
            font-size: 1.8rem;
            color: #4ecca3;
            font-weight: bold;
            margin: 1rem 0;
        }
        .btn {
            background: linear-gradient(135deg, #ffd700 0%, #ffed4e 100%);
            color: #1a1a2e;
            padding: 0.8rem 2rem;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            width: 100%;
            position: relative;
            overflow: hidden;
        }
        .btn:hover { transform: scale(1.05); }
        .btn:active {
            transform: scale(0.95);
            box-shadow: inset 0 3px 10px rgba(0,0,0,0.3);
        }
        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(26,26,46,0.3);
            border-radius: 50%;
            border-top-color: #1a1a2e;
            animation: spin 0.8s linear infinite;
        }
        @keyframes spin {
            to { transform: rotate(360deg); }
        }
        .toast {
            position: fixed;
            top: 100px;
            right: 20px;
            background: linear-gradient(135deg, #4ecca3 0%, #45b393 100%);
            color: white;
            padding: 1.2rem 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.4);
            z-index: 3000;
            animation: slideIn 0.3s ease-out;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 0.8rem;
        }
        .toast.error {
            background: linear-gradient(135deg, #ff6b6b 0%, #ee5a52 100%);
        }
        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }
        @keyframes slideOut {
            to {
                transform: translateX(400px);
                opacity: 0;
            }
        }
        .modal {
            display: none;
            position: fixed;
            z-index: 2000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            overflow-y: auto;
        }
        .modal-content {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            margin: 5% auto;
            padding: 2rem;
            border: 2px solid #ffd700;
            border-radius: 15px;
            width: 90%;
            max-width: 900px;
            max-height: 85vh;
            overflow-y: auto;
        }
        .close {
            color: #ffd700;
            float: right;
            font-size: 2rem;
            font-weight: bold;
            cursor: pointer;
        }
        .close:hover { color: #fff; }
        .form-group {
            margin-bottom: 1.5rem;
            text-align: left;
        }
        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            color: #ffd700;
            font-weight: bold;
        }
        .form-group input, .form-group select, .form-group textarea {
            width: 100%;
            padding: 0.8rem;
            border-radius: 8px;
            border: 1px solid rgba(255,215,0,0.3);
            background: rgba(255,255,255,0.1);
            color: #fff;
            font-size: 1rem;
        }
        .admin-tabs {
            display: flex;
            gap: 1rem;
            margin-bottom: 2rem;
            border-bottom: 2px solid rgba(255,215,0,0.3);
        }
        .admin-tab {
            padding: 1rem 2rem;
            background: transparent;
            border: none;
            color: #fff;
            cursor: pointer;
            border-bottom: 3px solid transparent;
        }
        .admin-tab.active {
            color: #ffd700;
            border-bottom-color: #ffd700;
        }
        .tab-content { display: none; }
        .tab-content.active { display: block; }
        table {
            width: 100%;
            background: rgba(255,255,255,0.05);
            border-radius: 10px;
        }
        th, td {
            padding: 1rem;
            text-align: left;
            border-bottom: 1px solid rgba(255,215,0,0.2);
        }
        th {
            background: rgba(255,215,0,0.2);
            color: #ffd700;
        }
        .status-new {
            background: #4ecca3;
            color: #1a1a2e;
            padding: 0.3rem 0.8rem;
            border-radius: 20px;
            font-size: 0.85rem;
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">⌚ Montres Premium</div>
            <ul class="nav-links">
                <li><a href="#watches">Koleksiyon</a></li>
                <li><button class="admin-btn" onclick="openLogin()">🔐 Admin</button></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <h1>Lüks Saat Koleksiyonu</h1>
    </section>

    <div class="container">
        <div id="watches" class="watches-grid"></div>
    </div>

    <!-- Login Modal -->
    <div id="loginModal" class="modal">
        <div class="modal-content" style="max-width: 400px;">
            <span class="close" onclick="closeLogin()">&times;</span>
            <h2 style="color: #ffd700; text-align: center; margin-bottom: 2rem;">🔐 Admin Girişi</h2>
            <form onsubmit="login(event)">
                <div class="form-group">
                    <label>Kullanıcı Adı</label>
                    <input type="text" id="username" required>
                </div>
                <div class="form-group">
                    <label>Şifre</label>
                    <input type="password" id="password" required>
                </div>
                <button type="submit" class="btn">Giriş Yap</button>
                <p style="text-align: center; margin-top: 1rem; color: #4ecca3; font-size: 0.95rem;">
                    <strong>Varsayılan bilgiler:</strong><br>
                    Kullanıcı adı: <strong>admin</strong><br>
                    Şifre: <strong>admin123</strong>
                </p>
            </form>
        </div>
    </div>

    <!-- Admin Panel -->
    <div id="adminModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeAdmin()">&times;</span>
            <h2 style="color: #ffd700; text-align: center;">Admin Paneli</h2>
            <p style="text-align: center; margin-bottom: 2rem; color: #4ecca3;">Hoş geldiniz! <button onclick="logout()" style="background: #ff6b6b; color: white; border: none; padding: 0.5rem 1rem; border-radius: 5px; cursor: pointer;">Çıkış Yap</button></p>

            <div class="admin-tabs">
                <button class="admin-tab active" onclick="switchTab('orders')">📦 Siparişler</button>
                <button class="admin-tab" onclick="switchTab('watches')">⌚ Saatler</button>
                <button class="admin-tab" onclick="switchTab('settings')">⚙️ Ayarlar</button>
            </div>

            <div id="ordersTab" class="tab-content active">
                <h3 style="color: #ffd700; margin-bottom: 1rem;">Gelen Siparişler</h3>
                <table>
                    <thead>
                        <tr>
                            <th>No</th>
                            <th>Müşteri</th>
                            <th>Ürün</th>
                            <th>Fiyat</th>
                            <th>Telefon</th>
                            <th>Ödeme</th>
                        </tr>
                    </thead>
                    <tbody id="ordersTable">
                        <tr><td colspan="6" style="text-align: center; padding: 2rem;">Henüz sipariş yok</td></tr>
                    </tbody>
                </table>
            </div>

            <div id="watchesTab" class="tab-content">
                <h3 style="color: #ffd700; margin-bottom: 1rem;">Saat Yönetimi</h3>
                <button class="btn" onclick="addWatch()" style="width: auto; margin-bottom: 1rem;">+ Yeni Saat Ekle</button>
                <div id="watchesList"></div>
            </div>

            <div id="settingsTab" class="tab-content">
                <h3 style="color: #ffd700; margin-bottom: 1rem;">Site Ayarları</h3>
                <form onsubmit="saveSettings(event)">
                    <div class="form-group">
                        <label>İletişim E-posta</label>
                        <input type="email" id="settEmail" value="contact@montrespremium.sn">
                    </div>
                    <div class="form-group">
                        <label>Telefon</label>
                        <input type="tel" id="settPhone" value="+221 77 123 4567">
                    </div>
                    <div class="form-group">
                        <label>Adres</label>
                        <input type="text" id="settAddress" value="Dakar, Senegal">
                    </div>
                    <div class="form-group">
                        <label>Yeni Şifre (boş bırakılabilir)</label>
                        <input type="password" id="newPass" placeholder="Değiştirmek için yeni şifre girin">
                    </div>
                    <button type="submit" class="btn">Kaydet</button>
                </form>
            </div>
        </div>
    </div>

    <!-- Order Modal -->
    <div id="orderModal" class="modal">
        <div class="modal-content" style="max-width: 600px;">
            <span class="close" onclick="closeOrder()">&times;</span>
            <h2 style="color: #ffd700; text-align: center; margin-bottom: 1rem;">Sipariş Ver</h2>
            <div style="background: rgba(255,215,0,0.1); padding: 1rem; border-radius: 10px; margin-bottom: 1rem;">
                <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
                    <span>Ürün:</span>
                    <span id="orderProduct"></span>
                </div>
                <div style="display: flex; justify-content: space-between; font-size: 1.3rem; font-weight: bold; color: #4ecca3;">
                    <span>Toplam:</span>
                    <span id="orderPrice"></span>
                </div>
            </div>
            <form onsubmit="submitOrder(event)">
                <div class="form-group">
                    <label>Ad Soyad *</label>
                    <input type="text" id="custName" required>
                </div>
                <div class="form-group">
                    <label>Telefon *</label>
                    <input type="tel" id="custPhone" required>
                </div>
                <div class="form-group">
                    <label>Adres *</label>
                    <textarea id="custAddress" rows="2" required></textarea>
                </div>
                <div class="form-group">
                    <label>Şehir *</label>
                    <select id="custCity" required>
                        <option value="">Seçiniz</option>
                        <option value="Dakar">Dakar</option>
                        <option value="Thiès">Thiès</option>
                        <option value="Saint-Louis">Saint-Louis</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Ödeme Yöntemi *</label>
                    <select id="payMethod" required>
                        <option value="">Seçiniz</option>
                        <option value="Orange Money">Orange Money</option>
                        <option value="Wave">Wave</option>
                        <option value="Free Money">Free Money</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Ödeme Numarası *</label>
                    <input type="tel" id="payNumber" required>
                </div>
                <button type="submit" class="btn">Siparişi Onayla</button>
            </form>
        </div>
    </div>

    <script>
        function showToast(message, isError = false) {
            const toast = document.createElement('div');
            toast.className = 'toast' + (isError ? ' error' : '');
            toast.innerHTML = `<span style="font-size: 1.5rem;">${isError ? '❌' : '✅'}</span> ${message}`;
            document.body.appendChild(toast);
            setTimeout(() => {
                toast.style.animation = 'slideOut 0.3s ease-in';
                setTimeout(() => toast.remove(), 300);
            }, 3000);
        }

        function setButtonLoading(btn, loading) {
            if (loading) {
                btn.disabled = true;
                btn.dataset.originalText = btn.innerHTML;
                btn.innerHTML = '<span class="loading"></span>';
            } else {
                btn.disabled = false;
                btn.innerHTML = btn.dataset.originalText;
            }
        }

        const defaultWatches = [
            { id: 1, brand: 'Rolex', model: 'Submariner', price: 8850000, desc: 'Orijinal kutu, 2020 model' },
            { id: 2, brand: 'Omega', model: 'Speedmaster', price: 5015000, desc: 'Safir cam' },
            { id: 3, brand: 'Patek Philippe', model: 'Calatrava', price: 14750000, desc: 'Sınırlı üretim' },
            { id: 4, brand: 'Audemars Piguet', model: 'Royal Oak', price: 20650000, desc: 'İkonik tasarım' }
        ];

        let watches = JSON.parse(localStorage.getItem('watches')) || [...defaultWatches];
        let orders = JSON.parse(localStorage.getItem('orders')) || [];
        let settings = JSON.parse(localStorage.getItem('settings')) || { user: 'admin', pass: 'admin123' };
        let currentOrder = {};

        function loadWatches() {
            document.getElementById('watches').innerHTML = watches.map(w => `
                <div class="watch-card">
                    <div class="watch-image">⌚</div>
                    <div class="brand">${w.brand}</div>
                    <h3>${w.model}</h3>
                    <div class="price">${w.price.toLocaleString()} FCFA</div>
                    <p style="color: #d0d0d0; margin-bottom: 1rem;">${w.desc}</p>
                    <button class="btn" onclick="openOrder('${w.brand} ${w.model}', ${w.price})">Sipariş Ver</button>
                </div>
            `).join('');
        }

        function openLogin() {
            document.getElementById('loginModal').style.display = 'block';
        }

        function closeLogin() {
            document.getElementById('loginModal').style.display = 'none';
        }

        function login(e) {
            e.preventDefault();
            const btn = e.target.querySelector('button[type="submit"]');
            setButtonLoading(btn, true);
            
            setTimeout(() => {
                const u = document.getElementById('username').value.trim();
                const p = document.getElementById('password').value.trim();
                
                if (u === settings.user && p === settings.pass) {
                    closeLogin();
                    document.getElementById('adminModal').style.display = 'block';
                    loadOrders();
                    loadWatchesAdmin();
                    showToast('Başarıyla giriş yapıldı! 🎉');
                } else {
                    showToast('Kullanıcı adı veya şifre hatalı!', true);
                }
                setButtonLoading(btn, false);
            }, 500);
        }

        function logout() {
            closeAdmin();
        }

        function closeAdmin() {
            document.getElementById('adminModal').style.display = 'none';
        }

        function switchTab(tab) {
            document.querySelectorAll('.admin-tab').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
            event.target.classList.add('active');
            document.getElementById(tab + 'Tab').classList.add('active');
        }

        function loadOrders() {
            const tbody = document.getElementById('ordersTable');
            if (orders.length === 0) {
                tbody.innerHTML = '<tr><td colspan="6" style="text-align: center; padding: 2rem;">Henüz sipariş yok</td></tr>';
            } else {
                tbody.innerHTML = orders.map(o => `
                    <tr>
                        <td>${o.number}</td>
                        <td>${o.name}</td>
                        <td>${o.product}</td>
                        <td>${o.price.toLocaleString()} FCFA</td>
                        <td>${o.phone}</td>
                        <td><span class="status-new">${o.payment}</span></td>
                    </tr>
                `).join('');
            }
        }

        function loadWatchesAdmin() {
            document.getElementById('watchesList').innerHTML = watches.map((w, i) => `
                <div style="background: rgba(255,255,255,0.05); padding: 1.5rem; border-radius: 10px; margin-bottom: 1rem; display: flex; justify-content: space-between; align-items: center;">
                    <div>
                        <h4 style="color: #ffd700;">${w.brand} ${w.model}</h4>
                        <p>${w.price.toLocaleString()} FCFA</p>
                    </div>
                    <button onclick="deleteWatch(${i})" style="background: #ff6b6b; color: white; border: none; padding: 0.5rem 1rem; border-radius: 5px; cursor: pointer;">Sil</button>
                </div>
            `).join('');
        }

        function addWatch() {
            const brand = prompt('Marka:');
            if (!brand) return;
            const model = prompt('Model:');
            if (!model) return;
            const price = parseInt(prompt('Fiyat (FCFA):'));
            if (!price) return;
            const desc = prompt('Açıklama:');
            if (!desc) return;
            
            watches.push({ id: Date.now(), brand, model, price, desc });
            localStorage.setItem('watches', JSON.stringify(watches));
            loadWatches();
            loadWatchesAdmin();
            showToast('Saat başarıyla eklendi! ⌚');
        }

        function deleteWatch(i) {
            if (confirm('Bu saati silmek istediğinizden emin misiniz?')) {
                const watch = watches[i];
                watches.splice(i, 1);
                localStorage.setItem('watches', JSON.stringify(watches));
                loadWatches();
                loadWatchesAdmin();
                showToast(`${watch.brand} ${watch.model} silindi! 🗑️`);
            }
        }

        function saveSettings(e) {
            e.preventDefault();
            const btn = e.target.querySelector('button[type="submit"]');
            setButtonLoading(btn, true);
            
            setTimeout(() => {
                const newPass = document.getElementById('newPass').value;
                if (newPass) settings.pass = newPass;
                localStorage.setItem('settings', JSON.stringify(settings));
                setButtonLoading(btn, false);
                showToast('Ayarlar kaydedildi! ⚙️');
            }, 500);
        }

        function openOrder(product, price) {
            currentOrder = { product, price };
            document.getElementById('orderProduct').textContent = product;
            document.getElementById('orderPrice').textContent = price.toLocaleString() + ' FCFA';
            document.getElementById('orderModal').style.display = 'block';
        }

        function closeOrder() {
            document.getElementById('orderModal').style.display = 'none';
        }

        function submitOrder(e) {
            e.preventDefault();
            const btn = e.target.querySelector('button[type="submit"]');
            setButtonLoading(btn, true);
            
            setTimeout(() => {
                const order = {
                    number: 'MP-' + Date.now(),
                    product: currentOrder.product,
                    price: currentOrder.price,
                    name: document.getElementById('custName').value,
                    phone: document.getElementById('custPhone').value,
                    address: document.getElementById('custAddress').value,
                    city: document.getElementById('custCity').value,
                    payment: document.getElementById('payMethod').value,
                    payNumber: document.getElementById('payNumber').value,
                    date: new Date().toLocaleString('tr-TR')
                };
                orders.push(order);
                localStorage.setItem('orders', JSON.stringify(orders));
                setButtonLoading(btn, false);
                showToast(`Sipariş onaylandı! 🎉 No: ${order.number}`);
                closeOrder();
                e.target.reset();
            }, 800);
        }

        loadWatches();
    </script>
</body>
</html>
