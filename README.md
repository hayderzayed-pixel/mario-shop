<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>متجر ماريو - قرطاسية البصرة</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #e63946;
            --primary-dark: #c1121f;
            --secondary: #1d3557;
            --accent: #f4a261;
            --light: #f1faee;
            --white: #ffffff;
            --dark: #1d3557;
            --gray: #457b9d;
            --shadow: 0 10px 40px rgba(29, 53, 87, 0.15);
            --transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Cairo', sans-serif; background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%); color: var(--dark); }
        
        .container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
        
        /* Header */
        header { background: var(--white); box-shadow: var(--shadow); position: sticky; top: 0; z-index: 1000; }
        .header-main { display: flex; justify-content: space-between; align-items: center; padding: 15px 0; }
        .logo { display: flex; align-items: center; gap: 15px; text-decoration: none; }
        .logo-icon {
            width: 55px; height: 55px; background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            border-radius: 15px; display: flex; align-items: center; justify-content: center;
            color: white; font-size: 1.8rem; box-shadow: 0 5px 15px rgba(230, 57, 70, 0.3);
        }
        .logo-text h1 { font-size: 1.8rem; font-weight: 900; color: var(--secondary); }
        .logo-text span { font-size: 0.85rem; color: var(--gray); font-weight: 600; }
        
        .header-actions { display: flex; gap: 15px; align-items: center; }
        .action-btn {
            position: relative; background: none; border: none; font-size: 1.3rem;
            color: var(--secondary); cursor: pointer; padding: 12px; border-radius: 12px;
            transition: var(--transition); width: 45px; height: 45px;
            display: flex; align-items: center; justify-content: center; text-decoration: none;
        }
        .action-btn:hover { background: var(--light); color: var(--primary); transform: translateY(-3px); }
        .badge {
            position: absolute; top: -5px; right: -5px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white; font-size: 0.7rem; width: 22px; height: 22px;
            border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 800;
        }
        
        /* Hero */
        .hero {
            background: linear-gradient(135deg, var(--secondary) 0%, #1a1a2e 50%, var(--primary-dark) 100%);
            color: var(--white); padding: 80px 0; text-align: center;
        }
        .hero h1 { font-size: 3rem; font-weight: 900; margin-bottom: 20px; }
        .hero h1 span { color: var(--accent); }
        .hero p { font-size: 1.2rem; margin-bottom: 30px; opacity: 0.9; }
        .btn {
            display: inline-flex; align-items: center; gap: 12px; padding: 16px 40px;
            border-radius: 50px; text-decoration: none; font-weight: 700;
            transition: var(--transition); border: none; cursor: pointer; font-family: 'Cairo'; font-size: 1.05rem;
        }
        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: var(--white); box-shadow: 0 10px 30px rgba(230, 57, 70, 0.3);
        }
        .btn-primary:hover { transform: translateY(-3px); box-shadow: 0 15px 40px rgba(230, 57, 70, 0.4); }
        
        /* Products */
        .products { padding: 80px 0; background: var(--white); }
        .section-title { text-align: center; margin-bottom: 50px; }
        .section-title h2 { font-size: 2.5rem; color: var(--secondary); margin-bottom: 15px; }
        .section-title p { color: var(--gray); font-size: 1.1rem; }
        
        .products-filter {
            display: flex; justify-content: center; gap: 15px; margin-bottom: 40px; flex-wrap: wrap;
        }
        .filter-btn {
            padding: 12px 30px; border: 2px solid #e0e0e0; background: white;
            border-radius: 50px; cursor: pointer; font-family: 'Cairo'; font-weight: 600;
            transition: var(--transition); font-size: 0.95rem;
        }
        .filter-btn:hover, .filter-btn.active {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white; border-color: var(--primary); transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(230, 57, 70, 0.3);
        }
        
        .products-grid {
            display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
        }
        .product-card {
            background: var(--white); border-radius: 25px; overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08); transition: var(--transition);
            border: 1px solid #f0f0f0; cursor: pointer;
        }
        .product-card:hover {
            transform: translateY(-15px); box-shadow: var(--shadow); border-color: var(--primary);
        }
        .product-image {
            height: 220px; background: linear-gradient(135deg, #f8f9fa, #e9ecef);
            display: flex; align-items: center; justify-content: center; position: relative;
        }
        .product-image img { max-width: 60%; max-height: 60%; transition: var(--transition); }
        .product-card:hover .product-image img { transform: scale(1.15); }
        .product-info { padding: 25px; }
        .product-title { font-size: 1.15rem; font-weight: 700; margin-bottom: 15px; color: var(--secondary); }
        .product-price { display: flex; align-items: center; gap: 12px; }
        .current-price { font-size: 1.4rem; font-weight: 900; color: var(--primary); }
        .add-to-cart {
            width: 100%; padding: 12px; margin-top: 15px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white; border: none; border-radius: 12px;
            font-family: 'Cairo'; font-weight: 700; cursor: pointer;
            transition: var(--transition); display: flex; align-items: center;
            justify-content: center; gap: 8px;
        }
        .add-to-cart:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(230, 57, 70, 0.3); }
        
        /* Footer */
        footer {
            background: linear-gradient(135deg, #0a0a1a, #1a1a2e);
            color: white; padding: 60px 0 30px;
        }
        .footer-grid {
            display: grid; grid-template-columns: 2fr 1fr 1fr 1.5fr; gap: 40px; margin-bottom: 40px;
        }
        .footer-brand h3 { font-size: 1.8rem; margin-bottom: 20px; color: var(--accent); }
        .footer-brand p { line-height: 1.8; opacity: 0.8; margin-bottom: 20px; }
        .social-links { display: flex; gap: 15px; }
        .social-links a {
            width: 45px; height: 45px; border-radius: 12px; background: rgba(255,255,255,0.1);
            display: flex; align-items: center; justify-content: center; color: white;
            transition: var(--transition); text-decoration: none;
        }
        .social-links a:hover { background: var(--primary); transform: translateY(-5px); }
        .footer-links h4 { font-size: 1.2rem; margin-bottom: 20px; color: var(--accent); }
        .footer-links ul { list-style: none; }
        .footer-links li { margin-bottom: 12px; }
        .footer-links a { color: rgba(255,255,255,0.7); text-decoration: none; transition: var(--transition); }
        .footer-links a:hover { color: var(--accent); }
        .footer-bottom {
            border-top: 1px solid rgba(255,255,255,0.1); padding-top: 25px;
            text-align: center; opacity: 0.7;
        }
        
        /* Toast */
        .toast {
            position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%) translateY(100px);
            background: linear-gradient(135deg, var(--secondary), var(--primary-dark));
            color: white; padding: 18px 35px; border-radius: 50px;
            display: flex; align-items: center; gap: 12px; z-index: 3000;
            opacity: 0; transition: var(--transition); font-weight: 600;
            box-shadow: 0 15px 40px rgba(0,0,0,0.3);
        }
        .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }
        
        @media (max-width: 768px) {
            .footer-grid { grid-template-columns: 1fr; }
            .hero h1 { font-size: 2rem; }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-main">
                <a href="#" class="logo">
                    <div class="logo-icon"><i class="fas fa-pencil-alt"></i></div>
                    <div class="logo-text">
                        <h1>متجر ماريو</h1>
                        <span>قرطاسية البصرة</span>
                    </div>
                </a>
                <div class="header-actions">
                    <a href="mario-admin.html" class="action-btn" title="لوحة الإدارة">
                        <i class="fas fa-cog"></i>
                    </a>
                    <button class="action-btn" onclick="toggleCart()" title="سلة التسوق">
                        <i class="fas fa-shopping-cart"></i>
                        <span class="badge" id="cartCount">0</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero -->
    <section class="hero">
        <div class="container">
            <h1>متجر <span>ماريو</span> للقرطاسية</h1>
            <p>وجهتك الأولى في البصرة لأجود مستلزمات القرطاسية والأدوات المكتبية</p>
            <a href="#products" class="btn btn-primary">
                <i class="fas fa-shopping-bag"></i> تسوق الآن
            </a>
        </div>
    </section>

    <!-- Products -->
    <section class="products" id="products">
        <div class="container">
            <div class="section-title">
                <h2>منتجات متجر ماريو</h2>
                <p>تشكيلة واسعة من أجود المنتجات بأسعار تنافسية</p>
            </div>
            <div class="products-filter">
                <button class="filter-btn active" onclick="filterProducts('all')">الكل</button>
                <button class="filter-btn" onclick="filterProducts('pens')">أقلام</button>
                <button class="filter-btn" onclick="filterProducts('notebooks')">دفاتر</button>
                <button class="filter-btn" onclick="filterProducts('art')">أدوات فنية</button>
                <button class="filter-btn" onclick="filterProducts('office')">مكتبية</button>
            </div>
            <div class="products-grid" id="productsGrid">
                <!-- Products will be loaded here -->
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-brand">
                    <h3><i class="fas fa-pencil-alt"></i> متجر ماريو</h3>
                    <p>وجهتك الأولى في البصرة لأدوات القرطاسية والمكتبية عالية الجودة.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-whatsapp"></i></a>
                    </div>
                </div>
                <div class="footer-links">
                    <h4>روابط سريعة</h4>
                    <ul>
                        <li><a href="#">عن المتجر</a></li>
                        <li><a href="#">المنتجات</a></li>
                        <li><a href="#">العروض</a></li>
                    </ul>
                </div>
                <div class="footer-links">
                    <h4>خدمة العملاء</h4>
                    <ul>
                        <li><a href="#">الشحن والتوصيل</a></li>
                        <li><a href="#">الأسئلة الشائعة</a></li>
                        <li><a href="#">اتصل بنا</a></li>
                    </ul>
                </div>
                <div class="footer-links">
                    <h4>تواصل معنا</h4>
                    <p style="color: rgba(255,255,255,0.7); margin-bottom: 10px;">
                        <i class="fas fa-phone"></i> 07717580595
                    </p>
                    <p style="color: rgba(255,255,255,0.7);">
                        <i class="fas fa-envelope"></i> hayder.zayed@gmail.com
                    </p>
                </div>
            </div>
            <div class="footer-bottom">
                <p>جميع الحقوق محفوظة © 2026 متجر ماريو - البصرة</p>
            </div>
        </div>
    </footer>

    <!-- Toast -->
    <div class="toast" id="toast"><i class="fas fa-check-circle"></i><span id="toastMsg">تمت الإضافة!</span></div>

    <script>
        // Get products from localStorage or use defaults
        function getProducts() {
            const stored = localStorage.getItem('marioProducts');
            if (stored) {
                return JSON.parse(stored);
            }
            // Default products if nothing stored
            return [
                { id: 1, name: "قلم فابر كاستل", price: "12,000", category: "pens", image: "https://images.unsplash.com/photo-1585336261022-680e295ce3fe?w=400" },
                { id: 2, name: "دفتر ملاحظات A4", price: "8,000", category: "notebooks", image: "https://images.unsplash.com/photo-1531346878377-a5be20888e57?w=400" },
                { id: 3, name: "ألوان مائية 24 لون", price: "25,000", category: "art", image: "https://images.unsplash.com/photo-1513364776144-60967b0f800f?w=400" },
                { id: 4, name: "دباسة مكتبية", price: "18,000", category: "office", image: "https://images.unsplash.com/photo-1497215728101-856f4ea42174?w=400" },
                { id: 5, name: "مسطرة هندسية 30سم", price: "5,000", category: "office", image: "https://images.unsplash.com/photo-1585336261022-680e295ce3fe?w=400" },
                { id: 6, name: "أقلام تلوين 12 لون", price: "15,000", category: "art", image: "https://images.unsplash.com/photo-1513364776144-60967b0f800f?w=400" }
            ];
        }

        // Render products
        function renderProducts(filter = 'all') {
            const products = getProducts();
            const grid = document.getElementById('productsGrid');
            
            const filtered = filter === 'all' ? products : products.filter(p => p.category === filter);
            
            if (filtered.length === 0) {
                grid.innerHTML = '<div style="text-align: center; padding: 40px; color: var(--gray); font-size: 1.2rem;">لا توجد منتجات في هذا القسم</div>';
                return;
            }
            
            grid.innerHTML = filtered.map(p => `
                <div class="product-card">
                    <div class="product-image">
                        <img src="${p.image || 'https://via.placeholder.com/300'}" alt="${p.name}" onerror="this.src='https://via.placeholder.com/300'">
                    </div>
                    <div class="product-info">
                        <h3 class="product-title">${p.name}</h3>
                        <div class="product-price">
                            <span class="current-price">${p.price} د.ع</span>
                        </div>
                        <button class="add-to-cart" onclick="addToCart(${p.id})">
                            <i class="fas fa-cart-plus"></i> أضف للسلة
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // Filter products
        function filterProducts(category) {
            document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            renderProducts(category);
        }

        // Cart
        let cart = [];
        function addToCart(id) {
            const products = getProducts();
            const product = products.find(p => p.id === id);
            if (product) {
                cart.push(product);
                document.getElementById('cartCount').textContent = cart.length;
                showToast(`تم إضافة ${product.name} للسلة!`);
            }
        }

        function toggleCart() {
            if (cart.length === 0) {
                showToast('السلة فارغة!');
                return;
            }
            showToast(`لديك ${cart.length} منتجات في السلة`);
        }

        // Toast
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastMsg').textContent = msg;
            toast.classList.add('show');
            setTimeout(() => toast.classList.remove('show'), 3000);
        }

        // Load on page load
        document.addEventListener('DOMContentLoaded', () => {
            renderProducts('all');
        });
    </script>
</body>
</html>
