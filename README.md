<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title>Portfolyom</title>
	<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: "Segoe UI", Tahoma, sans-serif;
    line-height: 1.7;
    background-color: #f5f7fa;
    max-width: 900px;
    margin: 40px auto;
    padding: 0 20px;
    color: #2d2d2d;
}

/* Header */
header {
    margin-bottom: 50px;
}

header h1 {
    font-size: 36px;
    font-weight: 600;
}

header p {
    color: #666;
    margin-top: 8px;
}

section {
    background: white;
    padding: 25px;
    border-radius: 10px;
    margin-bottom: 30px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.05);
    transition: transform 0.2s ease;
}

section:hover {
    transform: translateY(-3px);
}

h2 {
    margin-bottom: 15px;
    font-size: 20px;
    border-left: 4px solid #333;
    padding-left: 10px;
}

.beceri ul {
    list-style: none;
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
}

.beceri li {
    background: #eef1f5;
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 14px;
}

.proje-kart {
    border: 1px solid #eee;
    padding: 15px;
    margin-bottom: 15px;
    border-radius: 8px;
    transition: all 0.2s ease;
}

.proje-kart:hover {
    box-shadow: 0 5px 15px rgba(0,0,0,0.08);
    transform: scale(1.01);
}

/* Footer */
footer {
    text-align: center;
    color: #777;
    font-size: 14px;
    margin-top: 40px;
}
	</style>
</head>

<body>
    <header>
        <h1>Merhaba, ben Büşra</h1>
        <p>Bilişim Teknolojileri Öğrencisi</p>
    </header>
    <section class="hakkimda">
        <h2>Hakkımda</h2>
        <p>
            HTML ve CSS kullanarak modern, responsive web sitwleri geliştiriyorum.
			Kullanıcı deneyimine önem veriyor, kendimi geliştirmek için çabalıyorum.
        </p>
    </section>
    <section class="aa">
        <h2>Beceriler</h2>
        <ul>
            <li>HTML5</li>
            <li>CSS</li>
            <li>Grafik Tasarım | Logo ve </li>
			<li>Mobil uygulama geliştirme</li>
        </ul>
    </section>
    <section class="projeler">
        <h2>Projeler</h2>
        <div class="proje-kart">
            <h3>Asus Website Tasarımı</h3>
            <p>Html ve css kullanarak yapmaya çalıştığım bir web sitesi örneği</p>
        </div>
        <div class="proje-kart">
            <h3>Portfolyom Website</h3>
            <p>Kişisel tanıtım sayfam, basitbir kod yapısı.</p>
        </div>
    </section>
    <footer>
        <p>© 2026 iheldchen</p>
    </footer>
</body>
</html>
