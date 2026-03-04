<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تسجيل ضمان - فيكسر للاتصالات</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .container {
            max-width: 500px;
            width: 100%;
        }

        .card {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .logo {
            font-size: 60px;
            margin-bottom: 10px;
        }

        .header h1 {
            color: #667eea;
            font-size: 1.8em;
            margin-bottom: 5px;
        }

        .header p {
            color: #666;
            font-size: 0.95em;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
            font-size: 0.95em;
        }

        .required {
            color: #f44336;
        }

        input {
            width: 100%;
            padding: 14px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 16px;
            font-family: inherit;
            transition: all 0.3s;
        }

        input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1);
        }

        .btn {
            width: 100%;
            padding: 16px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 1.1em;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 10px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        .btn:active {
            transform: translateY(0);
        }

        .success-message {
            background: #4CAF50;
            color: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            display: none;
            margin-bottom: 20px;
            animation: slideDown 0.3s;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .error-message {
            background: #f44336;
            color: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            display: none;
            margin-bottom: 20px;
            animation: slideDown 0.3s;
        }

        .info-box {
            background: #e3f2fd;
            border-right: 4px solid #2196F3;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            font-size: 0.9em;
            color: #1976d2;
        }

        .footer {
            text-align: center;
            margin-top: 20px;
            color: white;
            font-size: 0.9em;
            opacity: 0.9;
        }

        @media (max-width: 600px) {
            .card {
                padding: 20px;
            }

            .header h1 {
                font-size: 1.5em;
            }

            .logo {
                font-size: 50px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <div class="header">
                <div class="logo">📱</div>
                <h1>تسجيل ضمان</h1>
                <p>فيكسر للاتصالات</p>
            </div>

            <div id="successMessage" class="success-message"></div>
            <div id="errorMessage" class="error-message"></div>

            <div class="info-box">
                ℹ️ يرجى تعبئة جميع البيانات بدقة لضمان معالجة طلب الضمان
            </div>

            <form id="warrantyForm">
                <div class="form-group">
                    <label for="customerName">اسم العميل <span class="required">*</span></label>
                    <input type="text" id="customerName" required placeholder="أدخل اسمك الكامل">
                </div>

                <div class="form-group">
                    <label for="customerPhone">رقم الجوال <span class="required">*</span></label>
                    <input type="tel" id="customerPhone" required placeholder="05xxxxxxxx" pattern="05[0-9]{8}">
                </div>

                <div class="form-group">
                    <label for="phoneModel">موديل الجوال <span class="required">*</span></label>
                    <input type="text" id="phoneModel" required placeholder="مثال: iPhone 15 Pro">
                </div>

                <div class="form-group">
                    <label for="serialNumber">رقم السيريال <span class="required">*</span></label>
                    <input type="text" id="serialNumber" required placeholder="الرقم التسلسلي للجهاز">
                </div>

                <div class="form-group">
                    <label for="invoiceNumber">رقم الفاتورة <span class="required">*</span></label>
                    <input type="text" id="invoiceNumber" required placeholder="رقم فاتورة الشراء">
                </div>

                <button type="submit" class="btn">📤 إرسال الطلب عبر واتساب</button>
            </form>
        </div>

        <div class="footer">
            <p>للاستفسارات: 0590009774</p>
        </div>
    </div>

    <script>
        // رقم الواتساب
        const whatsappNumber = '966590009774'; // رقم الواتساب مع كود الدولة

        // معالجة النموذج
        document.getElementById('warrantyForm').addEventListener('submit', function(e) {
            e.preventDefault();

            // جمع البيانات
            const customerName = document.getElementById('customerName').value.trim();
            const customerPhone = document.getElementById('customerPhone').value.trim();
            const phoneModel = document.getElementById('phoneModel').value.trim();
            const serialNumber = document.getElementById('serialNumber').value.trim();
            const invoiceNumber = document.getElementById('invoiceNumber').value.trim();

            // التحقق من رقم الجوال
            if (!customerPhone.match(/^05[0-9]{8}$/)) {
                showError('رقم الجوال يجب أن يبدأ بـ 05 ويتكون من 10 أرقام');
                return;
            }

            // تكوين رسالة الواتساب
            const message = `
🔔 *طلب تسجيل ضمان جديد*

👤 *اسم العميل:* ${customerName}
📱 *رقم الجوال:* ${customerPhone}
📲 *موديل الجوال:* ${phoneModel}
🔢 *رقم السيريال:* ${serialNumber}
🧾 *رقم الفاتورة:* ${invoiceNumber}

📅 *تاريخ الطلب:* ${new Date().toLocaleString('ar-SA')}

*فيكسر للاتصالات*
            `.trim();

            // تحويل الرسالة لـ URL encoding
            const encodedMessage = encodeURIComponent(message);

            // رابط الواتساب
            const whatsappURL = `https://wa.me/${whatsappNumber}?text=${encodedMessage}`;

            // عرض رسالة النجاح
            showSuccess('✅ جاري فتح واتساب...');

            // فتح الواتساب
            setTimeout(() => {
                window.open(whatsappURL, '_blank');
                
                // إعادة تعيين النموذج بعد 2 ثانية
                setTimeout(() => {
                    document.getElementById('warrantyForm').reset();
                    hideMessages();
                }, 2000);
            }, 500);
        });

        // عرض رسالة النجاح
        function showSuccess(message) {
            const successDiv = document.getElementById('successMessage');
            successDiv.textContent = message;
            successDiv.style.display = 'block';
            document.getElementById('errorMessage').style.display = 'none';
        }

        // عرض رسالة الخطأ
        function showError(message) {
            const errorDiv = document.getElementById('errorMessage');
            errorDiv.textContent = message;
            errorDiv.style.display = 'block';
            document.getElementById('successMessage').style.display = 'none';
        }

        // إخفاء الرسائل
        function hideMessages() {
            document.getElementById('successMessage').style.display = 'none';
            document.getElementById('errorMessage').style.display = 'none';
        }

        // التحقق من رقم الجوال أثناء الكتابة
        document.getElementById('customerPhone').addEventListener('input', function(e) {
            // إزالة أي شيء غير أرقام
            let value = e.target.value.replace(/[^0-9]/g, '');
            
            // التأكد من أنه يبدأ بـ 05
            if (value.length > 0 && !value.startsWith('05')) {
                if (value.startsWith('5')) {
                    value = '0' + value;
                } else if (value.startsWith('0') && value.length > 1 && value[1] !== '5') {
                    value = '05';
                }
            }
            
            // تحديد الطول الأقصى
            if (value.length > 10) {
                value = value.substring(0, 10);
            }
            
            e.target.value = value;
        });
    </script>
</body>
</html>
