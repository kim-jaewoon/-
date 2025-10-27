<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>송화 포인트 관리 Pro</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #FF6B6B 0%, #FF8E53 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 600px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 2em;
            margin-bottom: 10px;
        }

        .badge {
            display: inline-block;
            background: rgba(255,255,255,0.3);
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }

        .card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            margin-bottom: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .input-group {
            margin-bottom: 20px;
        }

        .input-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #333;
        }

        .input-group input {
            width: 100%;
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        .input-group input:focus {
            outline: none;
            border-color: #FF6B6B;
        }

        .btn {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-primary {
            background: linear-gradient(135deg, #FF6B6B 0%, #FF8E53 100%);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(255, 107, 107, 0.4);
        }

        .btn-secondary {
            background: #f0f0f0;
            color: #333;
            margin-top: 10px;
        }

        .login-screen, .main-screen {
            display: none;
        }

        .login-screen.active, .main-screen.active {
            display: block;
        }

        .user-info {
            text-align: center;
            margin-bottom: 20px;
        }

        .user-info h2 {
            color: #333;
            margin-bottom: 10px;
        }

        .user-info .tier {
            display: inline-block;
            background: linear-gradient(135deg, #FFD700 0%, #FFA500 100%);
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 14px;
            font-weight: bold;
            margin-top: 5px;
        }

        .point-display {
            background: linear-gradient(135deg, #FF6B6B 0%, #FF8E53 100%);
            color: white;
            text-align: center;
            padding: 40px 20px;
            border-radius: 15px;
            margin-bottom: 20px;
        }

        .point-display .label {
            font-size: 14px;
            opacity: 0.9;
            margin-bottom: 10px;
        }

        .point-display .amount {
            font-size: 48px;
            font-weight: bold;
            margin-bottom: 5px;
        }

        .point-display .unit {
            font-size: 24px;
            opacity: 0.9;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 10px;
            margin-top: 15px;
        }

        .stat-item {
            text-align: center;
            padding: 10px;
            background: rgba(255,255,255,0.2);
            border-radius: 10px;
        }

        .stat-item .value {
            font-size: 18px;
            font-weight: bold;
        }

        .stat-item .label {
            font-size: 11px;
            opacity: 0.8;
            margin-top: 3px;
        }

        .action-buttons {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-bottom: 20px;
        }

        .action-btn {
            padding: 15px;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .action-btn.earn {
            background: #4CAF50;
            color: white;
        }

        .action-btn.use {
            background: #FF6B6B;
            color: white;
        }

        .action-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        .history-list {
            max-height: 400px;
            overflow-y: auto;
        }

        .history-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            border-bottom: 1px solid #f0f0f0;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(-20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .history-item:last-child {
            border-bottom: none;
        }

        .history-info .desc {
            font-weight: 600;
            margin-bottom: 5px;
        }

        .history-info .date {
            font-size: 12px;
            color: #999;
        }

        .history-amount {
            font-size: 18px;
            font-weight: bold;
        }

        .history-amount.earn {
            color: #4CAF50;
        }

        .history-amount.use {
            color: #FF6B6B;
        }

        .empty-message {
            text-align: center;
            padding: 40px;
            color: #999;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            padding: 20px;
        }

        .modal.active {
            display: flex;
            align-items: center;
            justify-content: center;
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background: white;
            border-radius: 20px;
            padding: 30px;
            max-width: 400px;
            width: 100%;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .modal-header {
            font-size: 20px;
            font-weight: bold;
            margin-bottom: 20px;
            text-align: center;
        }

        .modal-buttons {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 20px;
        }

        .logout-btn {
            background: #ff4444;
            color: white;
            margin-top: 20px;
        }

        .loading {
            text-align: center;
            padding: 40px;
            color: white;
        }

        .loading-spinner {
            border: 4px solid rgba(255,255,255,0.3);
            border-top: 4px solid white;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- 헤더 -->
        <div class="header">
            <h1>🌟 송화</h1>
            <p>포인트 관리 시스템</p>
            <span class="badge">PRO 버전</span>
        </div>

        <!-- 로딩 화면 -->
        <div class="loading" id="loadingScreen">
            <div class="loading-spinner"></div>
            <p>로딩 중...</p>
        </div>

        <!-- 로그인 화면 -->
        <div class="login-screen" id="loginScreen">
            <div class="card">
                <h2 style="text-align: center; margin-bottom: 30px;">로그인</h2>
                <div class="input-group">
                    <label>전화번호</label>
                    <input type="tel" id="loginPhone" placeholder="01012345678">
                </div>
                <div class="input-group">
                    <label>비밀번호</label>
                    <input type="password" id="loginPassword" placeholder="비밀번호 입력">
                </div>
                <button class="btn btn-primary" onclick="login()">로그인</button>
                <button class="btn btn-secondary" onclick="showRegister()">회원가입</button>
            </div>
            
            <div class="card" style="text-align: center; color: #666; font-size: 14px;">
                <p>💡 Firebase 연동 버전</p>
                <p style="margin-top: 10px;">실시간 데이터 동기화</p>
            </div>
        </div>

        <!-- 회원가입 화면 -->
        <div class="login-screen" id="registerScreen">
            <div class="card">
                <h2 style="text-align: center; margin-bottom: 30px;">회원가입</h2>
                <div class="input-group">
                    <label>이름</label>
                    <input type="text" id="registerName" placeholder="홍길동">
                </div>
                <div class="input-group">
                    <label>전화번호</label>
                    <input type="tel" id="registerPhone" placeholder="01012345678">
                </div>
                <div class="input-group">
                    <label>비밀번호</label>
                    <input type="password" id="registerPassword" placeholder="비밀번호 (6자 이상)">
                </div>
                <button class="btn btn-primary" onclick="register()">가입하기</button>
                <button class="btn btn-secondary" onclick="showLogin()">로그인으로 돌아가기</button>
            </div>
        </div>

        <!-- 메인 화면 -->
        <div class="main-screen" id="mainScreen">
            <div class="card">
                <div class="user-info">
                    <h2 id="userName">홍길동</h2>
                    <p style="color: #666; font-size: 14px;" id="userPhone">010-1234-5678</p>
                    <span class="tier" id="userTier">일반 회원</span>
                </div>

                <div class="point-display">
                    <div class="label">내 포인트</div>
                    <div>
                        <span class="amount" id="pointAmount">0</span>
                        <span class="unit">P</span>
                    </div>
                    <div class="stats-grid">
                        <div class="stat-item">
                            <div class="value" id="totalEarned">0</div>
                            <div class="label">총 적립</div>
                        </div>
                        <div class="stat-item">
                            <div class="value" id="totalUsed">0</div>
                            <div class="label">총 사용</div>
                        </div>
                        <div class="stat-item">
                            <div class="value" id="visitCount">0</div>
                            <div class="label">방문 횟수</div>
                        </div>
                    </div>
                </div>

                <div class="action-buttons">
                    <button class="action-btn earn" onclick="showPointModal('earn')">적립하기</button>
                    <button class="action-btn use" onclick="showPointModal('use')">사용하기</button>
                </div>

                <button class="btn logout-btn" onclick="logout()">로그아웃</button>
            </div>

            <div class="card">
                <h3 style="margin-bottom: 20px;">포인트 내역</h3>
                <div class="history-list" id="historyList">
                    <div class="empty-message">포인트 내역이 없습니다</div>
                </div>
            </div>
        </div>
    </div>

    <!-- 포인트 적립/사용 모달 -->
    <div class="modal" id="pointModal">
        <div class="modal-content">
            <div class="modal-header" id="modalTitle">포인트 적립</div>
            <div class="input-group">
                <label>포인트</label>
                <input type="number" id="pointInput" placeholder="금액 입력">
            </div>
            <div class="input-group">
                <label>메모 (선택)</label>
                <input type="text" id="memoInput" placeholder="예: 갈비찜 주문">
            </div>
            <div class="modal-buttons">
                <button class="btn btn-secondary" onclick="closeModal()">취소</button>
                <button class="btn btn-primary" id="confirmBtn" onclick="confirmPoint()">확인</button>
            </div>
        </div>
    </div>

    <script>
        // ⚠️ Firebase 설정이 필요합니다!
        // 이 버전은 Firebase를 사용하는 예제입니다.
        // 실제로 사용하려면 Firebase 프로젝트를 만들고 설정을 입력해야 합니다.
        
        let currentUser = null;
        let pointAction = null;

        // 임시: 로컬 스토리지 사용 (Firebase 대신)
        // 실제로는 Firebase Realtime Database나 Firestore를 사용합니다
        
        document.addEventListener('DOMContentLoaded', function() {
            setTimeout(() => {
                document.getElementById('loadingScreen').style.display = 'none';
                
                const savedUser = localStorage.getItem('currentUserPro');
                if (savedUser) {
                    currentUser = JSON.parse(savedUser);
                    showMainScreen();
                } else {
                    showLogin();
                }
            }, 1000);
        });

        function getTier(points) {
            if (points >= 50000) return 'VIP 회원';
            if (points >= 30000) return '골드 회원';
            if (points >= 10000) return '실버 회원';
            return '일반 회원';
        }

        function register() {
            const name = document.getElementById('registerName').value;
            const phone = document.getElementById('registerPhone').value;
            const password = document.getElementById('registerPassword').value;

            if (!name || !phone || !password) {
                alert('모든 정보를 입력해주세요!');
                return;
            }

            if (password.length < 6) {
                alert('비밀번호는 6자 이상이어야 합니다!');
                return;
            }

            const users = JSON.parse(localStorage.getItem('usersPro') || '{}');
            
            if (users[phone]) {
                alert('이미 가입된 전화번호입니다!');
                return;
            }

            users[phone] = {
                name: name,
                phone: phone,
                password: password,
                points: 0,
                totalEarned: 0,
                totalUsed: 0,
                visitCount: 0,
                history: [],
                createdAt: new Date().toISOString()
            };

            localStorage.setItem('usersPro', JSON.stringify(users));
            alert('🎉 회원가입이 완료되었습니다!');
            showLogin();
        }

        function login() {
            const phone = document.getElementById('loginPhone').value;
            const password = document.getElementById('loginPassword').value;

            if (!phone || !password) {
                alert('전화번호와 비밀번호를 입력해주세요!');
                return;
            }

            const users = JSON.parse(localStorage.getItem('usersPro') || '{}');
            const user = users[phone];

            if (!user) {
                alert('등록되지 않은 전화번호입니다!');
                return;
            }

            if (user.password !== password) {
                alert('비밀번호가 일치하지 않습니다!');
                return;
            }

            currentUser = user;
            localStorage.setItem('currentUserPro', JSON.stringify(user));
            showMainScreen();
        }

        function logout() {
            if (confirm('로그아웃 하시겠습니까?')) {
                currentUser = null;
                localStorage.removeItem('currentUserPro');
                showLogin();
            }
        }

        function showLogin() {
            document.getElementById('loginScreen').classList.add('active');
            document.getElementById('registerScreen').classList.remove('active');
            document.getElementById('mainScreen').classList.remove('active');
        }

        function showRegister() {
            document.getElementById('loginScreen').classList.remove('active');
            document.getElementById('registerScreen').classList.add('active');
        }

        function showMainScreen() {
            document.getElementById('loginScreen').classList.remove('active');
            document.getElementById('registerScreen').classList.remove('active');
            document.getElementById('mainScreen').classList.add('active');
            updateDisplay();
        }

        function updateDisplay() {
            document.getElementById('userName').textContent = currentUser.name;
            document.getElementById('userPhone').textContent = currentUser.phone;
            document.getElementById('pointAmount').textContent = currentUser.points.toLocaleString();
            document.getElementById('userTier').textContent = getTier(currentUser.points);
            document.getElementById('totalEarned').textContent = (currentUser.totalEarned || 0).toLocaleString();
            document.getElementById('totalUsed').textContent = (currentUser.totalUsed || 0).toLocaleString();
            document.getElementById('visitCount').textContent = currentUser.visitCount || 0;
            
            updateHistory();
        }

        function updateHistory() {
            const historyList = document.getElementById('historyList');
            
            if (!currentUser.history || currentUser.history.length === 0) {
                historyList.innerHTML = '<div class="empty-message">포인트 내역이 없습니다</div>';
                return;
            }

            historyList.innerHTML = currentUser.history.map(item => `
                <div class="history-item">
                    <div class="history-info">
                        <div class="desc">${item.memo || (item.type === 'earn' ? '포인트 적립' : '포인트 사용')}</div>
                        <div class="date">${item.date}</div>
                    </div>
                    <div class="history-amount ${item.type}">
                        ${item.type === 'earn' ? '+' : '-'}${item.amount.toLocaleString()}P
                    </div>
                </div>
            `).join('');
        }

        function showPointModal(action) {
            pointAction = action;
            document.getElementById('modalTitle').textContent = 
                action === 'earn' ? '포인트 적립' : '포인트 사용';
            document.getElementById('pointInput').value = '';
            document.getElementById('memoInput').value = '';
            document.getElementById('pointModal').classList.add('active');
        }

        function closeModal() {
            document.getElementById('pointModal').classList.remove('active');
        }

        function confirmPoint() {
            const amount = parseInt(document.getElementById('pointInput').value);
            const memo = document.getElementById('memoInput').value;

            if (!amount || amount <= 0) {
                alert('올바른 금액을 입력해주세요!');
                return;
            }

            if (pointAction === 'use' && amount > currentUser.points) {
                alert('포인트 잔액이 부족합니다!');
                return;
            }

            if (pointAction === 'earn') {
                currentUser.points += amount;
                currentUser.totalEarned = (currentUser.totalEarned || 0) + amount;
                currentUser.visitCount = (currentUser.visitCount || 0) + 1;
            } else {
                currentUser.points -= amount;
                currentUser.totalUsed = (currentUser.totalUsed || 0) + amount;
            }

            const now = new Date();
            const dateStr = `${now.getMonth()+1}/${now.getDate()} ${now.getHours()}:${String(now.getMinutes()).padStart(2, '0')}`;
            
            if (!currentUser.history) {
                currentUser.history = [];
            }
            
            currentUser.history.unshift({
                type: pointAction,
                amount: amount,
                memo: memo,
                date: dateStr,
                timestamp: now.toISOString()
            });

            saveCurrentUser();
            updateDisplay();
            closeModal();
            
            const message = pointAction === 'earn' ? 
                `✅ ${amount.toLocaleString()}P가 적립되었습니다!` :
                `✅ ${amount.toLocaleString()}P가 사용되었습니다!`;
            alert(message);
        }

        function saveCurrentUser() {
            const users = JSON.parse(localStorage.getItem('usersPro') || '{}');
            users[currentUser.phone] = currentUser;
            localStorage.setItem('usersPro', JSON.stringify(users));
            localStorage.setItem('currentUserPro', JSON.stringify(currentUser));
        }
    </script>
</body>
</html>
