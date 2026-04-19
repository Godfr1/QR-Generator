<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>QR Code Generator Pro</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: #e0e0e0;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
            padding: 20px;
        }

        h1 {
            font-size: 2.5em;
            color: #00d4ff;
            margin-bottom: 10px;
            text-shadow: 0 0 20px rgba(0, 212, 255, 0.5);
        }

        .subtitle {
            color: #a0a0a0;
            font-size: 1.1em;
        }

        .lang-switcher {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
        }

        .lang-btn {
            background: #2a2a4a;
            border: 2px solid #00d4ff;
            color: #00d4ff;
            padding: 10px 20px;
            margin: 0 5px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            transition: all 0.3s;
        }

        .lang-btn:hover {
            background: #00d4ff;
            color: #1a1a2e;
            transform: translateY(-2px);
        }

        .lang-btn.active {
            background: #00d4ff;
            color: #1a1a2e;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        .panel {
            background: #2a2a4a;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
        }

        .panel h2 {
            color: #00d4ff;
            margin-bottom: 20px;
            font-size: 1.8em;
        }

        .input-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #b0b0b0;
            font-weight: 500;
        }

        textarea, input, select {
            width: 100%;
            background: #1a1a2e;
            border: 2px solid #3a3a5a;
            border-radius: 10px;
            padding: 15px;
            color: #e0e0e0;
            font-size: 16px;
            transition: all 0.3s;
            font-family: inherit;
        }

        textarea {
            min-height: 150px;
            resize: vertical;
        }

        textarea:focus, input:focus, select:focus {
            outline: none;
            border-color: #00d4ff;
            box-shadow: 0 0 15px rgba(0, 212, 255, 0.3);
        }

        .char-counter {
            text-align: right;
            margin-top: 5px;
            font-size: 14px;
            color: #808080;
        }

        .char-counter.warning {
            color: #ff9800;
        }

        .char-counter.error {
            color: #f44336;
        }

        .tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .tab-btn {
            background: #1a1a2e;
            border: 2px solid #3a3a5a;
            color: #b0b0b0;
            padding: 12px 24px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 15px;
        }

        .tab-btn:hover {
            border-color: #00d4ff;
            color: #00d4ff;
        }

        .tab-btn.active {
            background: #00d4ff;
            color: #1a1a2e;
            border-color: #00d4ff;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .qr-display {
            text-align: center;
            padding: 20px;
        }

        #qrcode {
            display: inline-block;
            padding: 20px;
            background: white;
            border-radius: 15px;
            margin: 20px 0;
            box-shadow: 0 5px 20px rgba(0, 212, 255, 0.3);
        }

        .customize-options {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .color-input-group {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        input[type="color"] {
            width: 60px;
            height: 40px;
            border-radius: 8px;
            cursor: pointer;
        }

        input[type="range"] {
            width: 100%;
        }

        .btn {
            background: linear-gradient(135deg, #00d4ff, #0099cc);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 10px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            width: 100%;
            margin-top: 10px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(0, 212, 255, 0.5);
        }

        .btn:active {
            transform: translateY(0);
        }

        .btn-secondary {
            background: #2a2a4a;
            border: 2px solid #00d4ff;
            color: #00d4ff;
        }

        .btn-secondary:hover {
            background: #3a3a5a;
        }

        .download-options {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 20px;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }

        .feature-card {
            background: #2a2a4a;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            transition: all 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0, 212, 255, 0.3);
        }

        .feature-icon {
            font-size: 3em;
            margin-bottom: 15px;
        }

        .feature-card h3 {
            color: #00d4ff;
            margin-bottom: 10px;
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }

            .customize-options {
                grid-template-columns: 1fr;
            }

            .download-options {
                grid-template-columns: 1fr;
            }

            h1 {
                font-size: 1.8em;
            }

            .lang-switcher {
                position: static;
                text-align: center;
                margin-bottom: 20px;
            }
        }

        .url-input-group {
            display: flex;
            gap: 10px;
        }

        .url-input-group input {
            flex: 1;
        }

        .history {
            margin-top: 20px;
        }

        .history-item {
            background: #1a1a2e;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .history-item:hover {
            background: #252545;
        }

        .qr-size-display {
            text-align: center;
            color: #00d4ff;
            margin-top: 10px;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="lang-switcher">
            <button class="lang-btn active" onclick="setLanguage('uk')">🇺🇦 UA</button>
            <button class="lang-btn" onclick="setLanguage('en')">🇬🇧 EN</button>
        </div>

        <header>
            <h1 data-translate="title">QR Code Generator Pro</h1>
            <p class="subtitle" data-translate="subtitle">Професійний генератор QR-кодів з розширеними можливостями</p>
        </header>

        <div class="main-content">
            <div class="panel">
                <h2 data-translate="contentTitle">Вміст QR-коду</h2>
                
                <div class="tabs">
                    <button class="tab-btn active" onclick="switchTab('text')" data-translate="tabText">Текст</button>
                    <button class="tab-btn" onclick="switchTab('url')" data-translate="tabUrl">URL</button>
                    <button class="tab-btn" onclick="switchTab('email')" data-translate="tabEmail">Email</button>
                    <button class="tab-btn" onclick="switchTab('phone')" data-translate="tabPhone">Телефон</button>
                    <button class="tab-btn" onclick="switchTab('sms')" data-translate="tabSms">SMS</button>
                    <button class="tab-btn" onclick="switchTab('wifi')" data-translate="tabWifi">WiFi</button>
                </div>

                <div id="text-tab" class="tab-content active">
                    <div class="input-group">
                        <label data-translate="textLabel">Введіть текст:</label>
                        <textarea id="text-input" placeholder="Ваш текст тут..." oninput="updateQR()"></textarea>
                        <div class="char-counter" id="char-counter">0 / 1500</div>
                    </div>
                </div>

                <div id="url-tab" class="tab-content">
                    <div class="input-group">
                        <label data-translate="urlLabel">URL адреса:</label>
                        <input type="url" id="url-input" placeholder="https://example.com" oninput="updateQR()">
                    </div>
                </div>

                <div id="email-tab" class="tab-content">
                    <div class="input-group">
                        <label data-translate="emailLabel">Email:</label>
                        <input type="email" id="email-input" placeholder="example@email.com" oninput="updateQR()">
                    </div>
                    <div class="input-group">
                        <label data-translate="subjectLabel">Тема:</label>
                        <input type="text" id="email-subject" placeholder="Тема листа" oninput="updateQR()">
                    </div>
                    <div class="input-group">
                        <label data-translate="messageLabel">Повідомлення:</label>
                        <textarea id="email-body" placeholder="Текст повідомлення" oninput="updateQR()"></textarea>
                    </div>
                </div>

                <div id="phone-tab" class="tab-content">
                    <div class="input-group">
                        <label data-translate="phoneLabel">Номер телефону:</label>
                        <input type="tel" id="phone-input" placeholder="+380123456789" oninput="updateQR()">
                    </div>
                </div>

                <div id="sms-tab" class="tab-content">
                    <div class="input-group">
                        <label data-translate="phoneLabel">Номер телефону:</label>
                        <input type="tel" id="sms-phone" placeholder="+380123456789" oninput="updateQR()">
                    </div>
                    <div class="input-group">
                        <label data-translate="messageLabel">Повідомлення:</label>
                        <textarea id="sms-message" placeholder="Текст SMS" oninput="updateQR()"></textarea>
                    </div>
                </div>

                <div id="wifi-tab" class="tab-content">
                    <div class="input-group">
                        <label data-translate="wifiNetworkLabel">Назва мережі (SSID):</label>
                        <input type="text" id="wifi-ssid" placeholder="WiFi Network" oninput="updateQR()">
                    </div>
                    <div class="input-group">
                        <label data-translate="wifiPasswordLabel">Пароль:</label>
                        <input type="text" id="wifi-password" placeholder="password123" oninput="updateQR()">
                    </div>
                    <div class="input-group">
                        <label data-translate="wifiTypeLabel">Тип шифрування:</label>
                        <select id="wifi-encryption" onchange="updateQR()">
                            <option value="WPA">WPA/WPA2</option>
                            <option value="WEP">WEP</option>
                            <option value="nopass">Без пароля</option>
                        </select>
                    </div>
                </div>

                <button class="btn" onclick="updateQR()" data-translate="generateBtn">Генерувати QR-код</button>
            </div>

            <div class="panel">
                <h2 data-translate="customizeTitle">Налаштування</h2>
                
                <div class="customize-options">
                    <div class="input-group">
                        <label data-translate="sizeLabel">Розмір:</label>
                        <input type="range" id="qr-size" min="128" max="512" value="256" oninput="updateQR()">
                        <div class="qr-size-display" id="size-display">256 x 256 px</div>
                    </div>

                    <div class="input-group">
                        <label data-translate="errorCorrectionLabel">Рівень корекції помилок:</label>
                        <select id="error-level" onchange="updateQR()">
                            <option value="L">Low (7%)</option>
                            <option value="M" selected>Medium (15%)</option>
                            <option value="Q">Quartile (25%)</option>
                            <option value="H">High (30%)</option>
                        </select>
                    </div>

                    <div class="input-group">
                        <label data-translate="foregroundColorLabel">Колір коду:</label>
                        <div class="color-input-group">
                            <input type="color" id="qr-color" value="#000000" onchange="updateQR()">
                            <input type="text" id="qr-color-hex" value="#000000" oninput="updateColorFromHex('qr')">
                        </div>
                    </div>

                    <div class="input-group">
                        <label data-translate="backgroundColorLabel">Колір фону:</label>
                        <div class="color-input-group">
                            <input type="color" id="bg-color" value="#ffffff" onchange="updateQR()">
                            <input type="text" id="bg-color-hex" value="#ffffff" oninput="updateColorFromHex('bg')">
                        </div>
                    </div>
                </div>

                <div class="qr-display">
                    <div id="qrcode"></div>
                </div>

                <div class="download-options">
                    <button class="btn" onclick="downloadQR('png')" data-translate="downloadPng">Завантажити PNG</button>
                    <button class="btn btn-secondary" onclick="downloadQR('svg')" data-translate="downloadSvg">Завантажити SVG</button>
                </div>
            </div>
        </div>

        <div class="features">
            <div class="feature-card">
                <div class="feature-icon">🌍</div>
                <h3 data-translate="feature1Title">Багатомовність</h3>
                <p data-translate="feature1Text">Підтримка української та англійської мов</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">📝</div>
                <h3 data-translate="feature2Title">До 1500 символів</h3>
                <p data-translate="feature2Text">Створюйте QR-коди з великим обсягом даних</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🎨</div>
                <h3 data-translate="feature3Title">Персоналізація</h3>
                <p data-translate="feature3Text">Налаштовуйте кольори та розмір</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">📱</div>
                <h3 data-translate="feature4Title">Різні формати</h3>
                <p data-translate="feature4Text">URL, Email, SMS, WiFi та інше</p>
            </div>
        </div>
    </div>

    <script>
        const translations = {
            uk: {
                title: "QR Code Generator Pro",
                subtitle: "Професійний генератор QR-кодів з розширеними можливостями",
                contentTitle: "Вміст QR-коду",
                customizeTitle: "Налаштування",
                tabText: "Текст",
                tabUrl: "URL",
                tabEmail: "Email",
                tabPhone: "Телефон",
                tabSms: "SMS",
                tabWifi: "WiFi",
                textLabel: "Введіть текст:",
                urlLabel: "URL адреса:",
                emailLabel: "Email:",
                subjectLabel: "Тема:",
                messageLabel: "Повідомлення:",
                phoneLabel: "Номер телефону:",
                wifiNetworkLabel: "Назва мережі (SSID):",
                wifiPasswordLabel: "Пароль:",
                wifiTypeLabel: "Тип шифрування:",
                sizeLabel: "Розмір:",
                errorCorrectionLabel: "Рівень корекції помилок:",
                foregroundColorLabel: "Колір коду:",
                backgroundColorLabel: "Колір фону:",
                generateBtn: "Генерувати QR-код",
                downloadPng: "Завантажити PNG",
                downloadSvg: "Завантажити SVG",
                feature1Title: "Багатомовність",
                feature1Text: "Підтримка української та англійської мов",
                feature2Title: "До 1500 символів",
                feature2Text: "Створюйте QR-коди з великим обсягом даних",
                feature3Title: "Персоналізація",
                feature3Text: "Налаштовуйте кольори та розмір",
                feature4Title: "Різні формати",
                feature4Text: "URL, Email, SMS, WiFi та інше"
            },
            en: {
                title: "QR Code Generator Pro",
                subtitle: "Professional QR Code Generator with Advanced Features",
                contentTitle: "QR Code Content",
                customizeTitle: "Customization",
                tabText: "Text",
                tabUrl: "URL",
                tabEmail: "Email",
                tabPhone: "Phone",
                tabSms: "SMS",
                tabWifi: "WiFi",
                textLabel: "Enter text:",
                urlLabel: "URL address:",
                emailLabel: "Email:",
                subjectLabel: "Subject:",
                messageLabel: "Message:",
                phoneLabel: "Phone number:",
                wifiNetworkLabel: "Network name (SSID):",
                wifiPasswordLabel: "Password:",
                wifiTypeLabel: "Encryption type:",
                sizeLabel: "Size:",
                errorCorrectionLabel: "Error correction level:",
                foregroundColorLabel: "Code color:",
                backgroundColorLabel: "Background color:",
                generateBtn: "Generate QR Code",
                downloadPng: "Download PNG",
                downloadSvg: "Download SVG",
                feature1Title: "Multilingual",
                feature1Text: "Support for Ukrainian and English",
                feature2Title: "Up to 1500 characters",
                feature2Text: "Create QR codes with large amounts of data",
                feature3Title: "Customization",
                feature3Text: "Customize colors and size",
                feature4Title: "Various Formats",
                feature4Text: "URL, Email, SMS, WiFi and more"
            }
        };

        let currentLang = 'uk';
        let currentTab = 'text';
        let qrCodeInstance = null;

        function setLanguage(lang) {
            currentLang = lang;
            document.querySelectorAll('.lang-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            
            document.querySelectorAll('[data-translate]').forEach(element => {
                const key = element.getAttribute('data-translate');
                if (translations[lang][key]) {
                    if (element.tagName === 'INPUT' || element.tagName === 'TEXTAREA') {
                        element.placeholder = translations[lang][key];
                    } else {
                        element.textContent = translations[lang][key];
                    }
                }
            });
        }

        function switchTab(tab) {
            currentTab = tab;
            document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
            
            event.target.classList.add('active');
            document.getElementById(tab + '-tab').classList.add('active');
            
            updateQR();
        }

        function updateCharCounter(text) {
            const counter = document.getElementById('char-counter');
            const length = text.length;
            counter.textContent = `${length} / 1500`;
            
            counter.classList.remove('warning', 'error');
            if (length > 1500) {
                counter.classList.add('error');
            } else if (length > 1200) {
                counter.classList.add('warning');
            }
        }

        function getQRContent() {
            let content = '';
            
            switch(currentTab) {
                case 'text':
                    content = document.getElementById('text-input').value;
                    updateCharCounter(content);
                    break;
                case 'url':
                    content = document.getElementById('url-input').value;
                    break;
                case 'email':
                    const email = document.getElementById('email-input').value;
                    const subject = document.getElementById('email-subject').value;
                    const body = document.getElementById('email-body').value;
                    content = `mailto:${email}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
                    break;
                case 'phone':
                    content = `tel:${document.getElementById('phone-input').value}`;
                    break;
                case 'sms':
                    const smsPhone = document.getElementById('sms-phone').value;
                    const smsMessage = document.getElementById('sms-message').value;
                    content = `sms:${smsPhone}?body=${encodeURIComponent(smsMessage)}`;
                    break;
                case 'wifi':
                    const ssid = document.getElementById('wifi-ssid').value;
                    const password = document.getElementById('wifi-password').value;
                    const encryption = document.getElementById('wifi-encryption').value;
                    content = `WIFI:T:${encryption};S:${ssid};P:${password};;`;
                    break;
            }
            
            return content.substring(0, 1500);
        }

        function updateQR() {
            const content = getQRContent();
            if (!content) return;
            
            const size = document.getElementById('qr-size').value;
            const colorDark = document.getElementById('qr-color').value;
            const colorLight = document.getElementById('bg-color').value;
            const errorLevel = document.getElementById('error-level').value;
            
            document.getElementById('size-display').textContent = `${size} x ${size} px`;
            
            const qrcodeDiv = document.getElementById('qrcode');
            qrcodeDiv.innerHTML = '';
            
            try {
                qrCodeInstance = new QRCode(qrcodeDiv, {
                    text: content,
                    width: parseInt(size),
                    height: parseInt(size),
                    colorDark: colorDark,
                    colorLight: colorLight,
                    correctLevel: QRCode.CorrectLevel[errorLevel]
                });
            } catch (error) {
                console.error('Error generating QR code:', error);
            }
        }

        function updateColorFromHex(type) {
            const hexInput = document.getElementById(type + '-color-hex');
            const colorInput = document.getElementById(type + '-color');
            
            if (/^#[0-9A-F]{6}$/i.test(hexInput.value)) {
                colorInput.value = hexInput.value;
                updateQR();
            }
        }

        document.getElementById('qr-color').addEventListener('change', function() {
            document.getElementById('qr-color-hex').value = this.value;
        });

        document.getElementById('bg-color').addEventListener('change', function() {
            document.getElementById('bg-color-hex').value = this.value;
        });

        function downloadQR(format) {
            const qrcodeDiv = document.getElementById('qrcode');
            
            if (format === 'png') {
                const canvas = qrcodeDiv.querySelector('canvas');
                if (canvas) {
                    const link = document.createElement('a');
                    link.download = 'qrcode.png';
                    link.href = canvas.toDataURL();
                    link.click();
                }
            } else if (format === 'svg') {
                const canvas = qrcodeDiv.querySelector('canvas');
                if (canvas) {
                    const imgData = canvas.toDataURL();
                    const link = document.createElement('a');
                    link.download = 'qrcode.png';
                    link.href = imgData;
                    link.click();
                }
            }
        }

        // Initialize
        window.onload = function() {
            document.getElementById('text-input').value = 'QR Code Generator Pro';
            updateQR();
        };
    </script>
</body>
</html>
