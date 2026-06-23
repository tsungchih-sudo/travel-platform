<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- 社群轉發專用設定 (OG Tags) -->
    <title>凱創平台 1 - 旅遊體驗與佔位系統</title>
    <meta property="og:title" content="凱創平台 1 - 立即參與旅遊名額佔位">
    <meta property="og:description" content="點擊進入凱創旅遊平台，查看最新行程與即時佔位資訊。">
    <meta property="og:type" content="website">
    <meta property="og:image" content="https://via.placeholder.com/1200x630/3b82f6/ffffff?text=KAICHUANG+TRAVEL">
    
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore-compat.js"></script>

    <script>
        const firebaseConfig = {
            apiKey: "AIzaSyBsAENtscdPU_Oi2OgQ5sKFx1VJoIqyTfI",
            authDomain: "kctravel-dfc1d.firebaseapp.com",
            projectId: "kctravel-dfc1d",
            storageBucket: "kctravel-dfc1d.firebasestorage.app",
            messagingSenderId: "799671203234",
            appId: "1:799671203234:web:7760f93d8ce4584207aefb"
        };
        firebase.initializeApp(firebaseConfig);
        window.db = firebase.firestore();
    </script>
</head>
<body class="bg-gray-100 p-4">
    <main class="max-w-md mx-auto bg-white rounded-xl shadow-lg p-6">
        <h1 class="text-xl font-bold mb-4">凱創平台 1</h1>
        <button id="btn-share" onclick="handleShare()" class="w-full bg-emerald-600 text-white py-3 rounded-lg font-bold">
            📤 轉發給朋友/分享到社群
        </button>
    </main>

    <script>
        window.handleShare = function() {
            // 這是給行動裝置（LINE/FB）的分享功能
            if (navigator.share) {
                navigator.share({
                    title: '凱創旅遊平台',
                    text: '快來看看凱創平台的旅遊資訊與佔位！',
                    url: window.location.href
                }).catch(() => console.log("分享被取消"));
            } else {
                // 備用方案：複製連結
                navigator.clipboard.writeText(window.location.href);
                alert("網址已複製，您可以直接貼到 LINE 或 FB 發送！");
            }
        }
    </script>
</body>
</html>
