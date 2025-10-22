<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>خيام مضلات الأحساء</title>
    <style>
        body {
            font-family: 'Cairo', Arial, sans-serif;
            background: #f8f8f8;
            direction: rtl;
            margin: 0;
            padding: 0;
        }
        header {
            background: #00796b;
            color: white;
            padding: 2em 1em;
            text-align: center;
        }
        .info {
            background: white;
            margin: 2em auto;
            max-width: 400px;
            padding: 2em;
            box-shadow: 0 0 10px #ccc;
            border-radius: 10px;
        }
        .info h2 {
            color: #00796b;
            margin-top: 0;
        }
        .info p {
            font-size: 1.2em;
        }
        .services {
            max-width: 1000px;
            margin: 2em auto;
            display: flex;
            flex-wrap: wrap;
            gap: 30px;
            justify-content: center;
        }
        .service-card {
            background: white;
            width: 260px;
            border-radius: 10px;
            box-shadow: 0 0 8px #ccc;
            overflow: hidden;
            text-align: center;
            transition: transform 0.2s;
        }
        .service-card:hover {
            transform: scale(1.04);
        }
        .service-card img {
            width: 100%;
            height: 130px;
            object-fit: cover;
        }
        .service-card h3 {
            color: #00796b;
            margin: 0.7em 0 0.3em 0;
        }
        .service-card p {
            padding: 0 1em 1em 1em;
            color: #555;
            font-size: 1em;
        }
        .contact-form {
            max-width: 500px;
            margin: 2em auto;
            background: white;
            padding: 2em;
            border-radius: 10px;
            box-shadow: 0 0 10px #ccc;
        }
        .contact-form h2 {
            color: #00796b;
            margin-bottom: 1em;
            text-align: center;
        }
        .contact-form label {
            display: block;
            margin: 0.7em 0 0.3em 0;
            color: #333;
        }
        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 0.7em;
            margin-bottom: 1em;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 1em;
            box-sizing: border-box;
        }
        .contact-form button {
            background: #00796b;
            color: white;
            padding: 0.7em 2em;
            border: none;
            border-radius: 6px;
            font-size: 1.1em;
            cursor: pointer;
        }
        .contact-form .social {
            display: flex;
            justify-content: center;
            gap: 18px;
            margin-top: 1em;
        }
        .contact-form .social a {
            color: #00796b;
            font-size: 2em;
            text-decoration: none;
            transition: color 0.2s;
        }
        .contact-form .social a:hover {
            color: #333;
        }
        .contact-form .social svg {
            vertical-align: middle;
        }
        footer {
            text-align: center;
            padding: 1em;
            background: #eee;
            color: #555;
            margin-top: 2em;
        }
    </style>
    <!-- أيقونات FontAwesome -->
    <script src="https://kit.fontawesome.com/4c3b2a8f97.js" crossorigin="anonymous"></script>
</head>
<body>
    <header>
        <h1>خيام مضلات الأحساء</h1>
        <p>أفضل الحلول لتظليل الحدائق والمخيمات في الأحساء</p>
    </header>
    <section class="info">
        <h2>معلومات التواصل</h2>
        <p><strong>العنوان:</strong> الأحساء - الهفوف</p>
        <p><strong>رقم الهاتف:</strong> <a href="tel:0551987351">0551987351</a></p>
    </section>
    <section class="services">
        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1465101046530-73398c7f28ca?auto=format&fit=crop&w=400&q=80" alt="مظلات">
            <h3>قسم المظلات</h3>
            <p>تركيب جميع أنواع المظلات للحدائق والمواقف والأماكن العامة بأجود الخامات.</p>
        </div>
        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&w=400&q=80" alt="خيام">
            <h3>قسم الخيام</h3>
            <p>خيام للمناسبات والمخيمات، تصاميم متنوعة وجودة عالية لضمان الراحة.</p>
        </div>
        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1500534314209-a25ddb2bd429?auto=format&fit=crop&w=400&q=80" alt="سواتر">
            <h3>قسم السواتر</h3>
            <p>سواتر لحماية الخصوصية وتوفير الأمان للحدائق والمباني.</p>
        </div>
        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1496307653780-42ee777d4842?auto=format&fit=crop&w=400&q=80" alt="برجولا">
            <h3>قسم البرجولا</h3>
            <p>برجولات عصرية للحدائق والاستراحات، تعطي مظهراً جمالياً فريداً.</p>
        </div>
        <div class="service-card">
            <img src="https://images.unsplash.com/photo-1519125323398-675f0ddb6308?auto=format&fit=crop&w=400&q=80" alt="تنسيق حدائق">
            <h3>قسم تنسيق حدائق</h3>
            <p>تصميم وتنسيق حدائق مميزة بأفكار مبتكرة وخدمات متكاملة.</p>
        </div>
    </section>
    <section class="contact-form">
        <h2>نموذج التواصل</h2>
        <form>
            <label for="name">الاسم</label>
            <input type="text" id="name" name="name" placeholder="اكتب اسمك">

            <label for="phone">رقم الهاتف</label>
            <input type="tel" id="phone" name="phone" placeholder="مثال: 0551987351">

            <label for="email">البريد الإلكتروني</label>
            <input type="email" id="email" name="email" placeholder="example@email.com">

            <label for="message">رسالتك</label>
            <textarea id="message" name="message" rows="4" placeholder="اكتب رسالتك هنا"></textarea>
            
            <button type="submit">إرسال</button>
        </form>
        <div class="social">
            <a href="https://facebook.com/" target="_blank" title="فيس بوك"><i class="fab fa-facebook"></i></a>
            <a href="https://tiktok.com/" target="_blank" title="تيك توك"><i class="fab fa-tiktok"></i></a>
            <a href="https://instagram.com/" target="_blank" title="انستجرام"><i class="fab fa-instagram"></i></a>
        </div>
    </section>
    <footer>
        &copy; 2025 خيام مضلات الأحساء
    </footer>
</body>
</html>