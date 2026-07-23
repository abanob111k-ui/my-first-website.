<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مطعم البحار - للمأكولات البحرية</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f8fafc;
            color: #0f172a;
            line-height: 1.6;
        }
        header {
            background: #0284c7;
            color: white;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        header h1 {
            font-size: 1.5rem;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin-right: 1.5rem;
            font-weight: 600;
        }
        .hero {
            background: linear-gradient(rgba(2, 132, 199, 0.75), rgba(15, 23, 42, 0.85)), 
                        url('https://images.unsplash.com/photo-1534422298391-e4f8c172dddb?q=80&w=1200') center/cover;
            color: white;
            text-align: center;
            padding: 6rem 1rem;
        }
        .hero h2 {
            font-size: 2.8rem;
            margin-bottom: 1rem;
        }
        .btn {
            background-color: #f97316;
            color: white;
            padding: 0.8rem 1.8rem;
            text-decoration: none;
            border-radius: 6px;
            font-weight: bold;
            display: inline-block;
            margin-top: 1.5rem;
            transition: 0.3s;
        }
        .btn:hover {
            background-color: #ea580c;
        }
        .menu {
            padding: 4rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }
        .menu h3 {
            text-align: center;
            font-size: 2.2rem;
            margin-bottom: 2.5rem;
            color: #0369a1;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }
        .card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            text-align: center;
            padding-bottom: 1.5rem;
        }
        .card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        .card h4 {
            margin: 1rem 0 0.5rem;
            font-size: 1.3rem;
        }
        .card p {
            font-size: 0.95rem;
            color: #64748b;
            padding: 0 1.2rem;
        }
        .price {
            font-weight: bold;
            font-size: 1.2rem;
            color: #0284c7;
            margin-top: 1rem;
            display: block;
        }
        footer {
            background: #0f172a;
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>🌊 مطعم البحار الطازجة</h1>
        <nav>
            <a href="#home">الرئيسية</a>
            <a href="#menu">قائمة الطعام</a>
            <a href="#contact">تواصل معنا</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <h2>أشهى المأكولات البحرية من البحر إلى طاولتك مباشرة</h2>
        <p>نضمن لك طعم البحر الحقيقي بأعلى جودة، وأفضل تتبيلات المأكولات البحرية.</p>
        <a href="#menu" class="btn">استكشف قائمة الأطباق</a>
    </section>

    <section class="menu" id="menu">
        <h3>الأطباق الأكثر طلباً</h3>
        <div class="grid">
            <div class="card">
                <img src="https://images.unsplash.com/photo-1559742811-822863c46f83?q=80&w=600" alt="شوربة سي فود">
                <h4>شوربة السي فود الفاخرة</h4>
                <p>خليط غني من الجمبري، الكابوريا، وقطع السمك المخفوقة بالكريمة الغنية.</p>
                <span class="price">75.00</span>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1519708227418-c8fd9a32b7a2?q=80&w=600" alt="سمك مشوي">
                <h4>سمك دنيس مشوي بالزيت والليمون</h4>
                <p>سمك طازج متبل بالأعشاب الطبيعية ومشوي على الفحم.</p>
                <span class="price">120.00</span>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1565680018434-b513d5e5fd47?q=80&w=600" alt="جمبري جامبو">
                <h4>طبق جمبري جامبو مقلي</h4>
                <p>قطع الجمبري المتبلة والمقرمشة تقدم مع صوص التارتار الخاص.</p>
                <span class="price">160.00</span>
            </div>
        </div>
    </section>

    <footer id="contact">
        <p>مطعم البحار للمأكولات البحرية © جميع الحقوق محفوظة</p>
        <p>للطلبات والتوصيل: <strong>0123456789</strong> | العنوان: شارع الشاطئ، المدينة</p>
    </footer>

</body>
</html>
