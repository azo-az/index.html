
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عالم كرة القدم</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Tahoma, Arial, sans-serif;
    background: #f3f6f3;
    color: #172b22;
    line-height: 1.9;
}

header {
    background: linear-gradient(135deg, #063b28, #087647);
    color: white;
    text-align: center;
    padding: 35px 15px;
}

header h1 {
    font-size: 38px;
}

nav {
    background: #052d20;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    padding: 12px;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    color: #8ef0b2;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 25px 18px;
}

section {
    margin-bottom: 35px;
}

.section-title {
    color: #087647;
    font-size: 27px;
    margin-bottom: 18px;
    border-right: 5px solid #087647;
    padding-right: 12px;
}

.card {
    background: white;
    padding: 22px;
    border-radius: 14px;
    box-shadow: 0 4px 15px #0000000c;
    margin-bottom: 18px;
}

.card h3 {
    color: #087647;
    margin-bottom: 8px;
}

.hero-image {
    width: 100%;
    height: 320px;
    object-fit: cover;
    border-radius: 14px;
    margin-bottom: 20px;
}

.worldcup {
    background: #063b28;
    color: white;
    border-radius: 16px;
    overflow: hidden;
}

.trophy {
    width: 100%;
    height: 350px;
    object-fit: contain;
    background: #063b28;
    padding: 15px;
}

.worldcup-content {
    padding: 22px;
}

.worldcup h3 {
    color: #a5f2c1;
    font-size: 24px;
    margin-bottom: 10px;
}

.clubs {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
}

.club {
    background: white;
    text-align: center;
    padding: 20px;
    border-radius: 14px;
    box-shadow: 0 4px 15px #0000000c;
}

.club img {
    width: 100px;
    height: 100px;
    object-fit: contain;
    margin-bottom: 10px;
}

.club h3 {
    color: #087647;
}

.facts {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 15px;
}

.fact {
    background: #087647;
    color: white;
    text-align: center;
    padding: 20px;
    border-radius: 12px;
}

.fact strong {
    display: block;
    font-size: 35px;
}

footer {
    background: #052d20;
    color: white;
    text-align: center;
    padding: 25px;
}

footer strong {
    color: #a5f2c1;
}

@media (max-width: 600px) {
    header h1 {
        font-size: 29px;
    }

    .hero-image {
        height: 220px;
    }

    .trophy {
        height: 280px;
    }

    nav {
        gap: 12px;
    }
}
</style>
</head>

<body>

<header>
    <h1>⚽ عالم كرة القدم</h1>
    <p>رحلة ممتعة في تاريخ اللعبة الأكثر شعبية في العالم</p>
</header>

<nav>
    <a href="#history">تاريخ كرة القدم</a>
    <a href="#worldcup">كأس العالم</a>
    <a href="#clubs">الأندية</a>
    <a href="#facts">معلومات</a>
</nav>

<div class="container">

<!-- تاريخ كرة القدم -->
<section id="history">

    <h2 class="section-title">تاريخ كرة القدم</h2>

    <img class="hero-image"
    src="https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=1200&q=85"
    alt="ملعب كرة قدم">

    <div class="card">
        <h3>كيف بدأت اللعبة ووصلت إلى شكلها الحالي؟</h3>
        <p>
        عرفت شعوب قديمة ألعاباً تعتمد على ركل الكرة،
        لكن كرة القدم الحديثة بدأت في إنجلترا خلال القرن التاسع عشر.
        وفي عام 1863 تأسس الاتحاد الإنجليزي لكرة القدم،
        ووُضعت مجموعة من القواعد التي ساعدت على تنظيم اللعبة.
        </p>
    </div>

    <div class="card">
        <h3>انتشار اللعبة</h3>
        <p>
        بعد ذلك انتشرت كرة القدم في دول كثيرة حول العالم،
        وأصبحت لها أندية ومسابقات دولية.
        وفي عام 1904 تأسس الاتحاد الدولي لكرة القدم (فيفا)،
        ثم أقيمت أول بطولة لكأس العالم عام 1930 في الأوروغواي.
        </p>
    </div>

    <div class="card">
        <h3>كرة القدم اليوم</h3>
        <p>
        أصبحت كرة القدم اليوم من أكثر الرياضات متابعة،
        وتقام لها بطولات كبيرة مثل كأس العالم ودوري أبطال أوروبا،
        كما تطورت قوانين التحكيم وظهرت تقنية الفيديو المساعد للحكم.
        </p>
    </div>

</section>

<!-- كأس العالم -->
<section id="worldcup">

    <h2 class="section-title">كأس العالم لكرة القدم</h2>

    <div class="worldcup">

        <img
        class="trophy"
        src="https://commons.wikimedia.org/wiki/Special:FilePath/FIFA%20World%20Cup%20Trophy%20photo%20by%20Djuradj%20Vujcic.jpg"
        alt="كأس العالم الذهبية">

        <div class="worldcup-content">

            <h3>أكبر بطولة عالمية للمنتخبات</h3>

            <p>
            تقام بطولة كأس العالم للمنتخبات تحت إشراف
            الاتحاد الدولي لكرة القدم (فيفا)،
            وتتنافس فيها منتخبات من مختلف قارات العالم.
            </p>

            <p>
            أقيمت أول نسخة من البطولة عام 1930 في الأوروغواي،
            وأصبحت من أشهر البطولات الرياضية وأكثرها متابعة.
            </p>

            <p>
            تقام البطولة عادة كل أربع سنوات،
            ويتأهل إليها عدد من المنتخبات بعد مباريات التصفيات.
            </p>

            <h3>كأس العالم 2026</h3>

            <p>
            تستضيف الولايات المتحدة وكندا والمكسيك
            بطولة كأس العالم 2026،
            وهي أول نسخة يشارك فيها 48 منتخبًا.
            </p>

        </div>
    </div>

</section>

<!-- الأندية -->
<section id="clubs">

    <h2 class="section-title">أندية عالمية مشهورة</h2>

    <p style="margin-bottom:18px">
    أمثلة على أندية لها جماهير كبيرة وتاريخ رياضي مميز.
    </p>

    <div class="clubs">

        <div class="club">
            <img
            src="https://upload.wikimedia.org/wikipedia/en/5/56/Real_Madrid_CF.svg"
            alt="شعار ريال مدريد">
            <h3>ريال مدريد</h3>
            <p>
            نادي إسباني معروف بتاريخه العريق
            وإنجازاته في البطولات الأوروبية.
            </p>
        </div>

        <div class="club">
            <img
            src="https://upload.wikimedia.org/wikipedia/en/4/47/FC_Barcelona_%28crest%29.svg"
            alt="شعار برشلونة">
            <h3>برشلونة</h3>
            <p>
            نادي إسباني يشتهر بأسلوب لعب
            يعتمد على الاستحواذ والتمرير.
            </p>
        </div>

        <div class="club">
            <img
            src="https://upload.wikimedia.org/wikipedia/en/e/eb/Manchester_City_FC_badge.svg"
            alt="شعار مانشستر سيتي">
            <h3>مانشستر سيتي</h3>
            <p>
            نادي إنجليزي حقق نجاحات بارزة
            في السنوات الأخيرة.
            </p>
        </div>

    </div>

</section>

<!-- معلومات سريعة -->
<section id="facts">

    <h2 class="section-title">معلومات سريعة</h2>

    <p style="margin-bottom:18px">
    بعض المعلومات عن اللعبة.
    </p>

    <div class="facts">

        <div class="fact">
            <strong>11</strong>
            لاعبًا في كل فريق داخل الملعب
        </div>

        <div class="fact">
            <strong>90</strong>
            دقيقة للوقت الأصلي غالبًا
        </div>

        <div class="fact">
            <strong>2</strong>
            شوطان في المباراة
        </div>

        <div class="fact">
            <strong>1</strong>
            كرة يتنافس عليها الفريقان
        </div>

    </div>

</section>

</div>

<footer>
    <p>مشروع عن كرة القدم</p>
    <p>إعداد الطالب: <strong>عبدالعزيز مشهور الحربي</strong></p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>عالم كرة القدم</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Tahoma, Arial, sans-serif;
    background: #f3f6f3;
    color: #172b22;
    line-height: 1.9;
}

header {
    background: linear-gradient(135deg, #063b28, #087647);
    color: white;
    text-align: center;
    padding: 35px 15px;
}

header h1 {
    font-size: 38px;
}

nav {
    background: #052d20;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
    padding: 12px;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    color: #8ef0b2;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 25px 18px;
}

section {
    margin-bottom: 35px;
}

.section-title {
    color: #087647;
    font-size: 27px;
    margin-bottom: 18px;
    border-right: 5px solid #087647;
    padding-right: 12px;
}

.card {
    background: white;
    padding: 22px;
    border-radius: 14px;
    box-shadow: 0 4px 15px #0000000c;
    margin-bottom: 18px;
}

.card h3 {
    color: #087647;
    margin-bottom: 8px;
}

.hero-image {
    width: 100%;
    height: 320px;
    object-fit: cover;
    border-radius: 14px;
    margin-bottom: 20px;
}

.worldcup {
    background: #063b28;
    color: white;
    border-radius: 16px;
    overflow: hidden;
}

.trophy {
    width: 100%;
    height: 350px;
    object-fit: contain;
    background: #063b28;
    padding: 15px;
}

.worldcup-content {
    padding: 22px;
}

.worldcup h3 {
    color: #a5f2c1;
    font-size: 24px;
    margin-bottom: 10px;
}

.clubs {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
}

.club {
    background: white;
    text-align: center;
    padding: 20px;
    border-radius: 14px;
    box-shadow: 0 4px 15px #0000000c;
}

.club img {
    width: 100px;
    height: 100px;
    object-fit: contain;
    margin-bottom: 10px;
}

.club h3 {
    color: #087647;
}

.facts {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
    gap: 15px;
}

.fact {
    background: #087647;
    color: white;
    text-align: center;
    padding: 20px;
    border-radius: 12px;
}

.fact strong {
    display: block;
    font-size: 35px;
}

footer {
    background: #052d20;
    color: white;
    text-align: center;
    padding: 25px;
}

footer strong {
    color: #a5f2c1;
}

@media (max-width: 600px) {
    header h1 {
        font-size: 29px;
    }

    .hero-image {
        height: 220px;
    }

    .trophy {
        height: 280px;
    }

    nav {
        gap: 12px;
    }
}
</style>
</head>

<body>

<header>
    <h1>⚽ عالم كرة القدم</h1>
    <p>رحلة ممتعة في تاريخ اللعبة الأكثر شعبية في العالم</p>
</header>

<nav>
    <a href="#history">تاريخ كرة القدم</a>
    <a href="#worldcup">كأس العالم</a>
    <a href="#clubs">الأندية</a>
    <a href="#facts">معلومات</a>
</nav>

<div class="container">

<!-- تاريخ كرة القدم -->
<section id="history">

    <h2 class="section-title">تاريخ كرة القدم</h2>

    <img class="hero-image"
    src="https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=1200&q=85"
    alt="ملعب كرة قدم">

    <div class="card">
        <h3>كيف بدأت اللعبة ووصلت إلى شكلها الحالي؟</h3>
        <p>
        عرفت شعوب قديمة ألعاباً تعتمد على ركل الكرة،
        لكن كرة القدم الحديثة بدأت في إنجلترا خلال القرن التاسع عشر.
        وفي عام 1863 تأسس الاتحاد الإنجليزي لكرة القدم،
        ووُضعت مجموعة من القواعد التي ساعدت على تنظيم اللعبة.
        </p>
    </div>

    <div class="card">
        <h3>انتشار اللعبة</h3>
        <p>
        بعد ذلك انتشرت كرة القدم في دول كثيرة حول العالم،
        وأصبحت لها أندية ومسابقات دولية.
        وفي عام 1904 تأسس الاتحاد الدولي لكرة القدم (فيفا)،
        ثم أقيمت أول بطولة لكأس العالم عام 1930 في الأوروغواي.
        </p>
    </div>

    <div class="card">
        <h3>كرة القدم اليوم</h3>
        <p>
        أصبحت كرة القدم اليوم من أكثر الرياضات متابعة،
        وتقام لها بطولات كبيرة مثل كأس العالم ودوري أبطال أوروبا،
        كما تطورت قوانين التحكيم وظهرت تقنية الفيديو المساعد للحكم.
        </p>
    </div>

</section>

<!-- كأس العالم -->
<section id="worldcup">

    <h2 class="section-title">كأس العالم لكرة القدم</h2>

    <div class="worldcup">

        <img
        class="trophy"
        src="https://commons.wikimedia.org/wiki/Special:FilePath/FIFA%20World%20Cup%20Trophy%20photo%20by%20Djuradj%20Vujcic.jpg"
        alt="كأس العالم الذهبية">

        <div class="worldcup-content">

            <h3>أكبر بطولة عالمية للمنتخبات</h3>

            <p>
            تقام بطولة كأس العالم للمنتخبات تحت إشراف
            الاتحاد الدولي لكرة القدم (فيفا)،
            وتتنافس فيها منتخبات من مختلف قارات العالم.
            </p>

            <p>
            أقيمت أول نسخة من البطولة عام 1930 في الأوروغواي،
            وأصبحت من أشهر البطولات الرياضية وأكثرها متابعة.
            </p>

            <p>
            تقام البطولة عادة كل أربع سنوات،
            ويتأهل إليها عدد من المنتخبات بعد مباريات التصفيات.
            </p>

            <h3>كأس العالم 2026</h3>

            <p>
            تستضيف الولايات المتحدة وكندا والمكسيك
            بطولة كأس العالم 2026،
            وهي أول نسخة يشارك فيها 48 منتخبًا.
            </p>

        </div>
    </div>

</section>

<!-- الأندية -->
<section id="clubs">

    <h2 class="section-title">أندية عالمية مشهورة</h2>

    <p style="margin-bottom:18px">
    أمثلة على أندية لها جماهير كبيرة وتاريخ رياضي مميز.
    </p>

    <div class="clubs">

        <div class="club">
            <img
            src="https://upload.wikimedia.org/wikipedia/en/5/56/Real_Madrid_CF.svg"
            alt="شعار ريال مدريد">
            <h3>ريال مدريد</h3>
            <p>
            نادي إسباني معروف بتاريخه العريق
            وإنجازاته في البطولات الأوروبية.
            </p>
        </div>

        <div class="club">
            <img
            src="https://upload.wikimedia.org/wikipedia/en/4/47/FC_Barcelona_%28crest%29.svg"
            alt="شعار برشلونة">
            <h3>برشلونة</h3>
            <p>
            نادي إسباني يشتهر بأسلوب لعب
            يعتمد على الاستحواذ والتمرير.
            </p>
        </div>

        <div class="club">
            <img
            src="https://upload.wikimedia.org/wikipedia/en/e/eb/Manchester_City_FC_badge.svg"
            alt="شعار مانشستر سيتي">
            <h3>مانشستر سيتي</h3>
            <p>
            نادي إنجليزي حقق نجاحات بارزة
            في السنوات الأخيرة.
            </p>
        </div>

    </div>

</section>

<!-- معلومات سريعة -->
<section id="facts">

    <h2 class="section-title">معلومات سريعة</h2>

    <p style="margin-bottom:18px">
    بعض المعلومات عن اللعبة.
    </p>

    <div class="facts">

        <div class="fact">
            <strong>11</strong>
            لاعبًا في كل فريق داخل الملعب
        </div>

        <div class="fact">
            <strong>90</strong>
            دقيقة للوقت الأصلي غالبًا
        </div>

        <div class="fact">
            <strong>2</strong>
            شوطان في المباراة
        </div>

        <div class="fact">
            <strong>1</strong>
            كرة يتنافس عليها الفريقان
        </div>

    </div>

</section>

</div>

<footer>
    <p>مشروع عن كرة القدم</p>
    <p>إعداد الطالب: <strong>عبدالعزيز مشهور الحربي</strong></p>
</footer>

</body>
</html>
